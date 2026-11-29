
You will change "get all restaurants" so it returns **one page at a time** instead of every row in the database.

---

## Big picture first

> [!info] Why paginate
> 
> Right now `GET /api/restaurants` returns **every** restaurant. With 1,000,000 rows that means a slow query, a lot of memory, and a huge response. A few requests like that can overload the server, which is a **denial of service**. Pagination returns a small slice (a "page") per request.

> [!info] Link to the lecture (ASVS 2.2, input validation)
> 
> The lecture's example: a number that controls how much work the server does (a loop count) "could lead to excessive processing and a potential denial of service". `pageSize` is exactly that kind of number, and the **client** chooses it. So it must be validated against a limit (ASVS 2.2.1: ranges and limits). The lab doesn't do this, so the optional hardening section at the end adds it.
> 
> A related reference (not from the lecture): OWASP API Security Top 10, _Unrestricted Resource Consumption_.

> [!info] Vocabulary, with a worked example
> 
> - **Page:** one slice of the results. Pages start at **0**.
> - **Page size:** how many rows per page.
> - **Sort:** the order rows are in _before_ they are cut into pages.
> 
> Example with **25 restaurants** and page size **10**:
> 
> - total pages = 25 / 10, rounded up = **3**
> - page 0 = rows 1 to 10
> - page 1 = rows 11 to 20
> - page 2 = rows 21 to 25 (only 5 rows)

---

## I. Pagination

### Step 1: Make the service paginated

Add a new method. Spring Data's `findAll(pageRequest)` already knows how to fetch one page, so the method is one line.

```diff
+import org.springframework.data.domain.Page;
+import org.springframework.data.domain.PageRequest;

 @Service
 public class RestaurantService {

     public List<Restaurant> getAll() {
         return repository.findAll();
     }

+    public Page<Restaurant> getRestaurantsPage(PageRequest pageRequest) {
+        return repository.findAll(pageRequest);
+    }
```

> [!info] What these types are
> 
> - **`PageRequest`:** "which page, how big, in what order"
> - **`Page<Restaurant>`:** the answer: the rows of that page **plus** counts (total rows, total pages)

> [!tip] Keep `getAll()`? The lab keeps it. Once the controller stops using it, nothing calls it. You can delete it so nobody uses the unlimited version by accident.

### Step 2: Make the controller paginated

Replace the old `getAllRestaurants()` with a version that reads three optional query parameters.

```diff
+import org.springframework.data.domain.Page;
+import org.springframework.data.domain.PageRequest;
+import org.springframework.data.domain.Sort;
+import org.springframework.util.StringUtils;

-    @GetMapping("/restaurants")
-    public List<Restaurant> getAllRestaurants() {
-        return service.getAll();
-    }
+    @GetMapping("/restaurants")
+    public Page<Restaurant> getAllRestaurants(
+            @RequestParam(value = "offset", required = false) Integer offset,
+            @RequestParam(value = "pageSize", required = false) Integer pageSize,
+            @RequestParam(value = "sortBy", required = false) String sortBy) {
+
+        if (null == offset) offset = 0;
+        if (null == pageSize) pageSize = 10;
+        if (!StringUtils.hasText(sortBy)) sortBy = "name";
+
+        return service.getRestaurantsPage(PageRequest.of(offset, pageSize, Sort.by(sortBy)));
+    }
```

The parameters and their defaults:

- **`offset`:** the page number, starting at 0 (default `0`)
- **`pageSize`:** rows per page (default `10`)
- **`sortBy`:** the field to sort by (default `name`)

> [!warning] Delete the old method The lab shows the old and new `getAllRestaurants()` one after the other. Keep **only the new one**. With both, the app fails on startup with an `Ambiguous mapping` error, because two methods handle `GET /restaurants`.

> [!warning] `StringUtils.isEmpty` changed The lab writes `StringUtils.isEmpty(sortBy)`. That method is deprecated, and it may be missing in newer Spring versions like yours (Spring 7). `!StringUtils.hasText(sortBy)` does the same job (null, empty or only spaces) and works everywhere.

> [!info] `offset` is not what the name suggests In SQL an offset is a number of rows to skip. Here `offset` is a **page number**. So `offset=1` means "the second page", not "skip 1 row". `PageRequest.of(page, size, sort)` takes the page number as its first argument.

### Step 3: Add the config class

Create a **`config`** package (`ku.restaurant.config`) and add:

```java
package ku.restaurant.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.data.web.config.EnableSpringDataWebSupport;

@Configuration
@EnableSpringDataWebSupport(pageSerializationMode =
        EnableSpringDataWebSupport.PageSerializationMode.VIA_DTO)
public class JacksonConfig {
}
```

