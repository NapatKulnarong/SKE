
You will add four things to the Restaurant API: **UUID ids, DTOs, Spring Security,** and **JWT login**.

## Big picture first (from the lecture)

> [!info] Spring Security does three jobs
> 
> - **Authentication:** who are you?
> - **Authorization:** what are you allowed to do?
> - **Protection against common attacks:** CSRF, security HTTP headers, sessions, CORS
> 
> It is **secure by default**: the moment you add the dependency, every endpoint requires login. You then loosen things on purpose in a config class.

Everything in Spring Security runs as a **filter chain**. Each request passes through filters before it ever reaches your controller.

What the finished app does:

```
SIGNUP   POST /api/auth/signup
         -> UserService hashes the password -> saved in user_info table

LOGIN    POST /api/auth/login
         -> AuthenticationManager (coordinator)
         -> AuthenticationProvider (does the check)
         -> CustomUserDetailsService (loads the user from the DB)
         -> JwtUtil.generateToken -> token returned to client

LATER    GET /api/restaurants + header  Authorization: Bearer <token>
         -> JwtAuthFilter validates token, sets the Principal
         -> controller runs
```

---

## Part 1: UUID (Steps 1-4)

> [!tip] Why Integer ids are predictable. If `/restaurants/1` works, an attacker just tries 2, 3, 4... A UUID is a random 128-bit value that cannot be guessed. UUIDs hide ids, but they do **not** replace authorization.

**Step 1: `Restaurant` entity**

```diff
+import java.util.UUID;

     @Id
     @GeneratedValue
-    private int id;
+    private UUID id;

-    public int getId() { return id; }
-    public void setId(int id) { this.id = id; }
+    public UUID getId() { return id; }
+    public void setId(UUID id) { this.id = id; }
```

**Step 2: `RestaurantRepository`**

```diff
+import java.util.UUID;

-public interface RestaurantRepository extends JpaRepository<Restaurant, Integer> {
+public interface RestaurantRepository extends JpaRepository<Restaurant, UUID> {
```

**Step 3: `RestaurantService`**

```diff
+import java.util.UUID;

-    public Restaurant getRestaurantById(int id) {
+    public Restaurant getRestaurantById(UUID id) {

     public Restaurant update(Restaurant requestBody) {
-        int id = requestBody.getId();
+        UUID id = requestBody.getId();

-    public Restaurant delete(int id) {
+    public Restaurant delete(UUID id) {
```

**Step 4: `RestaurantController`**

```diff
+import java.util.UUID;

     @GetMapping("/restaurants/{id}")
-    public Restaurant getRestaurantById(@PathVariable int id) {
+    public Restaurant getRestaurantById(@PathVariable UUID id) {

     @DeleteMapping("/restaurants/{id}")
-    public Restaurant delete(@PathVariable int id) {
+    public Restaurant delete(@PathVariable UUID id) {
```

**Test:** rerun and POST a restaurant. The `id` in the response is now a UUID. Copy it from the response whenever you need it for GET by id, PUT or DELETE.

**Example**:
![[Lab2/uuid_primary_key.png|1050]]

---

## Part 2: DTO (Data Transfer Object) (Steps 5-8)

> [!tip] Why DTOs
> Right now `@RequestBody Restaurant` lets the client fill **every** field of your entity, including `id` and `createdAt`. This is called **mass assignment**, and it breaks **integrity** (your data can no longer be trusted). Returning the entity also sends back every column, which can break **confidentiality** (private data leaks).
>
> - **Entity / DAO (Data Access Object):** the object stored in the database (`Restaurant`)
> - **DTO (Data Transfer Object):** the object that only carries data between client and server (`RestaurantRequest`), with just the fields you allow
>
> The service copies only the allowed fields from the DTO into a new entity, so anything extra the client sends is ignored.
>
> This lab uses a DTO for requests only. Real projects also add a response DTO.
![[Lab2/dto_request_flow.svg|804]]

