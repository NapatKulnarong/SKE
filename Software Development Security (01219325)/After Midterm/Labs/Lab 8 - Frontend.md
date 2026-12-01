You will connect a **React + Vite** frontend to the Restaurant API, move JWT from a Bearer header into a **secure cookie**, turn on **HTTPS** for both sides, and configure **CORS** so credentialed browser calls work.

Source PDF: `After Midterm/References/Labs/Lab 8 - Frontend.pdf`

Lecture anchors for this lab: [[12.2 - Web Session Security|L12.2 cookies]], [[12.1 - Cross-Origin Resource Sharing (CORS)|L12.1 CORS]], [[12.3 - HTTP Security Headers|L12.3 headers]], [[14.2 - Transport Layer Security & Digital Certificates|L14.2 TLS]], [[9.2 - Spring Security|L9.2 Spring Security]].

---

## Big picture first

| | Before (Lab 2) | After (this lab) |
| --- | --- | --- |
| Login | `POST /login` → JSON `{ token }` | `POST /login` → `Set-Cookie: __Host-token=...` |
| Later calls | `Authorization: Bearer …` | Browser auto-sends the cookie |
| XSS risk | JS can read / steal the token | JS cannot read the cookie (`HttpOnly`) |
| Transport | HTTP `:8090` | HTTPS `:8443` (API) + HTTPS `:3001` (Vite) |

> [!info] Why leave Bearer behind? — _L12.2 ASVS V3.3_
>
> Putting the JWT in `localStorage` / a JS-readable response body means **any XSS** can steal it. OWASP wants session material delivered **only** via `Set-Cookie` with **`HttpOnly`**, plus **`Secure`**, a fitting **`SameSite`**, and preferably the **`__Host-`** prefix.
>
> ![[12.2/cookie_flags_defense_layers.svg|620]]

> [!info] Cross-origin ≠ cross-site (exam trap)
>
> - **Origin** = scheme + host + **port** → `https://localhost:3001` and `https://localhost:8443` are **different origins** → browser needs **CORS**.
> - **Site** (for `SameSite`) cares about the registrable domain / host rules, not the port → on `localhost`, cookie can still be attached while CORS still applies.
>
> CORS answers “may this **browser origin** *read* the response?”  
> AuthZ answers “may this **user** do the action?”  
> You need **both**. CORS never replaces AuthZ. — _L12.1_

> [!warning] CSRF is back when the token lives in a cookie
>
> Lab 2 disabled CSRF because the client had to **manually** attach `Authorization: Bearer …`. Evil sites cannot forge that header.
>
> Cookie auth **auto-attaches** the token, so CSRF matters again. This lab keeps `.csrf(csrf -> csrf.disable())` for simplicity and leans on **`SameSite=Strict`** (+ same-site localhost). In real apps you either keep strong `SameSite` **or** re-enable CSRF tokens for cookie sessions. — _L9.2 / L12.2_

**Prep:** seed a couple restaurants with Postman (or temporarily allow `ROLE_USER` on `POST /api/restaurants`) so the list page is not empty.

---

## I. Cookie-based authentication (backend)

### Step 1 — Cookie name constant (`SecurityConfig`)

Put the name in one place (DRY) so login, logout, filter, and `/me` stay in sync:

```java
public static final String AUTH_COOKIE_NAME = "__Host-token";
```

> [!tip] Recall `__Host-` rules — _L12.2 §5_
>
> Browser **rejects** the cookie unless **all** are true:
>
> 1. name starts with `__Host-`
> 2. `Secure` is set
> 3. `Path=/`
> 4. **no** `Domain=` attribute
>
> That locks the cookie to this exact host. ASVS **3.3.1 / 3.3.3**.

### Step 2 — Login sets `Set-Cookie` (not a token body)

In `AuthenticationController`, after `jwtUtils.generateToken(...)`:

```java
ResponseCookie cookie =
    ResponseCookie.from(SecurityConfig.AUTH_COOKIE_NAME, token)
        .httpOnly(true)          // JS cannot read → XSS cannot steal JWT
        .secure(true)            // HTTPS only
        .path("/")               // required for __Host-
        .maxAge(60 * 60)         // 1 hour
        .sameSite("Strict")      // CSRF resistance
        .build();

return ResponseEntity.ok()
        .header(HttpHeaders.SET_COOKIE, cookie.toString())
        .body(Map.of("message", "Successfully logged in"));
```

