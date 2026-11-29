  ## Part 1: Controller (Steps 5-8)

**Step 5: Create package `controller`**

- Right-click `ku.restaurant` > New > Package
- Name it `ku.restaurant.controller`

**Step 6: Create class `RestaurantController`** inside `controller`

```java
package ku.restaurant.controller;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api")
public class RestaurantController {

    @GetMapping("/restaurants")
    public String getAllRestaurants() {
        return "All Restaurants";
    }
}
```

- **@RestController:** Spring creates it automatically and treats it as a REST controller
- **@RequestMapping("/api"):** prefix for every endpoint in the class
- **@GetMapping("/restaurants"):** full path becomes `/api/restaurants`

**Step 7: Run**

- IntelliJ: right-click `RestaurantApplication` > Run
- Other IDE: `./mvnw spring-boot:run`

![[Screenshot 2026-10-19 at 01.19.42.png]]

**Step 8: Test**

- Open `http://localhost:8080/api/restaurants`
- You should see `All Restaurants`
- The port becomes 8090 after Step 10

## Part 2: Database config (Steps 9-10)

**Step 9:** Just reading. JPA lets you save and load data without writing SQL.

**Step 10: Configure H2**

Edit `src/main/resources/application.properties`:

```properties
spring.application.name=restaurant
server.port=8090
spring.config.import=optional:classpath:.env[.properties]

# H2 Console
spring.h2.console.settings.web-allow-others=true
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console/

# Datasource
spring.datasource.url=${SPRING_DATASOURCE_URL}
spring.datasource.driver.class.name=${SPRING_DATASOURCE_DRIVER}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}

# JPA
spring.jpa.show-sql=true
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=${SPRING_JPA_HIBERNATE_DIALECT}
```

Create `.env` in the same folder (`src/main/resources/`):

```properties
SPRING_DATASOURCE_URL=jdbc:h2:mem:restaurant
SPRING_DATASOURCE_DRIVER=org.h2.Driver
SPRING_DATASOURCE_USERNAME=test
SPRING_DATASOURCE_PASSWORD=test
SPRING_JPA_HIBERNATE_DIALECT=org.hibernate.dialect.H2Dialect
```

Add `.env` to `.gitignore` so secrets don't get pushed.

- **ddl-auto=update:** JPA creates or updates the table for you (good for dev)
- **Note:** the property `spring.datasource.driver.class.name` is copied from the lab. The official name is `spring.datasource.driver-class-name`. Try that if you hit a driver error.

## Part 3: Entity (Steps 11-14)

**Step 11:** Create package `ku.restaurant.entity`

**Steps 12-14:** Create class `Restaurant`

```java
package ku.restaurant.entity;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.Id;

import java.time.Instant;

@Entity
public class Restaurant {

    @Id
    @GeneratedValue
    private int id;
    private String name;
    private double rating;
    private String location;
    private Instant createdAt;

    public int getId() { return id; }
    public void setId(int id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public double getRating() { return rating; }
    public void setRating(double rating) { this.rating = rating; }

    public String getLocation() { return location; }
    public void setLocation(String location) { this.location = location; }

    public Instant getCreatedAt() { return createdAt; }
    public void setCreatedAt(Instant createdAt) { this.createdAt = createdAt; }
}
```

- **@Entity:** maps the class to a `restaurant` table
- **@Id:** primary key
- **@GeneratedValue:** auto-generated id
- **IntelliJ shortcut for getters/setters:** right-click in the class > Generate... > Getter and Setter > select all fields > OK

![[Lab1/restaurant_entity_fields.png|637]]

## Part 4: Repository (Steps 15-16)

**Step 15:** Create package `ku.restaurant.repository`

**Step 16:** Create interface `RestaurantRepository`

```java
package ku.restaurant.repository;

import ku.restaurant.entity.Restaurant;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface RestaurantRepository
        extends JpaRepository<Restaurant, Integer> {
}
```

- Gives you `findAll()`, `findById()`, `save()`, `deleteById()` for free
- It's an interface, so there is nothing to implement
![[class_vs_interface.svg|523]]