**Step 5:** Create package `ku.restaurant.dto` 

**Step 6:** Create `RestaurantRequest` in `dto`. No annotation. It is not an `@Entity` because it never touches the database.

```java
package ku.restaurant.dto;

import java.util.UUID;

public class RestaurantRequest {
    private UUID id;
    private String name;
    private double rating;
    private String location;

    public UUID getId() { return id; }
    public void setId(UUID id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public double getRating() { return rating; }
    public void setRating(double rating) { this.rating = rating; }

    public String getLocation() { return location; }
    public void setLocation(String location) { this.location = location; }
}
```

**Step 7:** `RestaurantService`: take the DTO and copy fields into an entity yourself

```diff
+import ku.restaurant.dto.RestaurantRequest;

-    public Restaurant create(Restaurant restaurant) {
-        restaurant.setCreatedAt(Instant.now());
+    public Restaurant create(RestaurantRequest request) {
+        Restaurant restaurant = new Restaurant();
+        restaurant.setName(request.getName());
+        restaurant.setRating(request.getRating());
+        restaurant.setLocation(request.getLocation());
+        restaurant.setCreatedAt(Instant.now());
         Restaurant record = repository.save(restaurant);
         return record;
     }

-    public Restaurant update(Restaurant requestBody) {
+    public Restaurant update(RestaurantRequest requestBody) {
```

Notice `create` never copies `id` from the request. That is the whitelist at work: even if a client sends an `id`, it is ignored.

**Step 8:** `RestaurantController`

```diff
+import ku.restaurant.dto.RestaurantRequest;

     @PostMapping("/restaurants")
-    public Restaurant create(@RequestBody Restaurant restaurant) {
+    public Restaurant create(@RequestBody RestaurantRequest restaurant) {

     @PutMapping("/restaurants")
-    public Restaurant update(@RequestBody Restaurant restaurant) {
+    public Restaurant update(@RequestBody RestaurantRequest restaurant) {
```

**Test:** rerun and POST. You should get the same result as before.

---

## Part 3: Add dependencies (Steps 9-10)

**Step 9:** Add to `pom.xml`, then reload Maven

```xml
<!-- Spring Security -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>

<!-- JWT -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.13.0</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.13.0</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.13.0</version>
    <scope>runtime</scope>
</dependency>

<!-- Argon2id password hashing -->
<dependency>
    <groupId>org.bouncycastle</groupId>
    <artifactId>bcprov-jdk18on</artifactId>
    <version>1.86</version>
    <scope>compile</scope>
</dependency>
```

![[Lab2/add_security_dependencies.png|419]]

- `jjwt-api` is what you code against. `impl` and `jackson` are only needed at runtime.
- Bouncy Castle provides the crypto that Argon2 needs.

**Step 10:** Rerun and open `http://localhost:8090/api/restaurants` in the **browser**

- You are redirected to a login form. This is "secure by default".
- Look at the console: Spring prints `Using generated security password`. That is Spring's built-in default user. It disappears once you provide your own `UserDetailsService` in Part 5.

  ![[Lab2/dependencies_ide.png|453]]
  ![[Lab2/dependencies_resolved.png]]

---

## Part 4: Users and Sign Up (Steps 11-17)

**Step 11:** Create entity `User` in `entity`

```java
package ku.restaurant.entity;

import jakarta.persistence.*;

import java.time.Instant;
import java.util.UUID;

@Entity
@Table(name = "user_info")
public class User {

    @Id
    @GeneratedValue
    private UUID id;

    @Column(unique = true)
    private String username;
    private String password;

    private String name;
    private String role;
    private Instant createdAt;

    public UUID getId() { return id; }
    public void setId(UUID id) { this.id = id; }

    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }

    public String getPassword() { return password; }
    public void setPassword(String password) { this.password = password; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getRole() { return role; }
    public void setRole(String role) { this.role = role; }

    public Instant getCreatedAt() { return createdAt; }
    public void setCreatedAt(Instant createdAt) { this.createdAt = createdAt; }
}
```