| Flag / name | Threat it blocks | Lecture |
| --- | --- | --- |
| `HttpOnly` | XSS reading `document.cookie` | L12.2 |
| `Secure` | Cookie on plain HTTP / sniffing | L12.2 / L14.2 |
| `SameSite=Strict` | Cross-site auto-send (CSRF) | L12.2 |
| `__Host-` | Host/path tricks, subdomain overwrite | L12.2 ASVS 3.3 |

Remove any old response that returned the raw JWT string to the client.

### Step 3 — `JwtCookieAuthFilter` (read cookie, not Bearer)

Create `ku.restaurant.security.JwtCookieAuthFilter` — same idea as Lab 2’s `JwtAuthFilter`, but the token comes from the cookie named `AUTH_COOKIE_NAME`.

```java
package ku.restaurant.security;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.Cookie;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;

@Component
public class JwtCookieAuthFilter extends OncePerRequestFilter {

    @Autowired
    private JwtUtil jwtUtil;

    @Autowired
    private UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {

        try {
            Cookie[] cookies = request.getCookies();
            String token = null;

            if (cookies != null) {
                for (Cookie cookie : cookies) {
                    if (SecurityConfig.AUTH_COOKIE_NAME.equals(cookie.getName())) {
                        token = cookie.getValue();
                        break;
                    }
                }
            }

            if (token != null && jwtUtil.validateJwtToken(token)) {
                String username = jwtUtil.getUsernameFromToken(token);
                UserDetails userDetails =
                        userDetailsService.loadUserByUsername(username);

                UsernamePasswordAuthenticationToken auth =
                        new UsernamePasswordAuthenticationToken(
                                userDetails, null, userDetails.getAuthorities());

                auth.setDetails(new WebAuthenticationDetailsSource()
                        .buildDetails(request));
                SecurityContextHolder.getContext().setAuthentication(auth);
            }
        } catch (Exception e) {
            System.out.println("Cannot set user authentication: " + e);
        }

        // Always continue the chain (fixed from Lab 2 pitfall)
        filterChain.doFilter(request, response);
    }
}
```

> [!warning] Do not swallow the chain inside `catch`
>
> If `filterChain.doFilter` is only inside `try`, a failure returns an **empty 200** and the request never reaches the controller. Keep `doFilter` **outside** the catch (same fix as Lab 2).

### Step 4 — Wire the cookie filter in `SecurityConfig`

Replace the Bearer filter with the cookie filter and enable CORS:

```java
@Bean
public JwtCookieAuthFilter authenticationJwtCookieFilter() {
    return new JwtCookieAuthFilter();
}

@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
            .cors(Customizer.withDefaults())
            .csrf(csrf -> csrf.disable())
            // ... existing authorizeHttpRequests, sessionCreationPolicy(STATELESS), etc.

    http.addFilterBefore(
            authenticationJwtCookieFilter(),
            UsernamePasswordAuthenticationFilter.class);

    return http.build();
}
```

Delete / stop registering `authenticationJwtTokenFilter()` (Bearer) so you do not run two conflicting JWT filters.

### Step 5 — `CorsConfig` (exact origin + credentials)

```java
package ku.restaurant.security;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;
import org.springframework.web.filter.CorsFilter;

import java.util.List;

@Configuration
public class CorsConfig {

    @Bean
    public CorsFilter corsFilter() {
        UrlBasedCorsConfigurationSource source =
                new UrlBasedCorsConfigurationSource();
        CorsConfiguration config = new CorsConfiguration();

        config.setAllowCredentials(true);                  // cookies allowed
        config.addAllowedOrigin("https://localhost:3001"); // EXACT origin
        config.addAllowedHeader("*");
        config.addAllowedMethod("GET");
        config.addAllowedMethod("POST");
        config.setExposedHeaders(List.of("Set-Cookie"));
        source.registerCorsConfiguration("/**", config);
        return new CorsFilter(source);
    }
}
```

> [!danger] CORS anti-patterns — _L12.1_
>
> ![[12.1/cors_dangerous_anti_patterns.svg|620]]
>
> - **Never** combine `Allow-Credentials: true` with `Allowed-Origin: *`
> - Prefer an **exact** origin list (`https://localhost:3001`), not reflecting whatever `Origin` the client sends
> - JSON + custom headers trigger a **preflight** `OPTIONS` — if methods/headers are too tight, the real call never runs
>
> ![[12.1/cors_request_response_sequence.svg|620]]

