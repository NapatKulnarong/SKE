You will add **Sign in with Google** (OIDC identity) on top of Lab 8’s cookie session: Google proves **who** the user is; your API verifies the **ID token**, creates/finds a local user, then issues the same `__Host-token` JWT cookie as password login.

Source PDF: `After Midterm/References/Labs/Lab 9 - Google OAuth Login.pdf`

Depends on: [[Lab 8 - Frontend|Lab 8]] (HTTPS, CORS, HttpOnly cookie JWT).

Lecture anchors: [[14.1 - OAuth and OpenID Connect|L14.1 OAuth/OIDC]], [[12.2 - Web Session Security|L12.2 cookies]], [[9.1 -  Authentication, Env Variables, UUID, DTO|L9.1 env / DTO]].

---

## Big picture first

![[14.1/oauth_vs_oidc_questions.png|700]]

| | OAuth 2.0 | OIDC (this lab’s Google login) |
| --- | --- | --- |
| Question | What may an app **access**? | Who **authenticated**? |
| Artifact | Access token + scopes | **ID token** (JWT) + claims |
| Google’s role here | Would be for calling Google APIs | **IdP / OP** — proves identity |
| Your app | Would be a client of Google APIs | **RP** (Relying Party) — trusts Google’s login |

> [!info] SSO wording in the PDF title
>
> **SSO** = Single Sign-On — log in once at the IdP (Google), use that identity in your app without storing the user’s Google password. OIDC is the modern standard for that identity layer on top of OAuth 2.0. — _L14.1_

### Actors in this lab

![[14.1/oauth_roles_resource_owner_client_servers.png|650]]

| Actor                          | Here                                                                                            |
| ------------------------------ | ----------------------------------------------------------------------------------------------- |
| **End-user / resource owner**  | You (KU Google account)                                                                         |
| **IdP / authorization server** | Google Identity                                                                                 |
| **RP / client**                | Restaurant frontend + backend (together trust Google)                                           |
| **Resource server**            | Your Restaurant API (`/api/restaurants`) — protected by **your** cookie JWT, not Google’s token |

### What actually happens (GIS button → your cookie)

This lab uses **Google Identity Services** (the “Continue with Google” button / GIS). The browser gets an **ID token** and posts it to your API. That is **not** the full Authorization Code + PKCE redirect dance from the lecture slides — same OIDC *idea* (ID token = who), different *delivery*.

| Step | Who      | What                                                                                 |
| ---- | -------- | ------------------------------------------------------------------------------------ |
| 1    | User     | Clicks **Continue with Google** on `https://localhost:3001/login`                    |
| 2    | Google   | Authenticates + returns **`credential`** = Google **ID token** (JWT) to the frontend |
| 3    | Frontend | `POST /api/auth/google` with `{ credential }` (axios + cookies)                      |
| 4    | Backend  | **Verifies** ID token (signature, audience = your Client ID), reads `email` / `name` |
| 5    | Backend  | `findOrCreateGoogleUser` → issue **your** JWT → `Set-Cookie: __Host-token=…`         |
| 6    | Later    | Same as Lab 8: browser sends HttpOnly cookie to `/api/restaurants`                   |

> [!tip] Why mint your own JWT instead of storing Google’s credential?
>
> PDF best practice: verify Google once, then use **your** session cookie.
>
> - One cookie path for **password login** and **Google login**
> - You control expiry / logout denylist (Lab 8 `tokenStore`)
> - You never treat Google’s ID token as a long-lived API Bearer for your restaurants
>
> Lecture reminder (_L14.1 §8_): **ID token** proves login to the RP; **access token** calls APIs. Do not swap jobs. Sending the ID token to *your* `/api/auth/google` for **one-time verification** is fine; using it as the session for every `/api/restaurants` call is not what this lab does.

> [!warning] Exam trap — this lab vs “recommended SPA grant”
>
> Lecture **recommended** grant for SPAs: **Authorization Code + PKCE** (code stays out of the front channel as much as possible; verifier binds the client).
>
> This lab’s GIS button returns the ID token **to JavaScript**, then your backend verifies it. Still must: HTTPS, exact Client ID / audience check, HttpOnly cookie afterward. Know both patterns for the exam.

---

## I. Create OAuth 2.0 Client ID (Google Cloud)

Use your **`@ku.th`** account.

### Step 1 — Open Console

1. Log in with `@ku.th`
2. Open https://console.cloud.google.com

### Step 2 — New project

3. Click the project picker (shows `ku.th` / current project) at the top
4. **New Project**
5. Name it; **Location** = `ku.th`
6. When creation finishes, notification → **Select Project**

### Step 3 — Consent screen (required before Client ID)

7. Dashboard → **Go to APIs overview** (or menu **APIs and Services**)
8. Left: **Credentials** (you may need **OAuth consent screen** first — Google will prompt)
9. **Create credentials** → **OAuth client ID**
10–12. If asked to configure consent: **Get started**
13. App name + your email as support email
14. Audience: **Internal** (KU-only; external would need verification for public users)
15. Contact email → Next → Create