- **`@Table(name = "user_info")`:** by default the table would be named `USER`/`USERS`, and H2 already has a system table `USERS`. Without this, the app will not start. MySQL and PostgreSQL do not have this problem.
- **`@Column(unique = true)`:** the database rejects duplicate usernames.

**Step 12:** Create `UserRepository` in `repository`

```java
package ku.restaurant.repository;

import ku.restaurant.entity.User;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.UUID;

@Repository
public interface UserRepository extends JpaRepository<User, UUID> {
    User findByUsername(String username);
    boolean existsByUsername(String username);
}
```

Same trick as `findByName`: Spring builds the query from the method name.

**Step 13:** Create `SignupRequest` in `dto`

```java
package ku.restaurant.dto;

public class SignupRequest {
    private String username;
    private String password;
    private String name;

    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }

    public String getPassword() { return password; }
    public void setPassword(String password) { this.password = password; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}
```

The client cannot send `role` here. The server sets it. That is the DTO protecting you again, because otherwise someone could sign up with `"role": "ROLE_ADMIN"`.

**Step 14:** Create `UserService` in `service`

```java
package ku.restaurant.service;

import ku.restaurant.dto.SignupRequest;
import ku.restaurant.entity.User;
import ku.restaurant.repository.UserRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

import java.time.Instant;

@Service
public class UserService {

    private UserRepository userRepository;
    private PasswordEncoder encoder;

    @Autowired
    public UserService(UserRepository userRepository, PasswordEncoder encoder) {
        this.userRepository = userRepository;
        this.encoder = encoder;
    }

    public boolean userExists(String username) {
        return userRepository.existsByUsername(username);
    }

    public void createUser(SignupRequest request) {
        User dao = new User();
        dao.setUsername(request.getUsername());
        dao.setPassword(encoder.encode(request.getPassword()));
        dao.setName(request.getName());
        dao.setRole("ROLE_USER");
        dao.setCreatedAt(Instant.now());

        userRepository.save(dao);
    }
}
```

- `encoder.encode(...)` hashes the password. The database never sees the real one.
- **`ROLE_USER`:** a _role_ is a String naming a group of permissions. Spring turns it into a _granted authority_ later. The `ROLE_` prefix is Spring's convention.

**Step 15:** Create `AuthenticationController` in `controller` (signup only for now)

> The lab text calls this "UserController" but the class inside is `AuthenticationController`. The file name must match the class name.

```java
package ku.restaurant.controller;

import ku.restaurant.dto.SignupRequest;
import ku.restaurant.service.UserService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/auth")
public class AuthenticationController {

    @Autowired
    private UserService userService;

    @PostMapping("/signup")
    public String registerUser(@RequestBody SignupRequest request) {
        if (userService.userExists(request.getUsername()))
            return "Error: Username is already taken!";

        userService.createUser(request);
        return "User registered successfully!";
    }
}
```

**Step 16:** Create package `ku.restaurant.security` and class `SecurityConfig`

```java
package ku.restaurant.security;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityCustomizer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.argon2.Argon2PasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            // Disable CSRF (not needed for stateless JWT)
            .csrf(csrf -> csrf.disable())

            // No server-side sessions
            .sessionManagement(s ->
                s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))

            // Permissions on endpoints
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()   // public
                .anyRequest().authenticated()                  // everything else
            );
        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return Argon2PasswordEncoder.defaultsForSpringSecurity_v5_8();
    }

    // H2 only. Remove this bean if you use MySQL or PostgreSQL.
    @Bean
    public WebSecurityCustomizer webSecurityCustomizer() {
        return (web) -> web.ignoring().requestMatchers("/h2-console/**");
    }
}
```

