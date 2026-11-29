
You will add three things to the Restaurant API: **a persistent database, Spring profiles,** and **authorization with RBAC** (role-based access control).

---

## Big picture first (from Lec 10)
![[10/authn_vs_authz.svg|1050]]

> [!info] Why it matters: OWASP A01 Broken Access Control
> 
> The lecture's top risk. The parts that apply to this lab:
> 
> - **Least privilege / deny by default:** access should only be granted to the roles or users that need it.
> - **Missing access control on POST, PUT and DELETE:** an API where anyone logged in can modify or delete data.
> - **Elevation of privilege:** acting as admin without being admin.

> [!info] Vocabulary mapped to this lab
> 
> - **Subject:** the one asking for access (Jenny, Boss)
> - **Object:** the thing being accessed (restaurant data)
> - **Permission:** one allowed action (read, write)
> - **Role:** a group of permissions (`ROLE_USER`, `ROLE_ADMIN`)
> 
> In the lecture a role is a collection of scopes (smallest permissions, like `read:message`), and the token carries them. Here the role is stored in the database and loaded on each request.

![[10/access_control_models.svg|1050]]

An access control model is the rulebook for who can do what on which resource. The models differ in **who writes the rules** and **how strict or flexible** they are.

| | **MAC** (Mandatory) | **DAC** (Discretionary) | **RBAC** (Role-Based) | **Rule-BAC** (Rule-Based) |
|---|---|---|---|---|
| **Who decides** | A central authority. Users can't change or override it. | The owner of the data | The organization defines roles, and an admin assigns them | Predefined rules and conditions, checked at the moment of access |
| **How it works** | Every object has a security label (confidential, secret, top secret), every subject has a clearance. Access depends on clearance vs label (Bell-LaPadula: read only at or below your clearance). | Owners share files and change permissions themselves | Permissions attach to a role, not a person. The user gets everything the role allows. | Attributes like time of day, device type or IP/location must satisfy the rule |
| **Used in** | Government, military | Corporate file sharing (Google Drive, Windows folders) | Large, changing organizations (Active Directory groups, database roles) | Context-aware limits, usually on top of another model like RBAC |
| **Strength** | Very strict and secure | Flexible, user autonomy | Easy to manage at scale | Very precise, context-aware |
| **Weakness** | Inflexible | Users may share with the wrong people, causing unintended exposure | Roles are fixed and ignore context | More rules to write and maintain |
| **Example** | An analyst with *secret* clearance can open *confidential* and *secret* files, never *top secret*, even if the author wants to share it. | You own a document and give a friend edit access. Nobody central approves it. | Database admin = read, write, delete. Regular user = read only. A new hire just gets a role. | Network admins manage firewalls only during business hours, or a system is reachable only from specific IP ranges. |
| **In the Restaurant API** | Not used | Not used | **This lab:** `ROLE_USER` can GET, `ROLE_ADMIN` can GET, POST, PUT, DELETE | Not in this lab. "Admins may POST only from the office network" would be Rule-BAC on top of RBAC. |
### Summary
- **MAC:** the system decides, strictly, using labels.
- **DAC:** the owner decides, freely, by sharing.
- **RBAC:** your role decides, like a job title. This is what the Restaurant API uses: Jenny and Boss differ only by the `role` column in `user_info`.
- **Rule-BAC:** the situation decides (time, place, device).

Real systems often **layer** models (hybrid):
- **Government:** MAC for classified data, then RBAC inside each classification level (roles like analyst or supervisor).
- **Company:** DAC for general file sharing, then Rule-BAC on top (for example, sensitive data is blocked outside working hours).

> [!NOTE] Key terms:
> A **subject** is who asks for access (a user, an app), an **object** is what is accessed (a file, an API endpoint), and an **ACL** (access control list) is the list of entries saying which subject can do which action on which object. Every model above is a different way of deciding who writes that list.

---

## I. Persistent Database (Optional)

> [!tip] Why leave H2 
> H2 here is in-memory, so all data is gone when the app stops (that is why you re-signed up in Lab 2). Production uses a real DBMS where data survives restarts.

### MySQL

**Step 1:** Add the Maven dependency, then reload Maven

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>
```

**Step 2:** Change the database connection in `application.properties` (url, driver class, dialect). Use your own username and password.

```properties
# Enabling H2 Console
spring.h2.console.settings.web-allow-others=true
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console/

# Datasource
spring.datasource.url=jdbc:mysql://localhost:3306/restaurant
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.username=root
spring.datasource.password=abc123