> [!info] Why this class
> 
> By default Spring would turn the `Page` object straight into JSON, and its shape isn't guaranteed to stay the same between versions. Spring Data warns about this at runtime. `VIA_DTO` makes it send a **stable, documented** structure instead:
> 
> ```json
> {
>   "content": [
>     { "id": "...", "name": "Restaurant 1", "rating": 4.5, "location": "Bangkhen", "createdAt": "..." }
>   ],
>   "page": {
>     "size": 10,
>     "number": 0,
>     "totalElements": 25,
>     "totalPages": 3
>   }
> }
> ```
> 
> - **`content`:** the rows of this page
> - **`page.number`:** this page (starts at 0)
> - **`page.size`:** the page size you asked for
> - **`page.totalElements`:** all rows in the table
> - **`page.totalPages`:** how many pages exist

### Step 4: Post many restaurants

You need enough rows to have several pages. Two things from earlier labs apply:

- **POST needs an admin token** (Lab 3). Log in as Boss and copy the token.
- **Names must be unique** (Lab 4), and `rating` must be 1 to 5 and `location` can't be blank. So each restaurant needs a different name.

Posting 25 by hand is tedious. In a terminal you can use a loop:

```bash
TOKEN="eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJib3NzIiwiaWF0IjoxNzk0Njg2OTkyLCJleHAiOjE3OTQ2OTA1OTJ9.sT1hmj8la7pPEcZLKzsXQMPNcuHoR5ApPCA_fD7g3Cg"

for i in $(seq 1 25); do
  curl -s -X POST http://localhost:8090/api/restaurants \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d "{\"name\":\"Restaurant $i\",\"rating\":4.5,\"location\":\"Bangkhen\"}" > /dev/null
done
```

This creates `Restaurant 1` to `Restaurant 25`. The token expires after one hour (`jwt.expiration=3600000`), so log in again if you get `401`.

### Step 5: Get restaurants by page

GET needs a token too (`ROLE_USER` or `ROLE_ADMIN`). In Postman set **Authorization > Bearer Token**, or use the **Params** tab for the query parameters.

**Page 1:** no parameters, or `offset=0`

```
http://localhost:8090/api/restaurants
http://localhost:8090/api/restaurants?offset=0&pageSize=10
```

![[Lab6/pagination_request.png]]

```JSON
{

"content": [

{

"createdAt": "2026-11-08T15:13:34.759206Z",

"id": "a7436b67-0c0e-429c-b789-35db8cb90908",

"location": "Bangkhen",

"name": "Art of Coffee",

"rating": 5.0

},

{

"createdAt": "2026-11-14T20:10:23.071399Z",

"id": "2c1eda21-67f6-4d53-99ef-a9fe5d46ce04",

"location": "Bangkhen",

"name": "Restaurant 1",

"rating": 4.5

},

{

"createdAt": "2026-11-14T20:10:23.459929Z",

"id": "fd9f579f-6915-4351-84ca-e0fa42d6d57c",

"location": "Bangkhen",

"name": "Restaurant 10",

"rating": 4.5

},

{

"createdAt": "2026-11-14T20:10:23.486794Z",

"id": "1d8e8ab2-4cab-4dba-8e3b-50d852a152ef",

"location": "Bangkhen",

"name": "Restaurant 11",

"rating": 4.5

},

{

"createdAt": "2026-11-14T20:10:23.513300Z",

"id": "60fd9ec3-eebb-4395-98ee-e88bf5c1fc4d",

"location": "Bangkhen",

"name": "Restaurant 12",

"rating": 4.5

},

{

"createdAt": "2026-11-14T20:10:23.548740Z",

"id": "7cc5d688-3310-4ea0-9742-370c96924f10",

"location": "Bangkhen",

"name": "Restaurant 13",

"rating": 4.5

},

{

"createdAt": "2026-11-14T20:10:23.572930Z",

"id": "0e5d7fc9-5b0c-4d0c-8e00-8dd3f1a5da9a",

"location": "Bangkhen",

"name": "Restaurant 14",

"rating": 4.5

},

{

"createdAt": "2026-11-14T20:10:23.596372Z",

"id": "e2eb0027-28ab-470b-9ada-3579554dc090",

"location": "Bangkhen",

"name": "Restaurant 15",

"rating": 4.5

},

{

"createdAt": "2026-11-14T20:10:23.621566Z",

"id": "788809e7-b4bd-499d-9e53-f1f7177f884c",

"location": "Bangkhen",

"name": "Restaurant 16",

"rating": 4.5

},

{

"createdAt": "2026-11-14T20:10:23.649321Z",

"id": "b045cebe-7868-4437-ab1b-968394272c6d",

"location": "Bangkhen",

"name": "Restaurant 17",

"rating": 4.5

}

],

"page": {

"size": 10,

"number": 0,

"totalElements": 26,

"totalPages": 3

}

}
```