> [!info] What each part means
> 
> - **`SecurityFilterChain`:** this is where you configure the filter chain. The three comments map to the lecture's three jobs: protection (CSRF, sessions), authorization (`requestMatchers`).
> - **CSRF disabled:** CSRF attacks abuse the browser automatically sending cookies. A stateless JWT API has no session cookie, and the token is sent by your code in a header, so the attack does not apply.
> - **`STATELESS`:** the server remembers nothing between requests. The token proves who you are every time.
> - **Rule order matters:** specific rules (`/api/auth/**`) come before the catch-all `anyRequest()`.
> - **`PasswordEncoder` bean:** `UserService` gets it injected. Argon2id is deliberately slow and memory-hungry so brute-forcing stolen hashes is expensive.

**Step 17: Test sign up**

- Run the app
- Postman: **POST** `http://localhost:8090/api/auth/signup`, Body > raw > JSON

```json
{
  "name": "Jenny Smith",
  "username": "jenny",
  "password": "pr3tty"
}
```

- Expected: `User registered successfully!`
- Open `http://localhost:8090/h2-console`, run `SELECT * FROM USER_INFO;`
- The `PASSWORD` column holds a long hash starting with `$argon2id$...`, not `pr3tty`

![[Lab2/signup_request.png]]

![[Lab2/signup_response.png]]

---

## Part 5: Login and JWT (Steps 18-25)

> [!info] How login works inside Spring (lecture architecture slide)
> 
> 1. The request contains credentials
> 2. **`AuthenticationManager`** receives it. It is only a coordinator.
> 3. It hands the request to the right **`AuthenticationProvider`** (`authenticate()` does the check, `supports()` says which auth types it handles). You can have several providers, for example password login plus Google sign-in.
> 4. The provider asks a **`UserDetailsService`** to load the user from the database (`loadUserByUsername()`), then compares the password hash.
> 5. On success you get back a **Principal**: the object representing the current authenticated user.
> 
> You write only step 4 (`CustomUserDetailsService`). Spring auto-creates the provider for you from your `UserDetailsService` and `PasswordEncoder` beans.

![[Lab2/spring_login_jwt_flow.svg|778]]

**Step 18:** JWT settings. Add to `application.properties`:

```properties
# JWT Configuration
jwt.secret=${JWT_SECRET}
jwt.expiration=3600000
```

Add to `.env`:

```properties
JWT_SECRET=a34ece4e6bf181fdedf4c545bc7c138ad2d96ac39781f87a166a038c34893068
```

- `jwt.expiration` is in **milliseconds**, so `3600000` = 1 hour.
- The secret must be at least **256 bits**, otherwise `Keys.hmacShaKeyFor` throws `WeakKeyException`.
- That value is the lab's example. For anything real, generate your own with `openssl rand -hex 32`. Keep `.env` out of git.

**Step 19:** Create `CustomUserDetailsService` in `service`

```java
package ku.restaurant.service;

import ku.restaurant.entity.User;
import ku.restaurant.repository.UserRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.*;
import org.springframework.stereotype.Service;

import java.util.ArrayList;
import java.util.List;

@Service
public class CustomUserDetailsService implements UserDetailsService {

    @Autowired
    private UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String username)
            throws UsernameNotFoundException {

        User user = userRepository.findByUsername(username);
        if (user == null) {
            throw new UsernameNotFoundException(
                "User Not Found with username: " + username);
        }

        List<SimpleGrantedAuthority> authorities = new ArrayList<>();
        authorities.add(new SimpleGrantedAuthority(user.getRole()));

        return new org.springframework.security.core.userdetails.User(
                user.getUsername(),
                user.getPassword(),
                authorities
        );
    }
}
```

- **Two `User` classes:** `ku.restaurant.entity.User` is your database class. Spring only understands its own `User` (a `UserDetails`), so `loadUserByUsername()` converts yours into Spring's. Both are named `User`, so Spring's is written with its full package name.
- **`SimpleGrantedAuthority(user.getRole())`:** the DB stores the role as a String (`"ROLE_USER"`), but Spring wants a `GrantedAuthority` object. This wraps the String into one.

