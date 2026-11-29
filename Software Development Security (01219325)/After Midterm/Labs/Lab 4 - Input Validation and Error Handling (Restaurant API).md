
You will add two things to the Restaurant API: **input validation** (reject bad data) and **error handling** (return the right HTTP status and a safe message).

---

## Big picture first (from Lec 10)

![[10/validation_error_handling.svg|1034]]

> [!info] Input validation
> 
> - **OWASP A05 Injection:** it happens when user-supplied data is _not validated, filtered or sanitized_ and reaches an interpreter (database, browser, command line).
> - **ASVS 2.2.1:** validate input against what you expect. Best is **positive validation** (an allow list of values, patterns and ranges), not a block list of bad things.
> - **ASVS 2.2.2:** validation must run on the **server** (a trusted layer). Client-side validation is for usability only. Anyone can bypass it with Postman.
> - Validation reduces the attack surface, but it does **not** replace parameterized queries or output encoding. (Spring Data JPA already uses parameterized queries.)
> - "Input" is anything from outside: JSON body, URL parameters, headers, cookies, files, other APIs.

> [!info] Error handling
> 
> - **OWASP A02 Security Misconfiguration** (A05 in the 2021 list on the lab's slide): _error handling reveals stack traces or overly informative error messages to users_.
> - **ASVS 16.5.1:** return a **generic message** on unexpected errors. No stack traces, SQL queries, keys or tokens.
> - **ASVS 16.5.3:** fail securely. An error must never let a request through (no "fail-open").
> - **ASVS 16.5.4:** have a **last-resort handler** that catches everything unhandled, so details go to the logs and one bad request can't take the app down.

> [!info] HTTP status codes (choose them appropriately)
> 
> The first digit is the class: **2xx** success, **3xx** redirect, **4xx** client error (the request is wrong), **5xx** server error (the server failed).
> 
> - **400 Bad Request:** bad input
> - **401 Unauthorized:** not authenticated or bad credentials
> - **403 Forbidden:** authenticated but not allowed (Lab 3)
> - **404 Not Found:** the resource doesn't exist

---

## I. Input Validation

**Step 1:** Add the Maven dependency, then sync/reload Maven

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

We could validate by hand with `if` statements, but Spring's validation library does it with annotations on the DTO fields.

**Step 2:** Add validation annotations to all DTO classes

> [!info] The annotations
> 
> - **`@NotNull`:** not `null`. An empty string `""` or `" "` still passes.
> - **`@NotEmpty`:** not `null` and not `""`. `" "` (only spaces) still passes.
> - **`@NotBlank`:** not `null` and has at least one non-space character. Best for text fields.
> - **`@Size(min=, max=)`:** length of a string or collection
> - **`@Min`, `@Max`:** minimum and maximum number
> - **`@Pattern(regexp=...)`:** the string must match a regular expression (an allow list)
> - **`@Email`** and many others exist
> - **`message = "..."`:** the error text returned to the client

> [!warning] The lab's description of `@NotBlank`/`@NotEmpty` is garbled The PDF swaps the wording. The definitions above are the correct ones.

**`LoginRequest`**

```diff
+import jakarta.validation.constraints.NotBlank;

 public class LoginRequest {
+    @NotBlank(message = "Username is mandatory")
     private String username;

+    @NotBlank(message = "Password is mandatory")
     private String password;
```

**`RestaurantRequest`**

```diff
+import jakarta.validation.constraints.Max;
+import jakarta.validation.constraints.Min;
+import jakarta.validation.constraints.NotBlank;

 public class RestaurantRequest {
     private UUID id;

+    @NotBlank(message = "Name is mandatory")
     private String name;

+    @Min(value = 1, message = "Rating must be at least 1")
+    @Max(value = 5, message = "Rating cannot exceed 5")
     private double rating;

+    @NotBlank(message = "Location is mandatory")
     private String location;
```

This is a **business rule** (ASVS 2.2.1): a rating outside 1 to 5 makes no sense, so reject it. For decimals, `@DecimalMin("1.0")` and `@DecimalMax("5.0")` are the more precise annotations, but `@Min`/`@Max` work here.

**`SignupRequest`**

> [!info] Where the numbers come from **ASVS 6.2.1:** passwords must be at least **8** characters (15 is strongly recommended). NIST doesn't set a minimum for usernames, so 4 is the organization's choice. The `name` pattern is an allow list: letters only.

```diff
+import jakarta.validation.constraints.NotBlank;
+import jakarta.validation.constraints.Pattern;
+import jakarta.validation.constraints.Size;

 public class SignupRequest {
+    @NotBlank(message = "Username is mandatory")
+    @Size(min = 4, message = "Username must be at least 4 characters in length")
     private String username;

+    @NotBlank(message = "Password is mandatory")
+    @Size(min = 8, message = "Password must be at least 8 characters in length")
     private String password;

+    @NotBlank(message = "Name is mandatory")
+    @Pattern(regexp = "^[a-zA-Z]+$", message = "Name can only contain letters")
     private String name;
```

> [!warning] Things this changes for your test data
> 
> - `^[a-zA-Z]+$` has **no space**, so `"Boss Trump"` or `"Jenny Smith"` now fail. Use `"BossTrump"`, or allow spaces with `^[a-zA-Z ]+$`. It also rejects non-English letters (Thai, accents). `^[\\p{L} ]+$` accepts letters from any language.
> - `"pr3tty"` is only 6 characters, so it can't be used to sign up anymore. Use `"pr3ttypr3tty"`. Users already in the database can still log in, because `LoginRequest` only checks `@NotBlank`.

**Step 3:** Update all controllers to validate

- `@Valid` tells Spring to run the DTO's annotations before your method runs.
- If any rule fails, Spring throws `MethodArgumentNotValidException` and your method body never executes. It carries the messages you wrote in the annotations.

**`AuthenticationController`**

```diff
+import jakarta.validation.Valid;

     @PostMapping("/login")
-    public String authenticateUser(@RequestBody LoginRequest request) {
+    public String authenticateUser(@Valid @RequestBody LoginRequest request) {

     @PostMapping("/signup")
-    public String registerUser(@RequestBody SignupRequest request) {
+    public String registerUser(@Valid @RequestBody SignupRequest request) {
```

**`RestaurantController`**

```diff
+import jakarta.validation.Valid;

     @PostMapping("/restaurants")
-    public Restaurant create(@RequestBody RestaurantRequest restaurant) {
+    public Restaurant create(@Valid @RequestBody RestaurantRequest restaurant) {

     @PutMapping("/restaurants")
-    public Restaurant update(@RequestBody RestaurantRequest restaurant) {
+    public Restaurant update(@Valid @RequestBody RestaurantRequest restaurant) {
```

**Step 4:** Add an exception handler in the `controller` package

Create `GlobalExceptionHandler`:

```java
package ku.restaurant.controller;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ControllerAdvice;
import org.springframework.web.bind.annotation.ExceptionHandler;

import java.util.HashMap;
import java.util.Map;

@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidationExceptions(
            MethodArgumentNotValidException ex) {

        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error ->
                errors.put(error.getField(), error.getDefaultMessage()));

        return new ResponseEntity<>(errors, HttpStatus.BAD_REQUEST);
    }
}
```

> [!info] How it works
> 
> - **`@ControllerAdvice`:** one class that handles exceptions for **all** controllers, so you don't repeat try/catch everywhere.
> - **`@ExceptionHandler(X.class)`:** "when `X` is thrown, run this method instead of showing the default error page".
> - The loop builds a map `field name -> message`, so the client sees every bad field at once, with status **400**.
> - If one field breaks two rules (an empty username breaks both `@NotBlank` and `@Size`), the map keeps only one of the two messages, because they share the same key.

> [!warning] Lab's code is garbled in the PDF The last line appears as `r eturnnewResponseEntity<>(...)`. It is just `return new ResponseEntity<>(errors, HttpStatus.BAD_REQUEST);`.

**Step 5:** Run the app and send bad input

- **Signup (public):** **POST** `http://localhost:8090/api/auth/signup`

```json
{
  "name": "Jenny",
  "username": "aa",
  "password": "bb"
}
```

Expected: `400 Bad Request` with:

```json
{
  "username": "Username must be at least 4 characters in length",
  "password": "Password must be at least 8 characters in length"
}
```

![[Lab4/dto_validation_annotations.png]]

- **Restaurant (needs a valid JWT of an admin):** **POST** `http://localhost:8090/api/restaurants` with Boss's token

```json
{
  "name": "Hotto Bun",
  "rating": 8.5,
  "location": ""
}
```

Expected: `400 Bad Request` with:

```json
{
  "rating": "Rating cannot exceed 5",
  "location": "Location is mandatory"
}
```

![[Lab4/validation_400_response.png]]

> [!info] Order of checks Security
>  Runs **first**, validation **second**. With Jenny's token you'd be refused for being a non-admin before validation even runs. That is why the lab says "with valid JWT": use Boss's token here.

---

## II. Error Handling with ResponseEntity and HttpStatus

**The problem:** sign up with a username that already exists. The app answers `200 OK` with the text `Error: Username is already taken!`. A 200 means "success", so this is a bad practice. Clients and tools rely on the status code, so it must say what really happened.

Spring picks a good status most of the time, but with a **`ResponseEntity`** you set the body **and** the status yourself.

### Step 1: Return our own status from `AuthenticationController`

```diff
+import org.springframework.http.HttpStatus;
+import org.springframework.http.ResponseEntity;

     @PostMapping("/login")
-    public String authenticateUser(@Valid @RequestBody LoginRequest request) {
+    public ResponseEntity<String> authenticateUser(@Valid @RequestBody LoginRequest request) {
         ...
         UserDetails userDetails = (UserDetails) authentication.getPrincipal();
-        return jwtUtils.generateToken(userDetails.getUsername());
+        return ResponseEntity.ok(jwtUtils.generateToken(userDetails.getUsername()));
     }

     @PostMapping("/signup")
-    public String registerUser(@Valid @RequestBody SignupRequest request) {
+    public ResponseEntity<String> registerUser(@Valid @RequestBody SignupRequest request) {
         if (userService.userExists(request.getUsername()))
-            return "Error: Username is already taken!";
+            return new ResponseEntity<>("Error: Username is already taken!",
+                                        HttpStatus.BAD_REQUEST);

         userService.createUser(request);
-        return "User registered successfully!";
+        return ResponseEntity.ok("User registered successfully!");
     }
```

> [!info] Careful with security-related responses Signup and login are attack targets. The status and message must not leak more than needed. For example, a login error should **not** say whether the username or the password was wrong, because that lets an attacker find which usernames exist (ASVS 16.5.1: generic messages).

### Step 2: Restaurant id not found

- `findById()` returns an **`Optional`**: a box that holds a value **or is empty**. It forces you to deal with "not found" instead of getting a `null` and a `NullPointerException`.
- Check `isPresent()` before taking the value. If empty, throw `EntityNotFoundException`.

```java
public Restaurant getRestaurantById(UUID id) {
    Optional<Restaurant> result = repository.findById(id);
    if (result.isPresent())
        return result.get();
    throw new EntityNotFoundException("Restaurant not found");
}
```

Shorter with `orElseThrow()` (same behavior):

```diff
+import jakarta.persistence.EntityNotFoundException;

     public Restaurant getRestaurantById(UUID id) {
-        Optional<Restaurant> result = repository.findById(id);
-        if (result.isPresent())
-            return result.get();
-        throw new EntityNotFoundException("Restaurant not found");
+        return repository.findById(id).orElseThrow(() ->
+                new EntityNotFoundException("Restaurant not found"));
     }
```

> [!tip] Why this matters Calling 
> `.get()` on an empty `Optional` throws `NoSuchElementException`, which becomes a **500 Server Error** (the `NoSuchElementException` from Lab 2). A missing id is the client's mistake, so it should be **404**. If `update()` and `delete()` in your service still use `.get()`, change them the same way.

Add a handler in `GlobalExceptionHandler`:

```java
@ExceptionHandler(EntityNotFoundException.class)
public ResponseEntity<String> handleEntityNotFoundExceptions(
        EntityNotFoundException ex) {
    return new ResponseEntity<>(ex.getMessage(), HttpStatus.NOT_FOUND);
}
```

### Step 3: Make the restaurant name unique (to demo two more exceptions)

**`Restaurant`**: add a unique column

```diff
     @Id
     @GeneratedValue
     private UUID id;

+    @Column(unique = true)
     private String name;
```

> [!warning] Existing duplicates If your persistent database (Lab 3) already has two restaurants with the same name, the unique constraint may silently fail to be created. Delete the duplicates, or the check below will be the only thing protecting you.

**`RestaurantRepository`**: add `existsByName` and make `findByName` return an `Optional`

```diff
+import java.util.Optional;

 public interface RestaurantRepository extends JpaRepository<Restaurant, UUID> {
-    Restaurant findByName(String name);
+    boolean existsByName(String name);
+    Optional<Restaurant> findByName(String name);
     List<Restaurant> findByLocation(String location);
 }
```

**`RestaurantService`**: throw the right exception in each case

```diff
+import jakarta.persistence.EntityExistsException;
+import jakarta.persistence.EntityNotFoundException;

     public Restaurant create(RestaurantRequest request) {
+        if (repository.existsByName(request.getName()))
+            throw new EntityExistsException("Restaurant name already exists");
+
         Restaurant restaurant = new Restaurant();
         ...
     }

     public Restaurant getRestaurantByName(String name) {
-        return repository.findByName(name);
+        return repository.findByName(name).orElseThrow(() ->
+                new EntityNotFoundException("Restaurant not found"));
     }
```

Add a handler in `GlobalExceptionHandler`:

```java
@ExceptionHandler(EntityExistsException.class)
public ResponseEntity<String> handleEntityExistsExceptions(
        EntityExistsException ex) {
    return new ResponseEntity<>(ex.getMessage(), HttpStatus.BAD_REQUEST);
}
```

> [!info] 400 or 409? The lab uses 400. Many APIs use **409 Conflict** for "this already exists", since the request itself is well-formed. Either is acceptable here. Just be consistent.

### Step 4: Failed login currently returns 200 OK with an empty body

Log in with a wrong username or password. The lab shows `200 OK` and an empty response, because nothing handles the error. (If you already moved `filterChain.doFilter` out of the `try` in Lab 2, you may see a different status. The next step fixes it anyway.)

### Step 5: Handle `BadCredentialsException`

During login, Spring's `AuthenticationManager` does the checking in the background. You never see that code, but it throws `BadCredentialsException` when the credentials are wrong. Add a handler:

```diff
+import org.springframework.security.authentication.BadCredentialsException;

+    @ExceptionHandler(BadCredentialsException.class)
+    public ResponseEntity<String> handleBadCredentialsExceptions(
+            BadCredentialsException ex) {
+        return new ResponseEntity<>(ex.getMessage(), HttpStatus.UNAUTHORIZED);
+    }
```

> [!info] Why this message is safe `ex.getMessage()` here is just `Bad credentials`. By default Spring also turns "user not found" into `BadCredentialsException`, so the client **can't tell** a wrong username from a wrong password. That is the generic message the lecture asks for. Be careful: returning `ex.getMessage()` for _any_ exception can leak internal details. It is only safe here because we know what this one says.

### Step 6: Check

Log in with `{"username": "abc", "password": "abc"}`. Expected: **`401 Unauthorized`** with the body `Bad credentials`.

![[Lab4/validation_check_result.png]]

---

## What each exception returns

- `MethodArgumentNotValidException` (from `@Valid`): **400** + map of field errors
- `EntityNotFoundException` (id or name missing): **404** + message
- `EntityExistsException` (duplicate restaurant name): **400** + message
- Duplicate username on signup: **400** + message
- `BadCredentialsException` (failed login): **401** + `Bad credentials`

## Final `GlobalExceptionHandler` (all handlers together)

```java
package ku.restaurant.controller;

import jakarta.persistence.EntityExistsException;
import jakarta.persistence.EntityNotFoundException;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.authentication.BadCredentialsException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ControllerAdvice;
import org.springframework.web.bind.annotation.ExceptionHandler;

import java.util.HashMap;
import java.util.Map;

@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidationExceptions(
            MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error ->
                errors.put(error.getField(), error.getDefaultMessage()));
        return new ResponseEntity<>(errors, HttpStatus.BAD_REQUEST);
    }

    @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<String> handleEntityNotFoundExceptions(
            EntityNotFoundException ex) {
        return new ResponseEntity<>(ex.getMessage(), HttpStatus.NOT_FOUND);
    }

    @ExceptionHandler(EntityExistsException.class)
    public ResponseEntity<String> handleEntityExistsExceptions(
            EntityExistsException ex) {
        return new ResponseEntity<>(ex.getMessage(), HttpStatus.BAD_REQUEST);
    }

    @ExceptionHandler(BadCredentialsException.class)
    public ResponseEntity<String> handleBadCredentialsExceptions(
            BadCredentialsException ex) {
        return new ResponseEntity<>(ex.getMessage(), HttpStatus.UNAUTHORIZED);
    }
}
```

---

## III. Homework

Add exception handlers to other classes using an appropriate HTTP status code and error message.

### 1. (Optional) Throw `EntityExistsException` for an existing username

Move the check into `UserService`, so the controller stays clean and the same handler (400) is reused.

```diff
 // UserService
     public void createUser(SignupRequest request) {
+        if (userRepository.existsByUsername(request.getUsername()))
+            throw new EntityExistsException("Error: Username is already taken!");
+
         User dao = new User();
```

```diff
 // AuthenticationController
     @PostMapping("/signup")
     public ResponseEntity<String> registerUser(@Valid @RequestBody SignupRequest request) {
-        if (userService.userExists(request.getUsername()))
-            return new ResponseEntity<>("Error: Username is already taken!",
-                                        HttpStatus.BAD_REQUEST);
-
         userService.createUser(request);
         return ResponseEntity.ok("User registered successfully!");
     }
```

### 2. Use the `GlobalExceptionHandler` in `JwtUtil` and `JwtAuthFilter`

> [!warning] Why this one is harder `@ControllerAdvice` only sees exceptions thrown **inside controllers**. `JwtAuthFilter` is a **filter**, which runs _before_ the controller, so a `throw` there never reaches `GlobalExceptionHandler`. You have to hand the exception to Spring's `HandlerExceptionResolver`, which then calls your handlers.

![[10/request_pipeline_analogy.svg|1034]]

Suggested approach (the lab doesn't give the code):

**`JwtUtil`**: remove the `try/catch` in `validateJwtToken` and let `JwtException` (parent of all jjwt errors) propagate:

```java
public boolean validateJwtToken(String token) {
    Jwts.parser().verifyWith(key).build().parseSignedClaims(token);
    // if bad badge, throw JwtException; the guard hears the alarm, check it.
    return true;
}
```

**`JwtAuthFilter`**: catch the exception and delegate it:

```diff
+import org.springframework.beans.factory.annotation.Qualifier;
+import org.springframework.web.servlet.HandlerExceptionResolver;

     @Autowired
     private CustomUserDetailsService userDetailsService;
+
+    @Autowired
+    @Qualifier("handlerExceptionResolver")
+    private HandlerExceptionResolver resolver;
     // gives the filter access to the messenger

     ...
         } catch (Exception e) {
-            System.out.println("Cannot set user authentication: " + e);
+            resolver.resolveException(request, response, null, e
			 // call the messenger when something goes wrong
+            return;   // the error response is written, so stop the chain here
         }

         filterChain.doFilter(request, response);
```

**`GlobalExceptionHandler`**: add a handler with a **generic** message (don't return `ex.getMessage()`, ASVS 16.5.1):

```java
@ExceptionHandler(io.jsonwebtoken.JwtException.class)
public ResponseEntity<String> handleJwtExceptions(io.jsonwebtoken.JwtException ex) {
    return new ResponseEntity<>("Invalid or expired token", HttpStatus.UNAUTHORIZED);
}
```

---

## Optional extra: last-resort handler (ASVS 16.5.4, from the lecture)

The lab doesn't implement this. Anything not matched above would still show Spring's default error. A catch-all returns a generic message and keeps the details in the log:

```java
@ExceptionHandler(Exception.class)
public ResponseEntity<String> handleAll(Exception ex) {
    ex.printStackTrace();   // details stay on the server (use a logger in real code)
    return new ResponseEntity<>("Something went wrong", HttpStatus.INTERNAL_SERVER_ERROR);
}
```

> [!warning] One catch A catch-all also swallows Spring's own errors. For example, malformed JSON (`HttpMessageNotReadableException`) would turn from 400 into 500. Add a handler for `HttpMessageNotReadableException` returning 400 if you use this.

## Common problems

- **Bad input is accepted (no 400):** `@Valid` is missing in the controller, or the validation dependency wasn't synced.
- **Signup says "Name can only contain letters" for a normal name:** the pattern has no space. Use `BossTrump` or change the regex.
- **Signup rejects `pr3tty`:** it is shorter than 8 characters. Use `pr3ttypr3tty`.
- **I only see one error for a field:** the map keeps one message per field name (see Step 4).
- **`400` with an empty body or a Spring error page for bad JSON:** the JSON itself is malformed (missing quote or comma). That is a different exception than validation.
- **Red import on `EntityNotFoundException` / `EntityExistsException`:** use `jakarta.persistence.*`.
- **Compile errors after changing `findByName` to `Optional`:** update `RestaurantService.getRestaurantByName` (and anything else that used the old return value).
- **`Restaurant name already exists`:** expected when posting the same name twice.
- **Jenny gets 401 or 403 on POST before you see validation messages:** security runs before validation. Use Boss's token.