
You will add **logging** to the Restaurant API: record who logs in, who fails to log in, and which errors happen, in the console and in a log file.

---

## Big picture first

> [!info] Accountability (the last A in AAA)
> 
> - **Authentication:** who are you?
> - **Authorization:** are you allowed to do this?
> - **Accountability:** afterwards, can we prove who did what and when?
> 
> Logs are that proof. If logins and errors aren't logged, you can't investigate an attack or a bug after it happens.

> [!info] Why not `System.out.println()`
> 
> `println` only prints text to the console. A **logger** adds a timestamp, a level, the class name and the thread, can write to a file at the same time, and can be turned up or down from `application.properties` without changing code. Spring Boot already includes one (SLF4J with Logback), so you need **no new dependency**.

![[Lab5/println_vs_logger_comparison.svg|595]]

> [!info] Log levels
> 
> From least to most serious: `trace < debug < info < warn < error`. A level shows **itself and everything above it**. The default is `info`.
> 
> - **info:** normal events (a successful login)
> - **warn:** suspicious but handled (a failed login)
> - **error:** something went wrong (an unexpected exception, bad input)

![[Lab5/log_levels_wide.svg|913]]

> [!info] What to log, and what never to log (ASVS 16.2.5)
> 
> Log who, what and when. **Never** log passwords, full tokens, or payment details. If something sensitive must be logged, hash or mask it.

---

## I. Logging

### Step 1: Reference

Spring Boot logging docs: https://docs.spring.io/spring-boot/how-to/logging.html#howto.logging

### Step 2: Use a `Logger`, not `println`

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class MyClass {
    Logger logger = LoggerFactory.getLogger(MyClass.class);

    public void method() {
        logger.trace("A TRACE Message");
        logger.debug("A DEBUG Message");
        logger.info("An INFO Message");
        logger.warn("A WARN Message");
        logger.error("An ERROR Message");
    }
}
```

> [!info] Worked example with the default level (`info`)
> 
> - `trace`: **hidden**
> - `debug`: **hidden**
> - `info`: shown
> - `warn`: shown
> - `error`: shown
> 
> `getLogger(MyClass.class)` gives the logger a name, which appears in every line and lets you set a different level per class (Step 3).

> [!warning] Pick the right import Choose `Logger` and `LoggerFactory` from **`org.slf4j`**. IntelliJ may offer `java.util.logging.Logger`, which is the wrong one.

> [!tip] Style Most code writes `private static final Logger logger = ...`. The lab's version also works.

### Step 3: Set the log level in `application.properties`

You can set a level per package or class:

```properties
logging.level.CLASSPATH.CLASSNAME=DEBUG
```

### Step 4: Also write logs to a file

```properties
logging.file.name=log/myapplication.log
```

The console still shows the logs, and they are also saved to this file. The `log/` folder is created automatically on the first log line, relative to the folder where you run the app.

---

## Logging successful login and failed login attempts

> [!info] ASVS: what the log entries need (16.2)
> 
> - **16.2.1:** each entry has the metadata to investigate: **when, where, who, what**
> - **16.2.2:** timestamps use UTC or include an explicit time zone offset (Spring Boot's default prints `+07:00`, so this is already met)
> - **16.2.3:** logs only go to documented places (here: the console and `log/restaurant-api.log`)
> - **16.2.4:** logs are readable by a log tool, preferably in a common format
> - **16.2.5:** never log sensitive data such as credentials

> [!info] ASVS: which events must be logged (16.3)
> 
> - **16.3.1:** all authentication attempts, **successful and failed** (this lab, Step 5)
> - **16.3.2:** failed **authorization** attempts (homework)
> - **16.3.3:** security events and attempts to bypass input validation (Step 9)
> - **16.3.4:** unexpected errors and security control failures (Step 9)

### Step 5: Log successful and failed logins

- Create a new package called **`listener`** (`ku.restaurant.listener`).
- Make sure `Logger` and `LoggerFactory` come from `org.slf4j`.
- We show a **generic message** to the user (`Bad credentials`), but in the log we record in detail whether the **username** or the **password** was wrong.

`AuthenticationEventListener.java`

```java
package ku.restaurant.listener;