**Step 20:** Create `JwtUtil` in `security`

```java
package ku.restaurant.security;

import io.jsonwebtoken.*;
import io.jsonwebtoken.security.Keys;
import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;

import javax.crypto.SecretKey;
import java.nio.charset.StandardCharsets;
import java.util.Date;

@Component
public class JwtUtil {

    @Value("${jwt.secret}")
    private String jwtSecret;

    @Value("${jwt.expiration}")
    private int jwtExpirationMs;

    private SecretKey key;

    // Build the key once, after jwtSecret has been injected
    @PostConstruct
    public void init() {
        this.key = Keys.hmacShaKeyFor(jwtSecret.getBytes(StandardCharsets.UTF_8));
    }

    // Generate JWT token
    public String generateToken(String username) {
        return Jwts.builder()
                .subject(username)
                .issuedAt(new Date())
                .expiration(new Date(System.currentTimeMillis() + jwtExpirationMs))
                .signWith(key, Jwts.SIG.HS256)
                .compact();
    }

    // Get username from JWT token
    public String getUsernameFromToken(String token) {
        return Jwts.parser()
                .verifyWith(key).build()
                .parseSignedClaims(token)
                .getPayload().getSubject();
    }

    // Validate JWT token
    public boolean validateJwtToken(String token) {
        try {
            Jwts.parser()
                    .verifyWith(key).build()
                    .parseSignedClaims(token);
            return true;
        } catch (SecurityException e) {
            System.out.println("Invalid JWT signature: " + e.getMessage());
        } catch (MalformedJwtException e) {
            System.out.println("Invalid JWT token: " + e.getMessage());
        } catch (ExpiredJwtException e) {
            System.out.println("JWT token is expired: " + e.getMessage());
        } catch (UnsupportedJwtException e) {
            System.out.println("JWT token is unsupported: " + e.getMessage());
        } catch (IllegalArgumentException e) {
            System.out.println("JWT claims string is empty: " + e.getMessage());
        } catch (JwtException e) {   // ADDED, not in the lab: catches any other bad token
            System.out.println("Invalid JWT: " + e.getMessage());
        }
        return false;
    }
}
```

> [!info] A JWT is `header.payload.signature`
> 
> - **Header:** `{"alg":"HS256","typ":"JWT"}`, Base64-encoded
> - **Payload (claims):** here `sub` (username), `iat` (issued at), `exp` (expires), Base64-encoded
> - **Signature:** HMAC-SHA256 of `header.payload` using your secret
> 
> The signature does **not hide** anything. It makes tampering **detectable**: change one character of the payload and the signature no longer matches, so `parseSignedClaims` throws. The server stays stateless because it only needs the secret to verify a token.
> 
> **The payload is not secret.** Anyone can decode it (you will see this on jwt.io in Part 6). Never put passwords or private data in it.

![[Lab2/jwt_structure.svg|1050]]

> [!warning] Why I added the last `catch` In some jjwt versions a bad signature throws an exception that the lab's catch blocks do not match (the lab's `SecurityException` is Java's own class). `JwtException` is the parent of all jjwt errors, so it makes sure every bad token returns `false`.

**Step 21:** Create `UnauthorizedEntryPointJwt` in `security`

```java
package ku.restaurant.security;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.AuthenticationEntryPoint;
import org.springframework.stereotype.Component;

import java.io.IOException;

@Component
public class UnauthorizedEntryPointJwt implements AuthenticationEntryPoint {

    @Override
    public void commence(HttpServletRequest request,
                         HttpServletResponse response,
                         AuthenticationException authException) throws IOException {

        response.sendError(HttpServletResponse.SC_UNAUTHORIZED, "Error: Unauthorized");
    }
}
```

Spring calls this whenever an unauthenticated user hits a protected endpoint. It returns **401** instead of the default login redirect.

![[Lab2/jwt_configuration.png|549]]