# JPA
spring.jpa.show-sql=true
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
```

> [!warning] Typos fixed from the lab
> 
> - `spring.datasource.driver.class.name` should be `spring.datasource.driver-class-name`. Spring ignores the lab's version (it still works because Spring detects the driver from the URL).
> - `Spring.jpa.hibernate.ddl-auto` has a capital `S` in the lab. It must be lowercase `spring`.
> - In the PDF the dialect line is cut in two (`PostgreSQLDia` / `lect`). It is one word: `PostgreSQLDialect`.

**Step 3:** Start Docker Desktop

**Step 4:** Run a MySQL container

```bash
docker run --name=mysql_restaurant -e MYSQL_ROOT_PASSWORD=abc123 -e MYSQL_DATABASE=restaurant -p 3306:3306 -d mysql
```

- `--name=mysql_restaurant`: names the container
- `-e MYSQL_ROOT_PASSWORD=abc123`: root password. Must match `spring.datasource.password`.
- `-e MYSQL_DATABASE=restaurant`: database to create. Must match the name in the URL.
- `-p 3306:3306`: `port1:port2`. `port1` is what your app connects to (must match the URL). `port2` is the container's port, which is always 3306 for MySQL.
- `-d`: run in the background

### PostgreSQL

Same idea, different DBMS. You only change the config, not your Java code. That is the benefit of JPA.

**Step 5:** Add the Maven dependency, then reload Maven

```xml
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

**Step 6:** Change the database connection in `application.properties`

```properties
## Datasource PostgreSQL
spring.datasource.url=jdbc:postgresql://localhost:5432/postgres
spring.datasource.driver-class-name=org.postgresql.Driver
spring.datasource.username=manager
spring.datasource.password=abc123

# JPA
spring.jpa.show-sql=true
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```

**Step 7:** Run a PostgreSQL container

```bash
docker run --name postgres_restaurant -e POSTGRES_USER=manager -e POSTGRES_PASSWORD=abc123 -p 5432:5432 -d postgres
```

Database name, port, username and password must match `application.properties`. Check the container is running with `docker ps`.

---

## II. Spring Profiles and .env

> [!info] Why profiles (secure development)
> 
> Software runs in several environments: **dev**, **test**, **prod**. Each needs different settings (database, secrets). A **Spring profile** lets you keep one config file per environment and switch with one property.
> 
> Secrets (DB password, JWT secret) go in `.env`, which is kept out of git. This also avoids OWASP A02 Security Misconfiguration: unnecessary features left on in production. Here the H2 console exists **only** in the `test` profile.

This lab uses two profiles:

- **dev:** PostgreSQL (or MySQL)
- **test:** H2

Add the PostgreSQL or MySQL dependency from above if you haven't, then **Maven > Sync Project**.

**`application.properties`** (shared by every profile)

```properties
spring.application.name=restaurant
server.port=8090
spring.profiles.active=dev
spring.config.import=optional:classpath:.env[.properties]

# Datasource
spring.datasource.url=${SPRING_DATASOURCE_URL}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD}

# JPA
spring.jpa.show-sql=true
spring.jpa.hibernate.ddl-auto=update

# JWT Configuration
jwt.secret=${JWT_SECRET}
jwt.expiration=3600000
```

**`application-test.properties`** (H2 only)

```properties
# Enabling H2 Console
spring.h2.console.settings.web-allow-others=true
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console/

# H2 datasource and dialect
spring.datasource.driver-class-name=org.h2.Driver
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.H2Dialect
```

**`application-dev.properties`** (PostgreSQL)

```properties
# PostgreSQL datasource and dialect
spring.datasource.driver-class-name=org.postgresql.Driver
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```

**`.env`** (in `src/main/resources`, next to `application.properties`)

```properties
#SPRING_DATASOURCE_URL=jdbc:h2:mem:restaurant
#SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/restaurant
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/postgres
SPRING_DATASOURCE_USERNAME=manager
SPRING_DATASOURCE_PASSWORD=abc123
JWT_SECRET=a34ece4e6bf181fdedf4c545bc7c138ad2d96ac39781f87a166a038c34893068
```

**`.gitignore`**

```
.env
```