---

## I-b. HTTPS for the API (`mkcert`)

Cookie `Secure` + `__Host-` require HTTPS. Dev uses a **local CA** via `mkcert` (not a public CA). — _L14.2: certs bind a public key to a name; here the name is `localhost`._

### Step 6–8 — Install once

```bash
# macOS
brew install mkcert nss
mkcert -install          # local CA — once per machine
```

Windows: follow https://github.com/FiloSottile/mkcert

### Step 9–12 — Keystore for Spring Boot

```bash
mkcert -pkcs12 localhost
mv localhost.p12 keystore.p12
# move into: src/main/resources/keystore.p12
```

Add `keystore.p12` to `.gitignore` (binary secret material for this machine).

### Step 13 — SSL properties

```properties
server.port=8443
server.ssl.enabled=true
server.ssl.key-store=classpath:keystore.p12
server.ssl.key-store-password=changeit
server.ssl.key-store-type=PKCS12
```

> [!warning] Wrong keystore password looks like a CORS bug
>
> `mkcert`’s default PKCS12 password is **`changeit`**. If it is wrong, TLS can appear “up” but be **invalid**. Browsers then **drop `Origin`**, and Spring CORS fails in confusing ways. Fix the password / trust first, not the CORS list.
>
> Use **port `8443`** as in the lab (common HTTPS-dev convention for Spring).

### Step 14 — Run the API

Confirm `https://localhost:8443` loads (accept / trust the mkcert CA). Old `http://localhost:8090` Postman calls need the new base URL and will receive cookies instead of Bearer tokens.

---

## II. Frontend (React + Vite)

### Step 1–2 — Scaffold and deps

```bash
npm create vite@latest restaurant-frontend -- --template react
# Framework: React · Variant: JavaScript · Linter: ESLint · Install/start now?: No

cd restaurant-frontend
npm install
npm install axios react-router-dom
npm install vite-plugin-mkcert -D
```

### Step 3 — Target layout

```
restaurant-frontend/
  src/
    api/axios.js
    pages/Login.jsx
    pages/Register.jsx
    pages/Restaurant.jsx
    pages/RestaurantAdd.jsx
    App.jsx
    main.jsx
  vite.config.js
```

### Step 4 — Routes (`src/App.jsx`)

```jsx
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Login from "./pages/Login";
import Register from "./pages/Register";
import Restaurant from "./pages/Restaurant";
import RestaurantAdd from "./pages/RestaurantAdd";

export default function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/login" element={<Login />} />
        <Route path="/register" element={<Register />} />
        <Route path="/restaurant" element={<Restaurant />} />
        <Route path="/restaurant/add" element={<RestaurantAdd />} />
      </Routes>
    </BrowserRouter>
  );
}
```

### Step 5 — Axios with credentials (`src/api/axios.js`)

```js
import axios from "axios";

const api = axios.create({
  baseURL: "https://localhost:8443",
  withCredentials: true, // CRITICAL: send / store cookies cross-origin
});

export default api;
```

> [!tip] `withCredentials: true` ↔ `Allow-Credentials: true`
>
> Frontend must opt in to cookies; backend must allow credentials for that **exact** origin. Miss either side → login “works” but later calls arrive **without** the cookie → 401 and redirect to `/login`.

### Step 6 — `Login.jsx`

```jsx
import { useState } from "react";
import api from "../api/axios";
import { useNavigate } from "react-router-dom";

export default function Login() {
  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");
  const navigate = useNavigate();

  async function handleLogin(e) {
    e.preventDefault();
    try {
      const res = await api.post("/api/auth/login", { username, password });
      console.log("Login OK", res.data);
      navigate("/restaurant");
    } catch (err) {
      console.error("Login error:", err);
      alert("Invalid login");
    }
  }

  return (
    <div style={{ padding: 20 }}>
      <h2>Login</h2>
      <form onSubmit={handleLogin}>
        <input
          type="text"
          placeholder="username"
          value={username}
          onChange={(e) => setUsername(e.target.value)}
          required
        /><br />
        <input
          type="password"
          placeholder="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          required
        /><br />
        <button type="submit">Login</button>
      </form>
    </div>
  );
}
```

### Step 7 — `Register.jsx`