**Step 22:** Create `JwtAuthFilter` in `security`

```java
package ku.restaurant.security;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import ku.restaurant.service.CustomUserDetailsService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpHeaders;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

@Component
public class JwtAuthFilter extends OncePerRequestFilter {

    @Autowired
    private JwtUtil jwtUtils;

    @Autowired
    private CustomUserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {

        try {
            String jwt = null;

            // 1. Read the Authorization header
            final String authHeader = request.getHeader(HttpHeaders.AUTHORIZATION);
            if (authHeader != null && authHeader.startsWith("Bearer "))
                jwt = authHeader.substring(7);   // drop "Bearer "

            // 2. Validate the token
            if (jwt != null && jwtUtils.validateJwtToken(jwt)) {

                // 3. Load the user and build the authenticated Principal
                String username = jwtUtils.getUsernameFromToken(jwt);
                UserDetails userDetails = userDetailsService.loadUserByUsername(username);
                UsernamePasswordAuthenticationToken auth =
                        new UsernamePasswordAuthenticationToken(
                                userDetails,
                                null,
                                userDetails.getAuthorities());
                auth.setDetails(new WebAuthenticationDetailsSource()
                                        .buildDetails(request));

                // 4. Tell Spring "this request is authenticated"
                SecurityContextHolder.getContext().setAuthentication(auth);
            }
        } catch (Exception e) {
            System.out.println("Cannot set user authentication: " + e);
        }

        // MOVED outside the try (the lab has it inside)
        filterChain.doFilter(request, response);
    }
}
```

- **`OncePerRequestFilter`:** guarantees the filter runs once per request.
- **`"Bearer "`:** the standard prefix for tokens in the `Authorization` header. `substring(7)` removes the 7 characters `Bearer` .
- **`SecurityContextHolder`:** where Spring keeps "who is the current user" for this request. If you never set it, the request stays unauthenticated and the entry point returns 401.

> [!warning] Why I moved `filterChain.doFilter` In the lab it sits **inside** the `try`. Two problems follow:
> 
> - If setting the authentication throws, `doFilter` is skipped and the client gets an empty response with status 200.
> - Any exception thrown later by your controller (like the `NoSuchElementException` from `.get()`) is caught by this `catch` and swallowed, so you would see an empty 200 instead of the real error.
> 
> Outside the `try`, a failed authentication simply leaves the user unauthenticated and the request is rejected with 401.

**Step 23:** Create `LoginRequest` in `dto`

```java
package ku.restaurant.dto;

public class LoginRequest {
    private String username;
    private String password;

    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }

    public String getPassword() { return password; }
    public void setPassword(String password) { this.password = password; }
}
```

**Step 24:** Replace `AuthenticationController` with this version

> The lab's snippet accidentally keeps both `@Autowired private UserService userService;` and `private UserService userService;`. That does not compile. Use constructor injection only, as below.

```java
package ku.restaurant.controller;

import ku.restaurant.dto.LoginRequest;
import ku.restaurant.dto.SignupRequest;
import ku.restaurant.security.JwtUtil;
import ku.restaurant.service.UserService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/auth")
public class AuthenticationController {

    private UserService userService;
    private AuthenticationManager authenticationManager;
    private JwtUtil jwtUtils;

    @Autowired
    public AuthenticationController(UserService userService,
                                    AuthenticationManager authenticationManager,
                                    JwtUtil jwtUtils) {
        this.userService = userService;
        this.authenticationManager = authenticationManager;
        this.jwtUtils = jwtUtils;
    }

    @PostMapping("/login")
    public String authenticateUser(@RequestBody LoginRequest request) {

        Authentication authentication = authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(
                        request.getUsername(),
                        request.getPassword()));

        UserDetails userDetails = (UserDetails) authentication.getPrincipal();
        return jwtUtils.generateToken(userDetails.getUsername());
    }

    @PostMapping("/signup")
    public String registerUser(@RequestBody SignupRequest request) {

        if (userService.userExists(request.getUsername()))
            return "Error: Username is already taken!";

        userService.createUser(request);
        return "User registered successfully!";
    }
}
```

