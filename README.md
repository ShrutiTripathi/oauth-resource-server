# OAuth2 Resource Server — Spring Security

![Java](https://img.shields.io/badge/Java-11-orange?logo=java) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.x-brightgreen?logo=springboot) ![Spring Security](https://img.shields.io/badge/Security-OAuth2-blue?logo=springsecurity) ![Maven](https://img.shields.io/badge/Build-Maven-blue?logo=apachemaven)

A Spring Boot **OAuth2 Resource Server** implementation using Spring Security. This service protects REST endpoints by validating JWT Bearer tokens issued by an external Authorization Server — demonstrating the Resource Server role in a full OAuth2 / OpenID Connect architecture.

---

## What This Project Demonstrates

- Setting up a Spring Boot app as an **OAuth2 Resource Server**
- JWT Bearer token validation via Spring Security's `oauth2-resource-server` starter
- How the Resource Server fits into the OAuth2 authorization flow
- Separation of concerns: Authorization Server vs Resource Server vs Client

---

## OAuth2 Architecture Context

```
┌──────────────┐     1. Request Token      ┌──────────────────────┐
│    Client    │ ─────────────────────────► │ Authorization Server │
│              │ ◄───────────────────────── │  (separate service)  │
└──────────────┘     2. JWT Token           └──────────────────────┘
       │
       │  3. API Request + Bearer Token
       ▼
┌─────────────────────┐     4. Validate JWT    ┌──────────────────────┐
│  Resource Server    │ ──────────────────────► │   Auth Server JWKS   │
│  (this project)     │ ◄────────────────────── │   (public keys)      │
└─────────────────────┘     5. Token Valid      └──────────────────────┘
       │
       │  6. Return Protected Resource
       ▼
    Response
```

---

## Tech Stack

| Technology | Purpose |
|---|---|
| Java 11 | Core language |
| Spring Boot 2.x | Application framework |
| Spring Security OAuth2 Resource Server | JWT validation & endpoint protection |
| Spring Security | Security filter chain |
| Maven | Build & dependency management |

---

## How to Run

### Prerequisites
- Java 11+
- Maven 3.6+
- A running **Authorization Server** (e.g., the companion `certificate-tool` OAuth server or Keycloak)

### Configuration (`application.properties`)
```properties
spring.security.oauth2.resourceserver.jwt.issuer-uri=http://localhost:9000
# OR use jwk-set-uri directly:
spring.security.oauth2.resourceserver.jwt.jwk-set-uri=http://localhost:9000/oauth2/jwks
```

### Steps
```bash
git clone <repo-url>
cd Oauth-resource-server
mvn spring-boot:run
```

---

## Related Projects

| Project | Role |
|---|---|
| `spring-security-jwt` | JWT generation & validation |
| `spring-security-project` | Full OAuth2 Authorization Server + Client |
| `Oauth-resource-server` | **This project** — Resource Server |