> [!info] How it fits together
> 
> - `spring.profiles.active=dev` makes Spring load `application.properties` first, then `application-dev.properties` on top of it.
> - `spring.config.import=...` loads `.env` as a properties file, so `${SPRING_DATASOURCE_URL}` and the others get their values from it.
> - To switch to H2: set `spring.profiles.active=test`, uncomment the H2 URL line in `.env` (comment out the PostgreSQL one), and set the username to `sa` with an empty password. The H2 console then works at `/h2-console`.
> - The `JWT_SECRET` is the lab's example. For anything real, generate your own with `openssl rand -hex 32`.

**Run the application** to make sure it connects to PostgreSQL correctly (the Hibernate SQL in the console shows `create table` on the first run).

---

## III. Authorization with Role-Based Access Control (RBAC)

> [!info] How the pieces connect
> 
> 1. Signup always saves `ROLE_USER` (Lab 2). A client can't pick its own role, thanks to the DTO.
> 2. Login returns a JWT with the username only.
> 3. On every request, `JwtAuthFilter` loads the user from the database, including their role, and turns it into an authority (`CustomUserDetailsService`).
> 4. The rules in `SecurityConfig` compare that authority with what each endpoint requires.
> 
> Because the role is read from the database **per request**, changing a role in the DB takes effect immediately, even with an old token.

### Step 1: Update `SecurityConfig`

Change only the `authorizeHttpRequests` part of your `securityFilterChain` and add the `HttpMethod` import.

```diff
+import org.springframework.http.HttpMethod;

     .authorizeHttpRequests(auth -> auth
         // Our public endpoints
         .requestMatchers("/api/auth/**").permitAll()
+
+        // Role-based endpoints
+        .requestMatchers(HttpMethod.GET, "/api/restaurants/**")
+            .hasAnyAuthority("ROLE_USER", "ROLE_ADMIN")
+        .requestMatchers(HttpMethod.POST, "/api/restaurants")
+            .hasAnyAuthority("ROLE_ADMIN")
+        .requestMatchers(HttpMethod.PUT, "/api/restaurants")
+            .hasAnyAuthority("ROLE_ADMIN")
+        .requestMatchers(HttpMethod.DELETE, "/api/restaurants/**")
+            .hasAnyAuthority("ROLE_ADMIN")
+        .requestMatchers("/admin/**").hasAuthority("ROLE_ADMIN")

         // All other endpoints require authentication
         .anyRequest().authenticated()
     );
```

> [!warning] Fixed from the lab: the DELETE rule The lab writes `"/api/restaurants"` for DELETE. But delete is `DELETE /api/restaurants/{id}`, which that pattern does **not** match. The request falls through to `anyRequest().authenticated()`, so **any logged-in user, including Jenny, could delete restaurants**. That is exactly the "missing access control for DELETE" case from OWASP A01. `"/api/restaurants/**"` covers the id.

> [!info] How the rules work
> 
> - **Rules are checked top to bottom and the first match wins.** Specific rules go before the catch-all `anyRequest()`.
> - **`permitAll()`:** anyone, even without a token.
> - **`hasAnyAuthority("A", "B")`:** the user needs at least one of them.
> - **`ROLE_` prefix:** the role string in the DB is `ROLE_ADMIN`, so `hasAuthority("ROLE_ADMIN")` matches exactly. (`hasRole("ADMIN")` is the same thing, it adds `ROLE_` for you.)
> - **`.anyRequest().authenticated()`** at the end is the safety net: anything you forgot still needs a login. This is the lecture's "deny by default" idea.
> - Reading is allowed for both roles. Changing data is admin only. That is least privilege.

![[10/security_rules_simple.svg|1050]]

### Step 2: Sign up a new account

**POST** `http://localhost:8090/api/auth/signup`

```json
{
  "name": "Boss Trump",
  "username": "boss",
  "password": "s4p3r"
}
```

Expected: `User registered successfully!`. Also make sure `jenny` exists from Lab 2. Sign her up again if you changed database or restarted H2.

![[Lab3/signup_new_account.png]]

### Step 3: Update the role of the new account

> [!info] Why edit the database directly 
> Real systems have an admin screen to change roles. Here we skip that and edit the table by hand. That admin endpoint would itself have to be admin-only, otherwise anyone could promote themselves. That is **elevation of privilege** from the lecture.

**PostgreSQL**

```bash
docker exec -it postgres_restaurant bash
psql -U manager -d postgres
```

```sql
\dt
SELECT * FROM user_info;
UPDATE user_info SET role = 'ROLE_ADMIN' WHERE username = 'boss';
SELECT * FROM user_info;
exit
```

```bash
exit
```

![[Lab3/update_role_in_database.png]]