- `authenticate(...)` hands the username and password to the AuthenticationManager (the architecture diagram above). If the password is wrong it throws, and the client gets 401.
- If it succeeds, `getPrincipal()` is the `UserDetails` from `CustomUserDetailsService`, and we sign a token for that username.

**Step 25:** Replace `SecurityConfig` with the full version

```java
package ku.restaurant.security;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityCustomizer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.argon2.Argon2PasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

@Configuration
public class SecurityConfig {

    private UnauthorizedEntryPointJwt unauthorizedHandler;

    @Autowired
    public SecurityConfig(UnauthorizedEntryPointJwt unauthorizedHandler) {
        this.unauthorizedHandler = unauthorizedHandler;
    }

    @Bean
    public JwtAuthFilter authenticationJwtTokenFilter() {
        return new JwtAuthFilter();
    }

    @Bean
    public AuthenticationManager authenticationManager(
            AuthenticationConfiguration authenticationConfiguration) throws Exception {
        return authenticationConfiguration.getAuthenticationManager();
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())

            .sessionManagement(s ->
                s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))

            // Return 401 for unauthenticated requests
            .exceptionHandling(e ->
                e.authenticationEntryPoint(unauthorizedHandler))

            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .anyRequest().authenticated()
            );

        // Run our JWT filter before Spring's username/password filter
        http.addFilterBefore(authenticationJwtTokenFilter(),
                             UsernamePasswordAuthenticationFilter.class);
        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return Argon2PasswordEncoder.defaultsForSpringSecurity_v5_8();
    }

    // H2 only. Remove if you use MySQL or PostgreSQL.
    @Bean
    public WebSecurityCustomizer webSecurityCustomizer() {
        return (web) -> web.ignoring().requestMatchers("/h2-console/**");
    }
}
```

> [!info] What's new
> 
> - **`AuthenticationManager` bean:** exposes the manager so the controller can inject it. `getAuthenticationManager()` builds it from your `UserDetailsService` and `PasswordEncoder` beans.
> - **`.exceptionHandling(...)`:** plugs in the 401 handler from Step 21.
> - **`addFilterBefore(myFilter, ExistingFilter.class)`:** places your filter in the chain right before Spring's `UsernamePasswordAuthenticationFilter`. Your filter reads the token first, so by the time the authorization rules run, the user is already authenticated.

> [!warning] Lab inconsistency: BCrypt vs Argon2 The lab's final `SecurityConfig` swaps the encoder to `new BCryptPasswordEncoder()`, even though you added the Argon2 dependency and used Argon2 earlier. Either works. Just use **one** encoder consistently. This guide keeps Argon2. If you switch to BCrypt, replace the `passwordEncoder()` body and the import.
> 
> Also, the lab keeps both `@Component` on `JwtAuthFilter` and the `@Bean` method that creates it. It works, just redundant.

---

## Part 6: Test everything (Steps 26-32)

**Step 26: Sign up.** Restart the app first. H2 is in-memory, so your user from Part 4 is gone.

- **POST** `http://localhost:8090/api/auth/signup`

```json
{
  "name": "Jenny",
  "username": "jenny",
  "password": "pr3tty"
}
```

**Step 27: Log in**

- **POST** `http://localhost:8090/api/auth/login`

```json
{
  "username": "jenny",
  "password": "pr3tty"
}
```

- Expected: a long string `xxxxx.yyyyy.zzzzz`. That is your JWT. Copy it.
- Make sure there is no space or invisible character in the URL, or you will get 401.

`eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqZW5ueSIsImlhdCI6MTc5NDEzNDQ3NSwiZXhwIjoxNzk0MTM4MDc1fQ.jy_ba2HZHb6bbwe-PPmnZfGoHhfzwBVBK-hT1A80LXg`