import ku.restaurant.service.UserService;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.event.EventListener;
import org.springframework.security.authentication.event.AuthenticationFailureBadCredentialsEvent;
import org.springframework.security.authentication.event.AuthenticationSuccessEvent;
import org.springframework.security.core.userdetails.User;
import org.springframework.stereotype.Component;

import java.time.Instant;

@Component
public class AuthenticationEventListener {

    Logger logger = LoggerFactory.getLogger(AuthenticationEventListener.class);

    private UserService userService;

    @Autowired
    public AuthenticationEventListener(UserService userService) {
        this.userService = userService;
    }

    @EventListener
    public void onSuccess(AuthenticationSuccessEvent event) {
        User user = (User) event.getAuthentication().getPrincipal();
        logger.info(user.getUsername() + " has successfully logged in at "
                + Instant.now());
    }

    @EventListener
    public void onFailure(AuthenticationFailureBadCredentialsEvent event) {
        String username = (String) event.getAuthentication().getPrincipal();
        if (userService.userExists(username))
            logger.warn("Failed login attempt [incorrect PASSWORD]");
        else
            logger.warn("Failed login attempt [incorrect USERNAME]");
    }
}
```

> [!info] How it works
> 
> - **`@Component`:** Spring creates this class at startup.
> - **`@EventListener`:** Spring Security **publishes an event** every time `authenticationManager.authenticate(...)` succeeds or fails. This method runs when that event happens, so you don't touch the login code.
> - **Success:** the principal is the logged-in user, so we can read the username.
> - **Failure:** the principal is just the **username string** the client typed. If that username exists in the database, the password was wrong. If not, the username was wrong. Spring hides this difference from the client on purpose, and the log keeps it.
> - Only real logins are logged. Requests that carry a token go through `JwtAuthFilter`, which doesn't publish these events.

> [!warning] Use the right `User` Your project also has `ku.restaurant.entity.User`. This class must import **`org.springframework.security.core.userdetails.User`**. With the wrong one you get a `ClassCastException` on every successful login.

> [!warning] Fixed from the lab The PDF breaks the long import lines in half (`...AuthenticationFailureBadC` / `redentialsEvent`). Each import is one line.

> [!tip] Optional: log which account was attacked (not in the lab) The failure message has no "who". When the username **exists**, it is safe to log, and it shows which account is being targeted. When it doesn't exist, don't log what was typed: it might be a password typed in the wrong box, and attacker-controlled text (with line breaks) can forge fake log lines.
> 
> ```diff
>          if (userService.userExists(username))
> -            logger.warn("Failed login attempt [incorrect PASSWORD]");
> +            logger.warn("Failed login attempt for user '{}' [incorrect PASSWORD]", username);
>          else
>              logger.warn("Failed login attempt [incorrect USERNAME]");
> ```

### Step 6: Configure logging in `application.properties`

Change the package name to yours if it differs.

```properties
# Logging
logging.level.root=info
logging.level.org.springframework.web=info
logging.level.org.hibernate=warn
logging.level.ku.restaurant.listener.AuthenticationEventListener=debug
logging.file.name=log/restaurant-api.log
```

> [!info] What each line does
> 
> - **`root`:** the default level for everything
> - **`org.springframework.web`:** Spring's web layer
> - **`org.hibernate=warn`:** hide Hibernate's chatty info messages, show only warnings and errors
> - **`...AuthenticationEventListener=debug`:** a more detailed level for just our class. It has no `debug` lines yet, so you won't see a difference until you add a `logger.debug(...)`.
> - **`logging.file.name`:** also save to `log/restaurant-api.log`

> [!tip] Play with levels (the lab suggests this) Set `logging.level.root=warn` and log in successfully: the `info` line **disappears**, because `info` is below `warn`. Set `root=debug` and the console becomes very noisy. Change it back to `info`.
> 
> For different environments, put different levels in `application-dev.properties` and `application-test.properties` (Lab 3 profiles). They override `application.properties` for that profile.

> [!tip] `spring.jpa.show-sql=true` is not a logger It prints SQL with `System.out`, so these lines ignore the levels and never reach the log file. Turn it off outside development.

### Step 7: Try logging in with a wrong username, then a wrong password

**POST** `http://localhost:8090/api/auth/login`

