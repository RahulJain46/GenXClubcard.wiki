# OWASP 10 
## Injection
### Reproduce - 
* An application is vulnerable to attack when:
* **_User-supplied data is not validated, filtered, or sanitized by the application._**
* **Dynamic queries or non-parameterized calls** without context-aware escaping are used directly in the interpreter.
* Hostile data is used within object-relational mapping (ORM) search parameters to extract additional, sensitive records.
* Hostile data is directly used or concatenated, such that the SQL or command contains both structure and hostile data in dynamic queries, commands, or stored procedures
### Fix - 
* Preventing injection requires keeping data separate from commands and queries.
* The preferred option is to use a safe API, which avoids the use of the interpreter entirely or provides a parameterized interface, or migrate to use Object Relational Mapping Tools (ORMs).
Note: Even when parameterized, stored procedures can still introduce SQL injection if PL/SQL or T-SQL concatenates queries and data, or executes hostile data with EXECUTE IMMEDIATE or exec().
*** _Use positive or “whitelist” server-side input validation._** This is not a complete defense as many applications require special characters, such as text areas or APIs for mobile applications.
* For any residual dynamic queries, escape special characters using the specific escape syntax for that interpreter.
## Broken Authentication
### Reproduce - 
* Permits **_automated attacks such as credential stuffing, where the attacker has a list of valid usernames and passwords_.**
* Permits**_ brute force _**or other automated attacks.
* Permits **_default, weak, or well-known passwords_**, such as “Password1” or “admin/admin“.
* Uses weak or _ineffective credential recovery _and forgot-password processes, such as “knowledge-based answers”, which cannot be made safe.
* Uses plain text, encrypted, or weakly hashed passwords (see A3:2017-Sensitive Data Exposure).
* Has**_ missing or ineffective multi-factor authentication_.**
* **_Exposes Session IDs in the URL_** (e.g., URL rewriting).
*** Does not rotate Session IDs after successful login.**
* Does not properly invalidate Session IDs. User sessions or authentication tokens (particularly single sign-on (SSO) tokens) aren’t properly invalidated during logout or a period of inactivity.
### Prevent = 
* Where possible, implement multi-factor authentication to prevent automated, credential stuffing, brute force, and stolen credential re-use attacks.
* Do not ship or deploy with any default credentials, particularly for admin users.
* Implement weak-password checks, such as testing new or changed
* Ensure registration, credential recovery, and API pathways are hardened against account enumeration attacks by using the same messages for all outcomes.
* Limit or increasingly delay failed login attempts. Log all failures and alert administrators when credential stuffing, brute force, or other attacks are detected.
* Use a server-side, secure, built-in session manager that generates a new random session ID with high entropy after login. 

## Sensitive Data Exposure
Rather than directly attacking crypto, **attackers steal keys, execute man-in-the-middle attacks,** or steal clear text data off the server, while in transit, or from the user’s client, e.g. browser. A manual attack is generally required. Previously retrieved password databases could be brute forced
### Prevent =
* Classify data processed, stored or transmitted by an application. Identify which data is sensitive according to privacy laws, regulatory requirements, or business needs.
* Apply controls as per the classification.
* Don’t store sensitive data unnecessarily.
* Make sure to encrypt all sensitive data at rest.
* Ensure up-to-date and strong standard algorithms, protocols, and keys are in place; use proper key management.
## Cross-Site Scripting (XSS)
XSS allows attackers to execute scripts in the victim’s browser which can hijack user sessions, deface web sites, or redirect the user to malicious sites.
social media is a real easy one, spread it around via Twitter, URL shorteners is another one. Once you see something like a Bitly address, you've got no idea what is actually in the URL. And besides, URLs have so much information in them these days that it's very hard for your average User to tell if one is potentially malicious or not.
### Prevent - 
Using frameworks that automatically escape XSS by design, such as the latest Ruby on Rails, React JS.
Escaping untrusted HTTP request data based on the context in the HTML output (body, attribute, JavaScript, CSS, or URL) will resolve Reflected and Stored XSS vulnerabilities. 
1 .  Use escaping/encoding
2. Sanitize HTML
3. Set the HttpOnly flag
4 .Use a Content Security Policy
You can use the Content-Security-Policy HTTP header to specify your policy, like this:
Content-Security-Policy: policy
- all content to come from the site's own origin
Content-Security-Policy: default-src 'self'
Content-Security-Policy: default-src 'self' *.trusted.com
Content-Security-Policy: default-src 'self'; img-src *; media-src media1.com media2.com; script-src userscripts.example.com

## Cross-Site Request Forgery (CSRF):
### anti-forgery token.
It is usually keyed to the user, so it's unique to them, and it is usually also accompanied by a cookie which is paired to the token in the form and then both pieces of data get sent with the request and validated on the server. Now if they don't match together or if the token is not the right one for the user, then the request is rejected. So really, what all this does is adds essential randomness into the request, and it's randomness that the attacker cannot discover themselves, so they can't, say, write JavaScript to go and pull an individual user's token from the website or they can't use any other means of hijacking it assuming the token has been properly secured. 
-validating the referrer.
And you've got to remember, that referrer gets attached to every single request the browser makes. So checking that the referrer is not from a malicious source is one easy defence. there are controls across cross-origin resource sharing