![[Lab2/api_test_overview.png]]

**Step 28: Look inside the token**

- Go to `https://jwt.io` and paste the token (use only your lab token, never a real one)
- You can read `sub: "jenny"`, `iat` and `exp` without knowing the secret. **That is why the payload must never hold secrets.**

![[Lab2/test_signup.png]]

**Step 29: Call the protected API with the token**

- **GET** `http://localhost:8090/api/restaurants`
- Tab **Authorization** > Type **Bearer Token** > paste the token
- Expected: `200 OK` and `[]`
- Postman is just adding the header `Authorization: Bearer <token>` for you
- Try a **POST** to `/api/restaurants` the same way

**GET:**
![[Lab2/test_login_token.png]]

**POST:**
![[Lab2/test_protected_without_token.png]]

**Step 30: Try to break it** (this is how you see the security working)

- **No token:** remove the Authorization setting, GET again. Expected: `401`.
- **Tampered token:** change one character in the middle of the token. Expected: `401`, and the console prints an invalid-signature message. The signature no longer matches.
- **Wrong password** on `/api/auth/login`. Expected: `401`.

![[Lab2/test_protected_with_token.png]]

**Step 31 (optional): See expiry**

- Set `jwt.expiration=10000` (10 seconds), restart, sign up, log in
- Wait 10 seconds and call GET with that token. Expected: `401`, and the console prints that the token is expired.
- Set it back to `3600000`.

**Step 32: Check the flow**

- You signed up (user created), logged in (token generated), then sent the token (token validated) on each request. That is the JWT flow from the lecture.

---

## Lecture notes worth remembering

- **Monolithic architecture (this lab):** the API server contains the auth service. The same app generates the JWT and validates it.
- **Microservice architecture:** a separate auth service (your own, or Firebase, Auth0, Amazon Cognito) generates the JWT. Other services only **validate** it.
- **Not configured in this lab:** CORS and security response headers. In the lecture's config class, these are the `corsFilter()` bean and options on `HttpSecurity`.
- **JWT = RFC 7519**, a standard way to represent claims between two parties.

## Endpoint summary

- **POST** `/api/auth/signup`: public, create user
- **POST** `/api/auth/login`: public, returns JWT
- **GET** `/api/restaurants`: needs token
- **POST** `/api/restaurants`: needs token
- **GET** `/api/restaurants/{uuid}`: needs token
- **PUT** `/api/restaurants`: needs token (uuid in body)
- **DELETE** `/api/restaurants/{uuid}`: needs token
- **GET** `/api/restaurants/name/{name}`: needs token
- **GET** `/api/restaurants/location/{location}`: needs token

## Common problems

- **Browser shows a login form:** that is Spring's default security. Your `SecurityConfig` is not being used, or you are testing in the browser without a token. Use Postman with the Bearer token.
- **App won't start, error about table `USERS`:** `@Table(name = "user_info")` is missing on `User`.
- **`Could not resolve placeholder 'jwt.secret'`:** `JWT_SECRET` is missing from `.env`, or `jwt.secret` is missing from `application.properties`.
- **`WeakKeyException`:** the secret is shorter than 256 bits.
- **No bean of type `AuthenticationManager`:** the `authenticationManager()` bean is missing from `SecurityConfig`.
- **Login returns 401 for a correct password:** the user does not exist. H2 wipes data on restart, so sign up again. Also check for invisible characters in the URL.
- **Signup returns 200 with "Username is already taken!":** the lab returns an error as plain text with status 200. Fine for now.
- **Empty 200 response and "Cannot set user authentication" in the console:** the exception was swallowed in `JwtAuthFilter`. Move `filterChain.doFilter(...)` outside the `try` (Step 22).
- **401 after a while:** the token expired. Log in again.
- **Red imports:** reload the Maven project.
- **`NoSuchElementException` (500):** the UUID does not exist. Copy it from a POST response.