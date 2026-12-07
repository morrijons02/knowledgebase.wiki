# Web Security

## Lecture Topics Covered
- Attack surface and the golden rule of web security
- OWASP and the OWASP Top 10
- Key web vulnerabilities: SQL injection, IDOR, path traversal, LFI, XSS, broken authentication
- Authentication beyond passwords: OAuth 2.0, OIDC, SSO, passkeys
- Defensive architecture
- Web security tools and testing
- Further-study topics: CSRF, SSRF, insecure deserialization

---

## 1. Attack Surface

### Golden Rule: Never Trust the Client
- The browser is controlled by the user and must be treated as potentially compromised.
- Users can modify HTML, bypass JavaScript validation, change HTTP headers, and edit cookies.
- Client-side validation is for user experience, not security.
- **All security validation must happen on the server.**

### Three Parts of the Attack Surface

**Server**
- Inputs: forms, file uploads, URL parameters, headers, and cookies.
- Hidden or undocumented API endpoints.
- Objects without authorization checks (BOLA/IDOR).
- Fields that users should not be allowed to set (mass assignment).
- Third-party dependencies and the software supply chain.

**Client / Browser**
- Unsafe DOM operations can cause DOM-based XSS. Example: placing `location.hash` directly into `innerHTML`.
- Sensitive tokens stored in `localStorage` may be exposed to scripts.
- Compromised third-party scripts or widgets can read sensitive page data.
- A secret embedded in JavaScript is not secret; users can inspect the code.

**Person**
- Phishing and social engineering.
- Help-desk procedures and account-reset flows.
- Consent screens that trick users into granting access.

---

## 2. OWASP

- **OWASP** = Open Web Application Security Project.
- A non-profit foundation working to improve software security.
- The **OWASP Top 10** is an awareness document describing major web-application security risks.
- The lecture compares the 2021 and 2025 lists. The main problems remain broadly similar, including:
  - Broken Access Control
  - Security Misconfiguration
  - Software Supply Chain Failures

Use the OWASP Top 10 as guidance when designing, reviewing, and testing web applications.

---

## 3. Key Vulnerabilities

### SQL Injection (SQLi)

**Cause:** Untrusted input is inserted into an SQL command by string concatenation.

Unsafe example:
```sql
query = "SELECT * FROM users WHERE name = '" + userIn + "'";
```

An input such as `' OR '1'='1` can change the meaning of the query, potentially returning every record. `UNION` can also be abused to retrieve data from another table.

**Main defense: parameterised queries**
- Never concatenate user input into SQL strings.
- Use placeholders and let the database driver bind values.
- Input is treated as data, not executable SQL code.

### Insecure Direct Object References (IDOR) / Broken Object-Level Authorization

**Cause:** An application accesses an object using a user-supplied identifier but does not check whether the current user is allowed to access it.

Example:
- A user requests `/student/grades?id=10050`.
- Changing the ID to `10051` returns another student's grades if ownership is not checked.

**Defense**
- Check authorization and ownership on the server for every request.
- Return `403 Forbidden` when the user is not authorized.
- UUIDs can make guessing IDs harder, but **UUIDs do not replace authorization checks**.

### Path Traversal and Local File Inclusion (LFI)

**Path traversal:** User-controlled filenames or paths are manipulated to escape the intended directory, for example by using `../`.

**Local File Inclusion (LFI):** A user-controlled value determines which local file the application includes, potentially allowing unintended files or code to be loaded.

**Defense**
- Do not accept arbitrary filesystem paths from requests.
- Resolve paths and verify they remain inside the permitted root directory.
- Prefer a fixed allowlist/map of permitted names to files.

### Cross-Site Scripting (XSS)

**Concept:** The attacker targets other users by causing attacker-controlled JavaScript to execute in their browsers.

Typical stored-XSS sequence:
1. Attacker submits a malicious comment.
2. The application stores it.
3. Another user views the page.
4. The browser executes the injected script in the site's context.

**Variants**
- **Stored XSS:** Malicious input is saved by the application and executes when users view it.
- **Reflected XSS:** Input is immediately included in a response, such as an error message or search result. A malicious link may deliver the input to a victim.
- **Attribute injection:** Input breaks out of an HTML attribute and adds an event handler.
- **DOM-based XSS:** Client-side JavaScript places untrusted data into an unsafe DOM operation.

### XSS and Session Theft

- A session cookie or JWT can act as a bearer credential: whoever possesses it may be able to act as the user.
- XSS may let an attacker read accessible browser data and send it to an external server.
- A JWT has the structure `header.payload.signature`.
- JWT parts are Base64URL-encoded, **not encrypted**; the contents can be read.
- A weak or guessable signing secret can allow forged tokens.

