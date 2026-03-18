# OAuth2 Authorization Server & Client in Spring Boot

This project has two applications:

| App | Port | Purpose |
|-----|------|---------|
| Auth Server | 9090 | Issues and manages tokens |
| Client App | 8080 | Consumes tokens and authenticates users |

---

## PART 1: AUTHORIZATION SERVER (port 9090)

### Step 1: Dependencies (pom.xml)

Three dependencies are needed:

```xml
<!-- 1. Web server (Tomcat, REST endpoints) -->
<artifactId>spring-boot-starter-web</artifactId>

<!-- 2. Spring Security (login form, password encoding, filter chains) -->
<artifactId>spring-boot-starter-security</artifactId>

<!-- 3. Makes this app an OAuth2 Authorization Server -->
<artifactId>spring-security-oauth2-authorization-server</artifactId>
<version>0.4.5</version>
```

The third dependency is the important one. Without it, this is just a regular secured web app. It automatically registers all OAuth2 endpoints: `/oauth2/authorize`, `/oauth2/token`, `/oauth2/jwks`, `/userinfo`, etc.

---

### Step 2: application.yml

```yaml
server:
  port: 9090  # Runs on 9090 to avoid clashing with client on 8080
```

Everything else is configured in Java.

---

### Step 3: SecurityConfig.java (The Core)

Two filter chains are needed because the auth server handles two different types of requests.

#### Filter Chain 1 (`@Order(1)`) — OAuth2 Protocol Endpoints

```java
@Bean
@Order(1)
public SecurityFilterChain authorizationServerSecurityFilterChain(HttpSecurity http) throws Exception {
    OAuth2AuthorizationServerConfiguration.applyDefaultSecurity(http);

    http.getConfigurer(OAuth2AuthorizationServerConfigurer.class)
        .oidc(Customizer.withDefaults());

    http.exceptionHandling(exceptions -> exceptions
        .authenticationEntryPoint(new LoginUrlAuthenticationEntryPoint("/login"))
    );

    http.oauth2ResourceServer(rs -> rs.jwt(Customizer.withDefaults()));

    return http.build();
}
```

**What each line does:**

- `@Order(1)` — This filter chain runs first. Intercepts OAuth2 URLs like `/oauth2/authorize`, `/oauth2/token`
- `applyDefaultSecurity(http)` — Registers all OAuth2 endpoints automatically
- `.oidc(Customizer.withDefaults())` — Enables OpenID Connect and adds the `/userinfo` endpoint
- `LoginUrlAuthenticationEntryPoint("/login")` — If user is not logged in and hits `/oauth2/authorize`, redirect them to the `/login` form
- `oauth2ResourceServer(rs -> rs.jwt(...))` — Allows the `/userinfo` endpoint to accept JWT bearer tokens

#### Filter Chain 2 (`@Order(2)`) — Normal Web Security (Login Form)

```java
@Bean
@Order(2)
public SecurityFilterChain defaultSecurityFilterChain(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
        .formLogin(Customizer.withDefaults())
        .logout(logout -> logout
            .logoutSuccessUrl("http://localhost:8080/")
            .permitAll());

    return http.build();
}
```

**What each line does:**

- `@Order(2)` — Runs second. Catches all requests that didn't match Order(1)
- `anyRequest().authenticated()` — Every page requires login
- `.formLogin(Customizer.withDefaults())` — Spring auto-generates the `/login` page
- `.logoutSuccessUrl("http://localhost:8080/")` — After logout, redirect back to the client app

**Why two chains?** Order(1) handles OAuth2 protocol stuff. Order(2) handles the user-facing login form. They serve different purposes and need different security rules.

---

### Step 4: UserDetailsService (Who Can Login)

```java
@Bean
public UserDetailsService userDetailsService() {
    PasswordEncoder encoder = PasswordEncoderFactories.createDelegatingPasswordEncoder();

    UserDetails user = User.builder()
        .username("user")
        .password(encoder.encode("password"))
        .roles("USER")
        .build();

    return new InMemoryUserDetailsManager(user);
}
```

Creates an in-memory user `user/password`. In production, this would be replaced with a database-backed implementation.

---

### Step 5: RegisteredClientRepository (Which Apps Can Use This Server)

```java
@Bean
public RegisteredClientRepository registeredClientRepository() {
    PasswordEncoder encoder = PasswordEncoderFactories.createDelegatingPasswordEncoder();

    RegisteredClient demoClient = RegisteredClient.withId(UUID.randomUUID().toString())
        .clientId("demo-client")
        .clientSecret(encoder.encode("demo-secret"))
        .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
        .authorizationGrantType(AuthorizationGrantType.AUTHORIZATION_CODE)
        .authorizationGrantType(AuthorizationGrantType.REFRESH_TOKEN)
        .authorizationGrantType(AuthorizationGrantType.CLIENT_CREDENTIALS)
        .redirectUri("http://localhost:8080/login/oauth2/code/demo-client")
        .scope(OidcScopes.OPENID)
        .scope(OidcScopes.PROFILE)
        .scope("read")
        .clientSettings(ClientSettings.builder().requireAuthorizationConsent(true).build())
        .build();

    return new InMemoryRegisteredClientRepository(demoClient);
}
```

This is similar to registering your app in Google/GitHub OAuth. It defines:

- `clientId / clientSecret` — The client app's credentials
- `clientAuthenticationMethod` — How the client sends its credentials (Basic Auth header)
- `authorizationGrantType` — What flows are allowed (auth code, refresh token, client credentials)
- `redirectUri` — Where to send the user back after login (must match exactly with what the client sends)
- `scope` — What permissions the client can request
- `requireAuthorizationConsent(true)` — Shows the "Approve" consent screen