> [!info] Internal vs External
>
> **Internal** = only users in your Google Workspace org (`ku.th`). Fine for class. Production consumer apps need **External** + verification.

### Step 4–5 — Web client + JS origins

16. Create **OAuth client**
17. Application type: **Web application** (any name)
18. **Authorized JavaScript origins** → add:

```text
https://localhost:3001
```

- Lab: **no** Authorized redirect URIs needed for this GIS button flow (token returns to JS, not a redirect_uri)
- Create

> [!tip] Redirect URI attacks — _L14.1 §9_
>
> When you *do* use redirect-based code flow, register **exact** redirect URIs. Open redirect = authorization code leak. This lab skips redirect URIs because GIS posts the credential to the page callback instead.

### Step 6 — Copy Client ID

19. Popup shows **Client ID** (`….apps.googleusercontent.com`). Save it for frontend + backend `.env`.

The Client ID is **public** (it appears in the browser). Security comes from Google’s signature + your **server-side audience verification**, not from hiding the Client ID.

---

## II. Backend — accept Google ID tokens

### Step 20 — Dependency (`pom.xml`)

```xml
<dependency>
    <groupId>com.google.api-client</groupId>
    <artifactId>google-api-client</artifactId>
    <version>2.9.2</version>
    <scope>compile</scope>
</dependency>
```

Sync Maven after editing.

### Step 21 — DTO

```java
package ku.restaurant.dto;

public class GoogleAuthRequest {
    private String credential;

    public String getCredential() {
        return credential;
    }

    public void setCredential(String credential) {
        this.credential = credential;
    }
}
```

`credential` = the Google **ID token** string from GIS.

### Step 22 — `POST /api/auth/google`

PDF also says: add a **`provider`** field on `User` (e.g. `"google"` vs local). Do that on the entity + set it when creating the Google user.

```java
@Value("${google.clientId}")
private String googleClientId;

@PostMapping("/google")
public ResponseEntity<?> loginWithGoogle(@RequestBody GoogleAuthRequest request)
        throws Exception {

    GoogleIdTokenVerifier verifier = new GoogleIdTokenVerifier.Builder(
            new NetHttpTransport(),
            new GsonFactory()
    ).setAudience(Collections.singletonList(googleClientId))
            .build();

    GoogleIdToken idToken = verifier.verify(request.getCredential());

    if (idToken == null) {
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED).body("Invalid token");
    }

    String email = idToken.getPayload().getEmail();
    String name = (String) idToken.getPayload().get("name");

    User user = userService.findOrCreateGoogleUser(email, name);
    String token = jwtUtils.generateToken(user.getUsername());

    ResponseCookie cookie =
            ResponseCookie.from(SecurityConfig.AUTH_COOKIE_NAME, token)
                    .httpOnly(true)
                    .secure(true)
                    .sameSite("Strict")
                    .path("/")
                    .maxAge(60 * 60)
                    .build();

    return ResponseEntity.ok()
            .header(HttpHeaders.SET_COOKIE, cookie.toString())
            .body(Map.of("message", "Successfully logged in using Google"));
}
```

Imports you’ll need (among existing ones):

```java
import org.springframework.beans.factory.annotation.Value;
import com.google.api.client.googleapis.auth.oauth2.GoogleIdToken;
import com.google.api.client.googleapis.auth.oauth2.GoogleIdTokenVerifier;
import com.google.api.client.http.javanet.NetHttpTransport;
import com.google.api.client.json.gson.GsonFactory;
import ku.restaurant.dto.GoogleAuthRequest;
import ku.restaurant.entity.User;
import java.util.Collections;
```

> [!info] What `verifier.verify` checks
>
> Google’s library validates signature (Google’s keys), expiry, and **audience** = your Client ID. That stops someone pasting an ID token minted for **another** app. — _L14.1: validate issuer, audience, expiry, signature_

> [!tip] Same cookie as Lab 8
>
> `__Host-` + `HttpOnly` + `Secure` + `SameSite=Strict` + `Path=/` — identical session story after Google or password login. — _L12.2 ASVS V3.3_

Ensure `/api/auth/**` stays `permitAll` so `/api/auth/google` is reachable before a cookie exists (same as `/login` / `/signup`).

### Step 23 — `findOrCreateGoogleUser`

```java
public User findOrCreateGoogleUser(String email, String name) {
    User user = userRepository.findByUsername(email);
    if (user == null) {
        User dao = new User();
        dao.setUsername(email);          // email as username
        dao.setName(name);
        dao.setPassword(encoder.encode("NO_PASSWORD")); // required non-empty; unused for Google
        dao.setRole("ROLE_USER");
        dao.setCreatedAt(Instant.now());
        // dao.setProvider("google");    // if you added the field
        user = userRepository.save(dao);
    }
    return user;
}
```

> [!warning] Dummy password is not a login path
>
> Spring’s `User` / DB column still expects a password hash. `"NO_PASSWORD"` is a placeholder so the row is valid — **Google users must not authenticate via `/api/auth/login` with that string** in a real system (disable password auth for `provider=google`, or use a random unguessable hash and only allow the Google endpoint).