### XSS Defenses

1. **Context-aware output encoding (primary defense)**
   - Encode special characters before rendering.
   - For example, `<` becomes `&lt;`, so it is displayed as text rather than interpreted as markup.
   - Use framework output-encoding features correctly.

2. **HttpOnly cookies (defense in depth)**
   - Mark session cookies `HttpOnly`.
   - JavaScript cannot read an HttpOnly cookie through `document.cookie`.
   - This can prevent cookie theft through XSS, but XSS may still let an attacker perform actions as the user.

3. **Content Security Policy (CSP)**
   - An HTTP response header that restricts which sources of scripts and other resources the browser may load or execute.
   - Example policy from the lecture: `Content-Security-Policy: default-src 'self'`.

**Important distinction:** Encoding is the primary XSS defense. HttpOnly and CSP add further layers; neither makes unsafe output handling acceptable.

### Broken Authentication

Often caused by logic or configuration mistakes rather than a coding error.

Common mistakes:
- Weak passwords are allowed.
- No lockout or effective rate limiting, enabling brute-force attempts.
- Session IDs are placed in URLs, where they may appear in browser history or logs.

Defenses:
- Use multi-factor authentication (MFA).
- Use established authentication and session-management libraries.
- Do not implement your own cryptography.
- Store and handle session credentials securely.

---

## 4. Authentication Beyond Passwords

### Delegated Identity: OAuth 2.0, OIDC, and SSO

The problem:
- Every application storing its own passwords creates another place where credentials can be exposed.
- Users may reuse passwords across services.

The delegated-identity approach:
- An **Identity Provider (IdP)** authenticates the user.
- The application receives a token instead of handling the user's password.

**OAuth 2.0**
- Delegates **authorization**.
- An access token allows a client to call an API on the user's behalf.
- Scopes limit what the token permits.

**OpenID Connect (OIDC)**
- Adds an identity/authentication layer on top of OAuth 2.0.
- Provides a signed ID token stating who authenticated.

**Single Sign-On (SSO)**
- One identity provider is trusted by multiple applications.
- The user can authenticate through the same provider across those applications.

### OAuth 2.0 Authorization Code Flow

Know the sequence and the roles:

1. The application sends an authorization request to the OAuth service.
2. The request includes values such as `client_id`, `redirect_uri`, `scope`, and `state`.
3. The user is shown a login page and authenticates with the identity provider.
4. The user is shown a consent page and approves the requested access.
5. The OAuth service returns an authorization code through the browser to the application's redirect URI.
6. The application sends the code to the OAuth service in a token request.
7. The OAuth service returns an access token.
8. The application sends an API request to the resource server with the token, typically as a Bearer token.
9. The resource server validates the token and returns the requested data if it is valid.

**Do not confuse the code and token:** The authorization code is exchanged for an access token. The access token is then used to access the resource/API.

### Federated Identity: Benefits and Risks

Benefits:
- Fewer passwords to manage.
- Access can be revoked centrally through the identity provider.
- Passkeys can provide phishing-resistant authentication.

Risks:
- The application depends on and trusts a third party.
- The `redirect_uri` must be checked carefully. A malicious or forged callback can steal an authorization code.
- **Consent phishing:** A user sees a legitimate login/consent flow but is tricked into granting a real scope to the wrong application.

### OAuth and Security Principles

The lecture connects OAuth weaknesses to these principles:

- **Least Privilege:** A bearer token represents authority. Limit its permissions; sender-constrained tokens can reduce the risk of stolen-token use.
- **Complete Mediation:** Do not blindly trust a supplied `redirect_uri`. Use exact matching, `state`, and PKCE.
- **Fail-Safe Defaults:** Security protections such as PKCE should not be optional. Do not give secrets to client applications that cannot keep them secret.
- **Economy of Mechanism:** Unnecessary grants and flows add complexity and attack opportunities. Keep the design as simple as possible.

### Passkeys (WebAuthn)

- Each account uses a public/private key pair.
- The private key stays securely on the user's device or in a password manager; the server stores the public key.
- During registration and sign-in, the website sends a challenge and its origin.
- The device creates a key pair or signs the challenge with the private key.
- The private key is not shared with the website.
- A stolen user database contains public keys, not users' private keys.
- Passkeys are bound to the website's origin, making them resistant to phishing.

**Advantages**
- Nothing to reuse or guess like a password.
- Strong resistance to phishing.
- No shared password secret stored by the server.

**Challenges**
- Lost or stolen devices.
- Account recovery.