**Page 2:** `offset` must be `1`

```
http://localhost:8090/api/restaurants?offset=1&pageSize=10
```

![[Lab6/pagination_response.png]]

**Page 3:** `offset=2`, which returns only the last 5 rows

```
http://localhost:8090/api/restaurants?offset=2&pageSize=10
```

In a terminal, put the URL in **quotes**, because `&` would otherwise be treated as a shell command:

```bash
curl -s "http://localhost:8090/api/restaurants?offset=1&pageSize=10" \
  -H "Authorization: Bearer $TOKEN"
```

Other things to try:

- `pageSize=5` gives 5 pages (`totalPages` = 5)
- `sortBy=rating` or `sortBy=location` changes the order
- `offset=99` (a page that doesn't exist) returns an empty `content` list, not an error

> [!info] Why the order looks odd
> 
> Names are sorted as **text**, character by character, so `Restaurant 10` comes before `Restaurant 2`. With the 25 restaurants above, sorted by `name`:
> 
> - page 0: 1, 10, 11, 12, 13, 14, 15, 16, 17, 18
> - page 1: 19, 2, 20, 21, 22, 23, 24, 25, 3, 4
> - page 2: 5, 6, 7, 8, 9
> 
> The order only looks strange because the numbers are part of a text name.

---

## Optional hardening (not in the lab)

The lab trusts whatever the client sends. Three inputs are risky, and they connect to earlier lectures.

> [!warning] What can go wrong
> 
> - **`pageSize=1000000`:** returns everything in one page, which is the exact problem pagination should prevent (DoS, ASVS 2.2).
> - **`offset=-1` or `pageSize=0`:** `PageRequest.of` throws an `IllegalArgumentException`, which becomes a **500** with an internal error message (ASVS 16.5.1: errors should be generic).
> - **`sortBy=foo`:** Spring throws `PropertyReferenceException: No property 'foo' found...`, again a 500 that reveals your entity's internals. `sortBy` comes from the client, so it should be checked against an **allow list** (ASVS 2.2.1: positive validation).

The fix is a few lines in the controller:

```diff
+import java.util.Set;

+    private static final Set<String> ALLOWED_SORT =
+            Set.of("name", "rating", "location", "createdAt");

     @GetMapping("/restaurants")
     public Page<Restaurant> getAllRestaurants(...) {

-        if (null == offset) offset = 0;
-        if (null == pageSize) pageSize = 10;
-        if (!StringUtils.hasText(sortBy)) sortBy = "name";
+        if (offset == null || offset < 0) offset = 0;
+        if (pageSize == null || pageSize < 1) pageSize = 10;
+        if (pageSize > 50) pageSize = 50;     // cap the page size
+        if (!StringUtils.hasText(sortBy) || !ALLOWED_SORT.contains(sortBy))
+            sortBy = "name";                  // only known fields

         return service.getRestaurantsPage(PageRequest.of(offset, pageSize, Sort.by(sortBy)));
     }
```

Bad values are replaced by safe defaults, so the endpoint keeps working. The other choice is to reject them with a `400` and a message, as in Lab 4.

> [!info] Pagination is not applied everywhere yet `GET /api/restaurants/location/{location}` still returns a plain `List`. If many restaurants share one location, that endpoint has the same unlimited-result problem. The lab only paginates "get all".

---

## Common problems

- **App won't start, `Ambiguous mapping`:** the old `getAllRestaurants()` is still in the controller. Delete it.
- **`StringUtils.isEmpty` is red or deprecated:** use `!StringUtils.hasText(sortBy)`.
- **`401` or `403`:** the token is missing, expired, or the wrong role. GET needs `ROLE_USER` or `ROLE_ADMIN`, and POST needs `ROLE_ADMIN`.
- **A warning about serializing `PageImpl` in the console:** `JacksonConfig` is missing or not in a package under `ku.restaurant`.
- **Posting fails with `Restaurant name already exists`:** names must be unique (Lab 4). Use a different name for each one.
- **`content` is empty:** the table has no rows, or you asked for a page past `totalPages`.
- **`sortBy=typo` gives a 500:** an unknown field name. Use the allow list in the hardening section.
- **The `curl` GET returns the wrong page:** the URL wasn't in quotes, so the shell cut it at the `&`.