If Lab 7 column encryption is on `name`, creating users still goes through the converter — fine. Email-as-username stays searchable (lab left `username` unencrypted for a reason).

### Step 24–25 — Client ID via env

```properties
# application.properties
google.clientId=${GOOGLE_CLIENT_ID}
```

```bash
# .env (git-ignored)
GOOGLE_CLIENT_ID=YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com
```

> [!tip] Secrets stay out of git — _L9.1_
>
> Same pattern as JWT secret / `DB_SECRET`. Frontend will also need the Client ID (public); backend **must** use the same value for audience checks.

### Step 26 — Run the API

`https://localhost:8443` with Lab 8 SSL still active.

---

## III. Frontend — Google button

### Step 27 — Install helper (lab)

```bash
cd restaurant-frontend
npm install google-one-tap
```

> [!info] What the code actually uses
>
> The button code talks to `window.google.accounts.id` from the **GSI script** in `index.html`. The npm package is optional for this snippet; the script tag in Step 31 is what must load.

### Step 28 — Folder

```
restaurant-frontend/src/components/GoogleLoginButton.jsx
```

### Step 29 — `GoogleLoginButton.jsx`

Prefer Vite env over hardcoding:

```bash
# restaurant-frontend/.env
VITE_GOOGLE_CLIENT_ID=YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com
```

```jsx
import { useEffect, useRef } from "react";
import api from "../api/axios";
import { useNavigate } from "react-router-dom";

const GOOGLE_CLIENT_ID = import.meta.env.VITE_GOOGLE_CLIENT_ID;

export default function GoogleLoginButton() {
  const buttonRef = useRef(null);
  const navigate = useNavigate();

  useEffect(() => {
    if (!window.google || !buttonRef.current) return;

    window.google.accounts.id.initialize({
      client_id: GOOGLE_CLIENT_ID,
      callback: handleCredentialResponse,
    });

    window.google.accounts.id.renderButton(buttonRef.current, {
      theme: "outline",
      size: "large",
      text: "continue_with",
      shape: "rectangular",
      width: 240,
    });
  }, []);

  const handleCredentialResponse = async (response) => {
    try {
      console.log("Google Response:", response);
      // response.credential === Google ID token (JWT)
      await api.post("/api/auth/google", {
        credential: response.credential,
      });
      console.log("Logged in via Google");
      navigate("/restaurant");
    } catch (err) {
      console.error("Google login failed", err);
    }
  };

  return <div ref={buttonRef}></div>;
}
```

If `window.google` is undefined on first paint (script still loading), reload once or gate the effect on script load — common GIS timing issue.

### Step 30 — Wire into `Login.jsx`

```jsx
import GoogleLoginButton from "../components/GoogleLoginButton";

// ... existing password form ...

<h2>Google Login</h2>
<GoogleLoginButton />
```

### Step 31 — Load GIS in `index.html`

```html
<script src="https://accounts.google.com/gsi/client" async defer></script>
```

Place in `<head>` (as in the PDF).

### Step 32–37 — Run and test

```bash
npm run dev
```

1. Prefer **Firefox** if Chrome fights local HTTPS (same as Lab 8)
2. Open `https://localhost:3001/login`
3. **Continue with Google** → KU account → consent
4. Land on restaurant list; `/me` should show your **email** as username
5. Logout (Lab 8) and sign in again — should find existing user, not fail on duplicate

---

## Checklist

| # | Check |
| --- | --- |
| 1 | Google Cloud: Web client + JS origin `https://localhost:3001` |
| 2 | Same Client ID in backend `GOOGLE_CLIENT_ID` and frontend `VITE_GOOGLE_CLIENT_ID` |
| 3 | `POST /api/auth/google` verifies token **before** creating a session |
| 4 | Success sets Lab 8 `__Host-token` cookie (not the Google credential) |
| 5 | First Google login creates `User` with username = email |
| 6 | Password login and Google login both reach `/restaurant` the same way |
| 7 | Logout clears cookie + denylist still works |

---

## Exam flash cards from this lab

1. **OAuth** = delegated authorization; **OIDC** = authentication / identity (ID token).
2. **IdP/OP** = Google; **RP** = your app.
3. **ID token** ≠ access token — verify identity claims; don’t use it as your API’s standing Bearer.
4. After federated login, issue **your own** session (cookie JWT here) so logout / AuthZ stay local.
5. Always verify **audience** = your Client ID server-side.
6. SPA “gold standard” grant in lecture = **Auth Code + PKCE**; this lab = GIS ID token → backend verify (know the difference).
7. Lock **JavaScript origins** / redirect URIs to exact HTTPS URLs — open redirects leak codes. — _L14.1_

---

## Homework / stretch (optional)

- Persist `provider` (`local` / `google`) and reject password login for Google-only users
- Return `role` from `/me` (Lab 8 homework) so Google users get the same menu rules
- Compare this flow to a proper **Auth Code + PKCE** Spring OAuth2 Client setup (lecture diagram `oidc_auth_code_flow`)