**OAuth vs. passkeys**
- OAuth delegates access/authorization.
- A passkey proves the user's identity.
- They can be used together.

---

## 5. Defensive Architecture

### Principles for Building Secure Applications

**Defense in Depth**
- Use multiple independent security layers.
- If one control fails, another may still prevent compromise.
- Example from the lecture: if the firewall fails, authentication may still hold; if authentication fails, input validation may still help.

**Least Privilege**
- Give each component only the permissions it needs.
- The web server should not run as root.
- A database account that only needs to read data should not have permissions such as `DROP TABLE`.

**Reduce the Attack Surface**
- Minimize dependencies and unnecessary functionality.
- Reduce the amount of user input and the number of exposed endpoints.

**No Security by Obscurity**
- A hidden URL is not an access control.
- Paths such as `/robots.txt`, `/.git`, and `/backup` may be discovered.
- Sensitive resources must be protected by real authorization controls.

**Logging and Alerting**
- Record relevant security events.
- Monitor logs and alert on suspicious activity.

**Testing**
- Test the application and its security controls.
- Use the OWASP Top 10 as a source of guidance.

---

## 6. The Security Toolbox

**Authorization warning:** The lecture emphasizes that powerful security tools must only be used on systems you own or have explicit written permission to test, including official practice environments.

### Browser Developer Tools

Open with `F12`.

- **Network tab:** Inspect API requests, headers, parameters, and responses, including requests not obvious from the user interface.
- **Storage tab:** Inspect cookies and LocalStorage for sensitive data.

### Crafting HTTP Requests by Hand

A useful workflow:
1. Open browser Developer Tools.
2. Select the Network tab.
3. Right-click a request and choose **Copy as cURL**.
4. Change one parameter or header.
5. Send the request and inspect the response.

- `curl -i` displays the response status and headers.
- A `200 OK` response does not automatically mean the request was authorized correctly. Check whether the returned data belongs to the requesting user.
- A session cookie is a bearer credential: possession may be enough to act as the user.

### Automated Scanners

| Tool | Purpose described in the lecture |
|---|---|
| `nmap --script vuln` | Checks for known vulnerabilities associated with reachable services and known CVEs. |
| Gobuster / Dirb | Finds paths by trying names from a wordlist, such as `/admin`, `/backup`, and `/.git`. |
| Nikto | Checks web-server versions, default files, and header-related issues. |
| SQLMap | Automates SQL injection testing after an injection point has been identified. |

**Scanner limitations**
- Scanners can find known issues that are reachable and detectable.
- They may miss application-logic flaws.
- For example, a scanner may not discover that an object ID lacks an ownership check or that an application's signing secret is guessable.
- Automated scanning does not replace manual reasoning and testing.

### Interception Proxies

**Burp Suite Community Edition**
- Acts as a Man-in-the-Middle proxy between the browser and server.
- Repeater lets you capture a request, change a parameter, resend it, and inspect the response.

**OWASP ZAP (Zed Attack Proxy)**
- Open-source alternative to Burp Suite.
- Provides automated scanning.

---

## 7. Further-Study Topics Mentioned in the Lecture

These appear on the lecture's “Further Studies” slide and should be understood as follow-up topics.

### Cross-Site Request Forgery (CSRF)
- A vulnerability in which an attacker tricks a user's browser into sending an unwanted request to a site where the user is already authenticated.
- **Difference from XSS:** XSS causes attacker-controlled script to execute in the victim's browser in the context of a site. CSRF abuses the browser's existing authenticated session to make an unwanted request.
- Common defenses include anti-CSRF tokens, checking request origin, and using appropriate `SameSite` cookie settings.

### Server-Side Request Forgery (SSRF)
- A vulnerability where an attacker can make the server send requests to destinations chosen or influenced by the attacker.
- Risks include reaching internal services or resources that are not directly exposed to the internet.
- Mitigations include destination allowlists, validating and restricting URLs/IP ranges, blocking access to internal and metadata endpoints, and controlling outbound network access.

### Insecure Deserialization
- Deserialization converts stored or transmitted data back into objects.
- If an application trusts attacker-controlled serialized data, an attacker may modify an object (for example, one stored in a cookie).
- Unsafe deserialization can trigger dangerous behavior, potentially including Remote Code Execution (RCE), depending on the language, libraries, and application.
- Mitigations include avoiding deserialization of untrusted data, using safe formats and libraries, validating data, and applying integrity protection where appropriate.

*Note: The CSRF, SSRF, and insecure-deserialization descriptions above expand the lecture's Further Studies prompts with concise background explanations; the slides list these as topics to research rather than explaining them in detail.*

---