```jsx
import { useState } from "react";
import { useNavigate } from "react-router-dom";
import api from "../api/axios";

export default function Register() {
  const [username, setUsername] = useState("");
  const [password, setPassword] = useState("");
  const [name, setName] = useState("");
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);
  const navigate = useNavigate();

  async function handleSignup(e) {
    e.preventDefault();
    setError("");
    setLoading(true);
    try {
      await api.post("/api/auth/signup", { username, password, name });
      navigate("/login");
    } catch (err) {
      console.error(err);
      setError("Signup failed. Try a different username.");
    } finally {
      setLoading(false);
    }
  }

  return (
    <div style={{ padding: "2rem", maxWidth: 400, margin: "0 auto" }}>
      <h1>Create Account</h1>
      <form
        onSubmit={handleSignup}
        style={{ display: "flex", flexDirection: "column", gap: "0.75rem" }}
      >
        <input type="text" placeholder="Full Name" value={name}
               onChange={(e) => setName(e.target.value)} required />
        <input type="text" placeholder="Username" value={username}
               onChange={(e) => setUsername(e.target.value)} required />
        <input type="password" placeholder="Password" value={password}
               onChange={(e) => setPassword(e.target.value)} required />
        <button type="submit" disabled={loading}>
          {loading ? "Signing up…" : "Register"}
        </button>
        {error && <div style={{ color: "red" }}>{error}</div>}
      </form>
      <p style={{ marginTop: "1rem" }}>
        Already have an account?{" "}
        <a href="/login" style={{ textDecoration: "underline" }}>Login here</a>
      </p>
    </div>
  );
}
```

### Step 8 — `Restaurant.jsx` (list; pagination-aware)

If you completed Lab 6, use `res.data.content`. Otherwise use `res.data`.

```jsx
import { useEffect, useState } from "react";
import { useNavigate } from "react-router-dom";
import api from "../api/axios";

export default function Restaurant() {
  const [restaurants, setRestaurants] = useState([]);
  const [loading, setLoading] = useState(true);
  const navigate = useNavigate();

  useEffect(() => {
    async function init() {
      try {
        const res = await api.get("/api/restaurants");
        setRestaurants(res.data.content ?? res.data);
      } catch (error) {
        console.error(error);
        navigate("/login");
      } finally {
        setLoading(false);
      }
    }
    init();
  }, [navigate]);

  if (loading) {
    return <div style={{ padding: "2rem" }}>Loading...</div>;
  }

  return (
    <div style={{ padding: "2rem" }}>
      <h1>Restaurant List</h1>
      <table border="1" cellPadding="8"
             style={{ marginTop: "1rem", borderCollapse: "collapse" }}>
        <thead>
          <tr style={{ background: "#eee" }}>
            <th>Name</th><th>Rating</th><th>Location</th>
          </tr>
        </thead>
        <tbody>
          {restaurants.map((r, idx) => (
            <tr key={idx}>
              <td>{r.name}</td><td>{r.rating}</td><td>{r.location}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}
```

### Step 9 — `RestaurantAdd.jsx`

```jsx
import { useState } from "react";
import { useNavigate } from "react-router-dom";
import api from "../api/axios";

export default function RestaurantAdd() {
  const [name, setName] = useState("");
  const [rating, setRating] = useState("");
  const [location, setLocation] = useState("");
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);
  const navigate = useNavigate();

  async function handleRestaurantAdd(e) {
    e.preventDefault();
    setError("");
    setLoading(true);
    try {
      await api.post("/api/restaurants", { name, rating, location });
      navigate("/restaurant");
    } catch (err) {
      console.error(err);
      setError("Adding a restaurant failed. Please try again.");
    } finally {
      setLoading(false);
    }
  }

  return (
    <div style={{ padding: "2rem", maxWidth: 400, margin: "0 auto" }}>
      <h1>Add Restaurant</h1>
      <form onSubmit={handleRestaurantAdd}
            style={{ display: "flex", flexDirection: "column", gap: "0.75rem" }}>
        <input type="text" placeholder="Name" value={name}
               onChange={(e) => setName(e.target.value)} required />
        <input type="text" placeholder="Rating" value={rating}
               onChange={(e) => setRating(e.target.value)} required />
        <input type="text" placeholder="Location" value={location}
               onChange={(e) => setLocation(e.target.value)} required />
        <button type="submit" disabled={loading}>
          {loading ? "Adding Restaurant…" : "Add Restaurant"}
        </button>
        {error && <div style={{ color: "red" }}>{error}</div>}
      </form>
    </div>
  );
}
```