Wrong username:

```json
{ "username": "nobody", "password": "whatever123" }
```

![[Lab5/login_wrong_username.png]]

![[Lab5/login_wrong_password.png]]

username, wrong password:

```json
{ "username": "jenny", "password": "wrongpass" }
```

![[Lab5/login_fail_client_response.png]]

Check the **console** and **`log/restaurant-api.log`**. You will see something like this:

```
2025-10-30T22:28:51.425+07:00  WARN 5192 --- [restaurant] [http-nio-8090-exec-5] k.r.l.AuthenticationEventListener : Failed login attempt [incorrect PASSWORD]
```

`log/restaurant-api.log`:

![[Lab5/login_fail_server_log.png]]

> [!info] Anatomy of a log line (ASVS 16.2.1)
> 
> - `2025-10-30T22:28:51.425+07:00`: **when** (with a time zone offset, so 16.2.2 is met)
> - `WARN`: the **level**
> - `5192`: the process id
> - `[restaurant]`: the application name
> - `[http-nio-8090-exec-5]`: the **thread** that handled the request
> - `k.r.l.AuthenticationEventListener`: **where** (the class, abbreviated from `ku.restaurant.listener...`)
> - `Failed login attempt [incorrect PASSWORD]`: **what**
> 
> In Postman both requests give the **same** generic `401 Bad credentials`. Only the log shows the difference.

### Step 8: Log in correctly

```json
{ "username": "jenny", "password": "pr3ttypr3tty" }
```

Use the password you signed Jenny up with. You will see:

![[Lab5/login_success.png]]

Notice the two times: the line's timestamp has `+07:00`, while `Instant.now()` prints UTC (`Z`). Both are valid ways to meet ASVS 16.2.2.

---

## Log errors

We show **generic** error messages to users, but we want the **details** in the log. The lab calls this class `ErrorController`, but in your project it is `GlobalExceptionHandler`.

```diff
+import org.slf4j.Logger;
+import org.slf4j.LoggerFactory;

 @ControllerAdvice
 public class GlobalExceptionHandler {

+    Logger logger = LoggerFactory.getLogger(GlobalExceptionHandler.class);

     @ExceptionHandler(MethodArgumentNotValidException.class)
     public ResponseEntity<Map<String, String>> handleValidationExceptions(
             MethodArgumentNotValidException ex) {

         Map<String, String> errors = new HashMap<>();
         ex.getBindingResult().getFieldErrors().forEach(error ->
                 errors.put(error.getField(), error.getDefaultMessage()));

+        logger.error("JSON Input Error: {}", errors);
         return new ResponseEntity<>(errors, HttpStatus.BAD_REQUEST);
     }
```

> [!info] `{}` placeholder `logger.error("... {}", errors)` fills `{}` with the value. It is cleaner than `+` concatenation and skips building the string when the level is off.

> [!tip] Log unexpected errors with the stack trace (ASVS 16.3.4) If you added the catch-all handler from Lab 4, replace `printStackTrace()` with the logger. Passing the exception as the **last** argument prints the full stack trace into the log, while the client still gets only `Something went wrong`:
> 
> ```java
> logger.error("Unhandled exception", ex);
> ```

The lab's Thymeleaf link isn't needed for this REST API, so skip it.

### Step 9: Run the app and post with a wrong rating

Use **Boss's token** (admin) so you get past authorization. **POST** `http://localhost:8090/api/restaurants`:

```json
{ "name": "Hotto Bun", "rating": 8.5, "location": "Bangkhen" }
```

Client gets `400` with `{"rating":"Rating cannot exceed 5"}`. The log gets:

![[Lab5/post_invalid_rating_request.png]]

![[Lab5/post_invalid_rating_log.png]]

This also covers ASVS 16.3.3: attempts that fail input validation are recorded.

### Step 10: Do not commit the `log/` folder

Add `log/` to `.gitignore`:

```
HELP.md
target/
!.mvn/wrapper/maven-wrapper.jar
!**/src/main/**/target/
!**/src/test/**/target/
*.env*
log/
```

> [!info] Why Log files grow without limit and can contain usernames and other details. They belong on the server, not in the repository (same reason `.env` is ignored).

---

## II. Homework

Add logs to appropriate classes.

### 1. Log access control: the roles of the person who signs in

Show the roles in the success message, so you can tell later whether a user logged in as `ROLE_USER` or `ROLE_ADMIN`.

```diff
     @EventListener
     public void onSuccess(AuthenticationSuccessEvent event) {
         User user = (User) event.getAuthentication().getPrincipal();
-        logger.info(user.getUsername() + " has successfully logged in at "
-                + Instant.now());
+        logger.info("{} has successfully logged in with roles {} at {}",
+                user.getUsername(), user.getAuthorities(), Instant.now());
     }
```

Expected:

```
... jenny has successfully logged in with roles [ROLE_USER] at 2026-...Z
... boss has successfully logged in with roles [ROLE_ADMIN] at 2026-...Z
```

### Optional extra: log denied access (ASVS 16.3.2, not in the lab)

When Jenny tries something only admins can do, log it. Create a handler for `AccessDeniedException`:

```java
package ku.restaurant.security;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.web.access.AccessDeniedHandler;
import org.springframework.stereotype.Component;

import java.io.IOException;

@Component
public class LoggingAccessDeniedHandler implements AccessDeniedHandler {

    Logger logger = LoggerFactory.getLogger(LoggingAccessDeniedHandler.class);

    @Override
    public void handle(HttpServletRequest request, HttpServletResponse response,
                       AccessDeniedException ex) throws IOException {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        logger.warn("Access denied: user={} roles={} request={} {}",
                auth != null ? auth.getName() : "anonymous",
                auth != null ? auth.getAuthorities() : "[]",
                request.getMethod(), request.getRequestURI());

        response.setStatus(HttpServletResponse.SC_FORBIDDEN);
        response.getWriter().write("Forbidden");
    }
}
```

Plug it into `SecurityConfig`, next to `unauthorizedHandler` (inject it the same way):

```diff
+    @Autowired
+    private LoggingAccessDeniedHandler accessDeniedHandler;

     .exceptionHandling(exceptionHandling -> exceptionHandling
-        .authenticationEntryPoint(unauthorizedHandler)
+        .authenticationEntryPoint(unauthorizedHandler)
+        .accessDeniedHandler(accessDeniedHandler)
     )
```

Now Jenny's POST to `/api/restaurants` logs `Access denied: user=jenny roles=[ROLE_USER] request=POST /api/restaurants`, and she gets a real **403** instead of the 401 from Lab 3, because the handler writes the response itself.

---

## Common problems

- **Nothing is logged on login:** `AuthenticationEventListener` is missing `@Component`, or it is outside the `ku.restaurant` package so Spring doesn't find it.
- **`ClassCastException` on a successful login:** wrong `User` import. Use `org.springframework.security.core.userdetails.User`.
- **No `log/` file:** check the folder you run the app from. The path is relative to it. The folder is created on the first log line.
- **`debug` lines don't show:** the class has no `logger.debug(...)` yet, or the level for it is `info` or higher.
- **Both failures say `incorrect USERNAME`:** `userService.userExists(...)` returns false, so check the username you type exists.
- **The `info` line is missing:** `logging.level.root` is set to `warn` or `error`.
- **Log files appear in git:** `log/` isn't in `.gitignore`, or the files were already committed before you added it (run `git rm -r --cached log`).
- **Wrong `Logger` import:** use `org.slf4j.Logger`.