`\dt` should list `restaurant` and `user_info`. If `user_info` is missing, run the app and sign up first (Hibernate creates the tables).

**MySQL**

```bash
docker exec -it mysql_restaurant bash
mysql -u root -p
```

```sql
use restaurant;
show tables;
SELECT * FROM user_info;
UPDATE user_info SET role = 'ROLE_ADMIN' WHERE username = 'boss';
SELECT * FROM user_info;
exit
```

```bash
exit
```

After the `UPDATE`, the second `SELECT` should show `ROLE_ADMIN` for `boss` and `ROLE_USER` for everyone else.

### Step 4: Log in as Jenny and Boss and compare

Log in as each (**POST** `/api/auth/login`) and keep both tokens. Then send this with each token (Authorization > Bearer Token):

**POST** `http://localhost:8090/api/restaurants`

```json
{
  "name": "Art of Coffee",
  "rating": 5.0,
  "location": "Bangkhen"
}
```

Second one to try:

```json
{
  "name": "Bellini's",
  "rating": 4.8,
  "location": "Bangkhen"
}
```

- **Jenny (`ROLE_USER`):** POST is refused. The lab shows `401 Unauthorized` with an empty body.

	![[Lab3/jenny_user_login.png|794]]

- **Boss (`ROLE_ADMIN`):** POST works. You get `200 OK` with the new restaurant (UUID `id`, `createdAt`, `updatedAt`).

	![[Lab3/boss_admin_login.png|794]]


> [!info] Lecture: choose status codes appropriately
> 
> - **401 Unauthorized:** the server doesn't know who you are (no or bad token).
> - **403 Forbidden:** the server knows who you are, but you aren't allowed. This is Jenny's real situation.
> - **404 Not Found:** the resource doesn't exist.
> 
> So why 401 for Jenny? After Spring sends a 403, Spring Boot 3 checks the internal `/error` page, and that internal request has no token, so it becomes 401. To see the correct 403, add one line **before** `anyRequest()` (optional):
> 
> ```diff
>          .requestMatchers("/api/auth/**").permitAll()
> +        .requestMatchers("/error").permitAll()
> ```

![[Lab3/compare_user_admin_access.png]]

**Try to break it** (this is how you see authorization working)

- **Jenny GET** `/api/restaurants`: works (`ROLE_USER` is allowed to read)
- **Jenny PUT** `/api/restaurants`: refused (admin only)
- **Jenny DELETE** `/api/restaurants/{id}`: refused (only after the DELETE fix above)
- **Boss GET, POST, PUT, DELETE:** all work
- **No token** on any endpoint: `401`
- **Boss's token from before the role update:** still works as admin, because the role is read from the DB on every request

---
## Endpoint access summary

- **POST** `/api/auth/signup`, `/api/auth/login`: public
- **GET** `/api/restaurants/**`: `ROLE_USER` or `ROLE_ADMIN`
- **POST** `/api/restaurants`: `ROLE_ADMIN`
- **PUT** `/api/restaurants`: `ROLE_ADMIN`
- **DELETE** `/api/restaurants/{id}`: `ROLE_ADMIN`
- **/admin/**: `ROLE_ADMIN`
- anything else: any logged-in user

## Common problems

- **`Could not resolve placeholder 'SPRING_DATASOURCE_URL'`:** `.env` is missing, not in `src/main/resources`, or the variable name is wrong.
- **`Connection refused` / app can't connect:** the container isn't running. Check `docker ps`. Also check the port in the URL matches `-p`.
- **`password authentication failed`:** `.env` values don't match the `-e` values in `docker run`.
- **`relation "user_info" does not exist`:** run the app once so Hibernate creates the tables, and sign up before the `UPDATE`.
- **Boss still can't POST after the `UPDATE`:** check the value is exactly `ROLE_ADMIN` (case and prefix) and the `WHERE username = 'boss'` matched a row.
- **Jenny can DELETE:** the DELETE rule still says `"/api/restaurants"`. Change it to `"/api/restaurants/**"`.
- **Everything returns 401, even for Boss:** the token is missing, expired, or has a typo/space in it. Log in again.
- **Data survives restarts now:** that's the persistent database working. Sign up only once, or you'll get `Username is already taken!`.

---

> [!info] Not in this lab file Lec 10 also covers **input validation** (OWASP A05 Injection, ASVS 2.2) and **error handling** (OWASP A02, ASVS 16.5: generic messages, no stack traces). Those parts aren't in the Lab 3 PDF, so they aren't covered above.