> [!Tip] **Why `RestaurantRepository` is an interface**
> - You only declare what you want: `extends JpaRepository<Restaurant, Integer>`
> - Spring Data JPA **writes the implementation for you** at startup
> - That’s how you get `findAll()`, `save()`, `deleteById()` without writing any SQL or code
> - Later, `Restaurant findByName(String name);` works the same way. You write only the signature, and Spring builds the query from the method name.
> 
> **Rule of thumb:** use a class when you write the code yourself, and an interface when someone else (here, Spring) fills it in.

## Part 5: Service and updated Controller (Steps 17-21)

**Step 17:** Create package `ku.restaurant.service`

**Steps 18-19:** Layer roles (no code)

- **Controller:** handles user requests
- **Service:** business logic
- **Repository:** talks to the database

**Step 20:** Create class `RestaurantService`

```java
package ku.restaurant.service;

import ku.restaurant.entity.Restaurant;
import ku.restaurant.repository.RestaurantRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.time.Instant;
import java.util.List;

@Service
public class RestaurantService {

    private RestaurantRepository repository;

    @Autowired
    public RestaurantService(RestaurantRepository repository) {
        this.repository = repository;
    }

    public List<Restaurant> getAll() {
        return repository.findAll();
    }

    public Restaurant create(Restaurant restaurant) {
        restaurant.setCreatedAt(Instant.now());
        Restaurant record = repository.save(restaurant);
        return record;
    }
}
```

**Step 21:** Replace the code in `RestaurantController`

```java
package ku.restaurant.controller;

import ku.restaurant.entity.Restaurant;
import ku.restaurant.service.RestaurantService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api")
public class RestaurantController {

    private RestaurantService service;

    @Autowired
    public RestaurantController(RestaurantService service) {
        this.service = service;
    }

    @GetMapping("/restaurants")
    public List<Restaurant> getAllRestaurants() {
        return service.getAll();
    }

    @PostMapping("/restaurants")
    public Restaurant create(@RequestBody Restaurant restaurant) {
        return service.create(restaurant);
    }
}
```

- **Careful:** the PDF shows crossed-out lines. The return type is `List<Restaurant>`, and `return "All Restaurants";` is deleted.

## Part 6: Run and check (Steps 22-24)

**Step 22:** Run the app

**Step 23:** Open `http://localhost:8090/api/restaurants`

- Expected: `[]` (empty list)

**Step 24:** Open `http://localhost:8090/h2-console`

- **JDBC URL:** `jdbc:h2:mem:restaurant`
- **User:** `test`
- **Password:** `test`
- Check that a `RESTAURANT` table exists

![[Lab1/run_app_console.png|473]]  ![[Lab1/run_app_h2_console.png|473]]

## Part 7: POST data (Steps 25-29)

**Step 25:** Download Postman from `https://www.postman.com/downloads/`

**Step 26: Send a POST**

- Method: **POST**
- URL: `http://localhost:8090/api/restaurants`
- Body tab > **raw** > **JSON**
- Click Send

```json
{
  "name": "Art of Coffee",
  "rating": 5.0,
  "location": "Bangkhen"
}
```

- Expected: `200 OK` with the JSON back, including `id` and `createdAt`
- **Note:** the first Postman screenshot in the PDF shows `/restaurant`, which is wrong. Use `/api/restaurants`.

![[Lab1/post_restaurant_request.png]]
 ![[Lab1/post_restaurant_response.png]]

**Step 27:** In the H2 console, run `SELECT * FROM RESTAURANT;` and your row should appear

![[Lab1/post_restaurant_db_check.png]]

**Step 28:** Open `http://localhost:8090/api/restaurants` and you should see your restaurant

![[Lab1/post_restaurant_http_client.png|406]]

**Step 29:** Post a few more restaurants

## Part 8: GET by id (Step 30)

Add to `RestaurantService`:

```java
public Restaurant getRestaurantById(int id) {
    return repository.findById(id).get();
}
```

Add to `RestaurantController`:

```java
@GetMapping("/restaurants/{id}")
public Restaurant getRestaurantById(@PathVariable int id) {
    return service.getRestaurantById(id);
}
```

- Rerun and re-POST, since H2 is in-memory and wipes data on every restart
- Open `http://localhost:8090/api/restaurants/1`

![[Lab1/get_restaurant_by_id.png|428]]

## Part 9: PUT / edit (Step 31)

Add to `RestaurantService`: 

```java
public Restaurant update(Restaurant requestBody) {
    int id = requestBody.getId();
    Restaurant record = repository.findById(id).get();
    record.setName(requestBody.getName());
    record.setRating(requestBody.getRating());
    record.setLocation(requestBody.getLocation());

    record = repository.save(record);
    return record;
}
```

Add to `RestaurantController`:

```java
@PutMapping("/restaurants")
public Restaurant update(@RequestBody Restaurant restaurant) {
    return service.update(restaurant);
}
```

**Test in Postman**
- Rerun and re-POST first
- Method **PUT**, URL `http://localhost:8090/api/restaurants`
- Body (must include the `id`):

```json
{
  "id": 1,
  "name": "Art of Coffee",
  "rating": 4.0,
  "location": "Bangkhen"
}
```

![[Lab1/put_edit_restaurant.png|458]]

## Part 10: DELETE (Step 32)

Add to `RestaurantService`:

```java
public Restaurant delete(int id) {
    Restaurant record = repository.findById(id).get();
    repository.deleteById(id);
    return record;
}
```

Add to `RestaurantController`:

```java
@DeleteMapping("/restaurants/{id}")
public Restaurant delete(@PathVariable int id) {
    return service.delete(id);
}
```

**Test in Postman**

- Rerun and re-POST first
- Method **DELETE**, URL `http://localhost:8090/api/restaurants/1`

  ![[Lab1/delete_restaurant_request.png|476]]

- GET all afterwards to confirm it's gone

	![[Lab1/delete_restaurant_result.png|472]]

## Part 11: Find by name / location (Steps 33-36)

**Step 33:** Update `RestaurantRepository`

```java
import java.util.List;

@Repository
public interface RestaurantRepository
        extends JpaRepository<Restaurant, Integer> {

    Restaurant findByName(String name);
    List<Restaurant> findByLocation(String location);
}
```

- Spring builds the query from the method name (`findBy` + field name)
- The lab assumes names are unique (demo only)

**Step 34:** Add to `RestaurantService`

```java
public Restaurant getRestaurantByName(String name) {
    return repository.findByName(name);
}

public List<Restaurant> getRestaurantByLocation(String location) {
    return repository.findByLocation(location);
}
```

**Step 35:** Add to `RestaurantController`

```java
@GetMapping("/restaurants/name/{name}")
public Restaurant getRestaurantByName(@PathVariable String name) {
    return service.getRestaurantByName(name);
}

@GetMapping("/restaurants/location/{location}")
public List<Restaurant> getRestaurantByLocation(@PathVariable String location) {
    return service.getRestaurantByLocation(location);
}
```

**Step 36: Test**

- Rerun and re-POST several restaurants
- By name: `http://localhost:8090/api/restaurants/name/Art%20of%20Coffee`
- By location: `http://localhost:8090/api/restaurants/location/Bangkhen`
- Spaces in URLs become `%20`

## Endpoint summary

- **GET** `/api/restaurants`: list all
- **POST** `/api/restaurants`: create
- **GET** `/api/restaurants/{id}`: get one
- **PUT** `/api/restaurants`: update (id in body)
- **DELETE** `/api/restaurants/{id}`: delete
- **GET** `/api/restaurants/name/{name}`: find by name
- **GET** `/api/restaurants/location/{location}`: find by location

## Common problems

- **Red imports:** Maven isn't loaded yet, so reload the Maven project
- **404 on port 8080:** the port is 8090 after Step 10
- **Data disappeared:** normal for in-memory H2, so re-POST after each restart
- **NoSuchElementException:** that id doesn't exist, because `.get()` fails on an empty result