---

### Step 6: JWT Signing Keys

```java
@Bean
public JWKSource<SecurityContext> jwkSource() {
    KeyPair keyPair = generateRsaKey();
    RSAPublicKey publicKey = (RSAPublicKey) keyPair.getPublic();
    RSAPrivateKey privateKey = (RSAPrivateKey) keyPair.getPrivate();

    RSAKey rsaKey = new RSAKey.Builder(publicKey)
        .privateKey(privateKey)
        .keyID(UUID.randomUUID().toString())
        .build();
    // ...
}

@Bean
public JwtDecoder jwtDecoder(JWKSource<SecurityContext> jwkSource) {
    return OAuth2AuthorizationServerConfiguration.jwtDecoder(jwkSource);
}
```

- `jwkSource` — Generates an RSA key pair. Private key signs tokens, public key is published at `/oauth2/jwks` so clients can verify tokens
- `jwtDecoder` — Used by the server itself to validate JWTs (e.g., at the `/userinfo` endpoint)

---

## PART 2: CLIENT APP (port 8080)

### Step 1: Dependencies (pom.xml)

```xml
<!-- 1. Web server -->
<artifactId>spring-boot-starter-web</artifactId>

<!-- 2. Makes this app an OAuth2 Client (includes Spring Security) -->
<artifactId>spring-boot-starter-oauth2-client</artifactId>

<!-- 3. HTML templating for the UI -->
<artifactId>spring-boot-starter-thymeleaf</artifactId>
```

> **Note:** `spring-boot-starter-security` is not needed separately — `spring-boot-starter-oauth2-client` already includes it.

---

### Step 2: application.yml (Connect to Auth Server)

```yaml
server:
  port: 8080
  servlet:
    session:
      cookie:
        name: CLIENT_SESSION  # Different cookie name to avoid clash with auth server

spring:
  security:
    oauth2:
      client:
        registration:
          demo-client:
            provider: spring-auth-server
            client-id: demo-client
            client-secret: demo-secret
            authorization-grant-type: authorization_code
            redirect-uri: "http://localhost:8080/login/oauth2/code/demo-client"
            scope: openid, profile, read
            client-authentication-method: client_secret_basic
        provider:
          spring-auth-server:
            issuer-uri: http://localhost:9090
```

**Important:** `client-id`, `client-secret`, `redirect-uri`, and `scope` must exactly match what's registered in the auth server's `RegisteredClientRepository`.

The `issuer-uri` tells Spring to auto-discover all endpoints by fetching `http://localhost:9090/.well-known/openid-configuration`.

---

### Step 3: SecurityConfig.java

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(auth -> auth
                .antMatchers("/", "/error").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2Login(oauth2 -> oauth2
                .defaultSuccessUrl("/", true)
            )
            .logout(logout -> logout
                .logoutSuccessUrl("http://localhost:9090/logout")
                .permitAll()
            );

        return http.build();
    }
}
```

Only **one filter chain** is needed (unlike the server):

- `/` and `/error` are public (no login needed)
- Everything else requires authentication
- `.oauth2Login()` — Enables "Login with OAuth2". After success, redirects to `/`
- `.logout()` — When user logs out, redirects to auth server's `/logout` so both sessions are cleared

---

### Step 4: HomeController

Reads the logged-in `OidcUser` and passes claims, username, and ID token to the Thymeleaf template.

### Step 5: TokenDemoController (Refresh Token)

Manually calls the auth server's `/oauth2/token` endpoint with `grant_type=refresh_token` to exchange the refresh token for a new access token.

---

## THE COMPLETE FLOW

```
User Browser              Client (8080)                    Auth Server (9090)
    |                          |                                  |
    |--GET /------------------>|                                  |
    |   (click Login)          |                                  |
    |--GET /oauth2/authorization/demo-client--------------------->|
    |                          |                                  |
    |<---------302 Redirect to /oauth2/authorize-----------------|
    |                          |                                  |
    |--GET /oauth2/authorize (with client_id, scope)------------>|
    |                          |                                  |
    |<---------302 Redirect to /login (not logged in)------------|
    |                          |                                  |
    |--POST /login (user/password)------------------------------>|
    |                          |                                  |
    |<---------Show consent screen-------------------------------|
    |                          |                                  |
    |--POST (approve scopes)------------------------------------ >|
    |                          |                                  |
    |<---------302 Redirect to client with ?code=ABC-------------|
    |                          |                                  |
    |--GET /login/oauth2/code/demo-client?code=ABC-->|           |
    |                          |--POST /oauth2/token------------>|
    |                          |   (exchange code for tokens)     |
    |                          |<--{access_token, id_token}------|
    |                          |                                  |
    |<---------Home page with user info--|                        |
```

---

## QUICK COMPARISON

| | Auth Server | Client App |
|---|---|---|
| **Key Dependency** | `spring-security-oauth2-authorization-server` | `spring-boot-starter-oauth2-client` |
| **Filter Chains** | 2 (Order 1 for OAuth2 endpoints, Order 2 for login form) | 1 (oauth2Login + logout) |
| **Must Define** | Users, Registered Clients, JWT Keys | Registration config in YAML pointing to server |
| **Port** | 9090 | 8080 |
| **Config Style** | Mostly Java beans | Mostly YAML + small Java config |

---

## HOW TO RUN

1. Start the Auth Server (port 9090)
2. Start the Client App (port 8080)
3. Open `http://localhost:8080` in an incognito browser
4. Click "Login with OAuth2"
5. Login with `user` / `password`
6. Approve consent scopes
7. You'll see the home page with user info, ID token, refresh demo button, and logout button