### Step 10 — `vite.config.js` (HTTPS :3001)

```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import mkcert from "vite-plugin-mkcert";

export default defineConfig({
  plugins: [react(), mkcert()],
  server: {
    https: {},
    port: 3001,
  },
});
```

### Step 11–12 — Run and verify

```bash
npm run dev
```

Open:

- `https://localhost:3001/register`
- `https://localhost:3001/login`

Use DevTools → **Application → Cookies** and **Network** to confirm:

1. Login response has `Set-Cookie: __Host-token=...; Secure; HttpOnly; SameSite=Strict; Path=/`
2. Later API calls include that cookie
3. Cookie is **not** visible to `document.cookie` (HttpOnly)

> [!tip] Chrome vs Firefox with self-signed / local CA
>
> If Chrome fights the cert, try **Firefox** (lab note). Prefer fixing trust with `mkcert -install` so both browsers accept `localhost`.

![[Screenshot 2026-11-30 at 00.22.54.png|347]]

---

## III. `/me` — profile when JS cannot read the JWT

HttpOnly means the SPA **cannot** decode the JWT in the browser. Ask the API to read the cookie and return safe profile fields.

### Step 13 — `GET /api/auth/me`

```java
@GetMapping("/me")
public ResponseEntity<?> me(HttpServletRequest request) {
    String token = extractTokenFromCookie(request);
    if (token == null) {
        return ResponseEntity.status(401).body("No auth token");
    }

    String username = jwtUtils.getUsernameFromToken(token);
    if (username == null) {
        return ResponseEntity.status(401).body("Invalid token");
    }

    return ResponseEntity.ok(new UserInfoResponse(username));
}

private String extractTokenFromCookie(HttpServletRequest request) {
    if (request.getCookies() == null) return null;
    for (Cookie cookie : request.getCookies()) {
        if (SecurityConfig.AUTH_COOKIE_NAME.equals(cookie.getName())) {
            return cookie.getValue();
        }
    }
    return null;
}
```

### Step 14 — DTO

```java
package ku.restaurant.dto;

public class UserInfoResponse {
    private String username;

    public UserInfoResponse(String username) {
        this.username = username;
    }

    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }
}
```

> [!info] DTO recall — _L9.1_
>
> Do not return the `User` entity (password hash, internal fields). `/me` returns only what the UI needs. Homework extends this with **role** for menus.

### Step 15–16 — Call `/me` before listing restaurants

Update `Restaurant.jsx` so init becomes:

```jsx
const me = await api.get("/api/auth/me");
setUser(me.data);

const res = await api.get("/api/restaurants");
setRestaurants(res.data.content ?? res.data);
```

Render: `Welcome, <strong>{user.username}</strong>`.

---

## IV. Logout (invalidate + clear cookie)

Logout needs **two** actions: stop accepting the JWT server-side, and tell the browser to drop the cookie (`Max-Age=0`).

### Step 17 — `POST /api/auth/logout`

```java
@PostMapping("/logout")
public ResponseEntity<?> logout(HttpServletRequest request,
                                HttpServletResponse response) {
    String token = extractTokenFromCookie(request);
    if (token != null) {
        jwtUtils.invalidateToken(token);
    }

    ResponseCookie cleared =
            ResponseCookie.from(SecurityConfig.AUTH_COOKIE_NAME, "")
                    .httpOnly(true)
                    .secure(true)
                    .path("/")
                    .maxAge(0)
                    .sameSite("Strict")   // match login attributes
                    .build();

    response.addHeader(HttpHeaders.SET_COOKIE, cleared.toString());
    return ResponseEntity.ok("Logged out");
}
```

> [!warning] PDF uses `sameSite("None")` when clearing
>
> Browsers match cookies by name **and** attribute set. Clearing with different `SameSite` than login can leave the old cookie. Prefer **the same** flags as Step 2 (`Strict` + `Secure` + `HttpOnly` + `Path=/`).

### Step 18 — Server-side denylist in `JwtUtil`

JWTs are otherwise valid until `exp`. Track issued tokens and remove on logout:

```java
private final Map<String, String> tokenStore = new ConcurrentHashMap<>();

public String generateToken(String username) {
    String token = Jwts.builder()
            .subject(username)
            .issuedAt(new Date())
            .expiration(new Date(System.currentTimeMillis() + jwtExpirationMs))
            .signWith(key, Jwts.SIG.HS256)
            .compact();
    tokenStore.put(token, username);
    return token;
}

public void invalidateToken(String token) {
    tokenStore.remove(token);
}

public boolean validateJwtToken(String token) {
    if (!tokenStore.containsKey(token)) {
        return false; // logged out or never issued by this node
    }
    // ... existing signature / expiry parse ...
}
```

> [!info] Why a store?
>
> Stateless JWT **cannot** be revoked by signature alone. Production usually uses **Redis** (or short-lived access + refresh rotation). `ConcurrentHashMap` is a lab stand-in and is lost on restart / multi-instance.

### Step 19 — Logout button in `Restaurant.jsx`

```jsx
async function handleLogout() {
  try {
    await api.post("/api/auth/logout");
  } catch (_) {}
  navigate("/login");
}
```

```jsx
<button onClick={handleLogout} style={{ marginBottom: "1rem" }}>
  Logout
</button>
```

---

## Experiments (learn by breaking it)

### Step 20 — Break CORS on purpose

Change backend allow-list to `https://localhost:3002` while Vite still runs on `3001`. Expect a browser CORS error. **Logout / clear cookies** first or stale state can hide the failure.

### Step 21 — Clear cookies often while debugging

DevTools → Application → Cookies → delete `__Host-token` for `https://localhost:8443`.

### Step 22 — Shorten `maxAge`

Set login cookie `maxAge(60)` (1 minute), wait, reload `/restaurant` → should bounce to `/login`.

---

## V. Secure HTTP headers — _L12.3_ (PDF section empty)

The PDF titles this section but leaves it blank. What you should **recall and verify** in DevTools → Network → a response from the API:

![[12.3/security_headers_example_response.svg|600]]

| Header | Job | Example |
| --- | --- | --- |
| **HSTS** | Force HTTPS after first visit | `Strict-Transport-Security: max-age=31536000; includeSubDomains` |
| **Cache-Control** | Don’t cache private API responses | `no-store, max-age=0` |
| **X-Content-Type-Options** | No MIME sniffing | `nosniff` |
| **CSP** | Restrict script/resource origins (XSS backstop) | `default-src 'self'; …` |
| **frame-ancestors** / XFO | Clickjacking | CSP `frame-ancestors 'none'` |

Spring Security already adds a useful default header set (e.g. `X-Content-Type-Options`, frame options). Headers are **browser-enforced**; `curl` ignores them — same rule as CORS/cookies: **server AuthN/AuthZ still required**.

For this API lab, at minimum confirm HTTPS + cookie flags; treat full CSP as more critical on the **HTML** origin (`:3001`) than on pure JSON responses.

---

## VI. Homework

1. Add **`role`** to `UserInfoResponse` (load from DB / `UserDetails` authorities).
2. In the frontend, branch menus (e.g. show **Add Restaurant** only for `ROLE_ADMIN`).

---

## End-to-end checklist

| # | Check |
| --- | --- |
| 1 | Login returns `Set-Cookie: __Host-token=…` with `HttpOnly; Secure; Path=/; SameSite=Strict` |
| 2 | No JWT in JSON body / `localStorage` |
| 3 | `document.cookie` does **not** show the token |
| 4 | API on `https://localhost:8443`, Vite on `https://localhost:3001` |
| 5 | CORS allow-list is the **exact** frontend origin + `allowCredentials` |
| 6 | Axios `withCredentials: true` |
| 7 | `/api/auth/me` returns username; list page greets the user |
| 8 | Logout clears cookie **and** rejects the old JWT |
| 9 | Wrong CORS origin fails in the browser (not a silent 200) |

---

## Exam flash cards from this lab

1. **`__Host-` vs `__Secure-`** — Host forbids `Domain=` and requires `Path=/`; Secure only forces HTTPS + `Secure` flag.
2. **HttpOnly** blocks XSS *theft of the cookie value*; it does **not** stop the browser from *sending* the cookie (that’s SameSite / CSRF tokens).
3. **CORS ≠ AuthZ**; credentialed CORS needs an exact origin, never `*`.
4. Moving JWT into a cookie re-opens **CSRF** unless `SameSite` / CSRF tokens compensate.
5. **`/me`** exists because the SPA cannot read an HttpOnly JWT.
6. Logout = **clear cookie** + **server revoke** (denylist / short TTL).
7. Bad TLS trust / wrong keystore password can **look like CORS**.
