# Security Advisory — Stored XSS in Modified Shop Newsletter Module

**CVE:** CVE-2026-154856  
**VulDB:** VDB-460278  
**Status:** Public advisory — CVE assigned  
**Initial Identification:** 2026-11-13  
**Initial Publication:** 2026-11-14  
**Last Updated:** 2026-12-17  
**Advisory Version:** 1.5

---

## 1. Executive Summary

A Stored Cross-Site Scripting (XSS) vulnerability was identified in the Newsletter Module of Modified Shop 3.3.0 rev 16825.

The vulnerability exists in the handling of the `newsletter_body` parameter in `admin/module_newsletter.php`. User-supplied content is stored and subsequently rendered in the administrative interface without adequate output encoding or HTML sanitization, allowing JavaScript execution in the browser of an authenticated user who views the affected newsletter content.

Cross-user execution was confirmed using two separate administrative sessions in a controlled laboratory environment.

**CVE:** CVE-2026-154856  
**VulDB ID:** VDB-460278  
**CWE:** CWE-79 — Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')  
**CVSS v3.1:** 2.4 (Low) — assigned by VulDB

The demonstrated impact is limited to JavaScript execution in the context of the affected administrative interface. Session theft, credential extraction, unauthorized administrative actions, privilege escalation, and data exfiltration were not demonstrated.

Testing was conducted in an authorized laboratory environment.

---

## 2. Affected Product

| Field | Details |
|---|---|
| Product | Modified Shop / modified eCommerce Shopsoftware |
| Affected Version | 3.3.0 rev 16825 |
| Release Tag | `v3.3.0` |
| Commit | `c531afbf7279f6e60ca7cda09f2c9d7ca5305c46` |
| Affected Component | Newsletter Module |
| Affected File | `admin/module_newsletter.php` |
| Vulnerable Parameter | `newsletter_body` |
| Vulnerability Type | Stored Cross-Site Scripting (Stored XSS) |
| CVE | CVE-2026-154856 |
| Vendor | Modified Shop |

**Testing Scope:** The vulnerability was confirmed in version 3.3.0 rev 16825. Other versions have not been independently tested, and their status remains undetermined.

---

## 3. Vulnerability Description

The Newsletter Module accepts user-controlled content through the `newsletter_body` POST parameter.

The submitted value is processed using:

```php
$newsletter_body = xtc_db_prepare_input($_POST['newsletter_body']);
```

The value is subsequently stored in the database.

When an existing newsletter is retrieved, its stored content is inserted directly into the generated HTML response.

The relevant source-to-sink flow is:

1. User-controlled input.
2. Input preparation.
3. Database persistence.
4. Database retrieval.
5. HTML rendering without appropriate output encoding or sanitization.

### 3.1 Input Source

File:

`admin/module_newsletter.php`

Line 39:

```php
$newsletter_body = xtc_db_prepare_input($_POST['newsletter_body']);
```

The application receives the newsletter_body parameter from an HTTP POST request submitted through the Newsletter Module.

The use of `xtc_db_prepare_input()` does not constitute contextual HTML output encoding.

Input preparation and output encoding are different security operations.

### 3.2 Database Persistence

The newsletter content is included in the database data array:

```php
'body' => $newsletter_body
```

The application subsequently performs the database operation using:

```php
xtc_db_perform(TABLE_MODULE_NEWSLETTER, $sql_data_array);
```

Relevant source-code lines: 55–68.

This allows the submitted content to persist beyond the original HTTP request.

### 3.3 Database Retrieval

The application retrieves the newsletter using:

```php
$newsletters_query = xtc_db_query("SELECT *
                                     FROM ".TABLE_MODULE_NEWSLETTER."
                                    WHERE newsletter_id = '".(int)$_GET['ID']."'");
$newsletters_data = xtc_db_fetch_array($newsletters_query);
```

Relevant source-code lines: 172–175.

The previously stored content is retrieved and made available for rendering.

### 3.4 HTML Output Sink

The retrieved content is inserted directly into an HTML response:

```php
echo '<table style="border: 1px solid #a3a3a3; width:100%"><tr><td>'.$newsletters_data['body'].'</td></tr></table>';
```

Relevant source-code line: 375.

The output sink does not apply contextual HTML encoding or an HTML sanitization process before rendering the stored content.

Consequently, attacker-controlled HTML markup containing executable event-handler attributes can be interpreted by the browser when the stored newsletter content is rendered.
---

## 4. Security Impact

The confirmed impact is persistent JavaScript execution in the browser context of authenticated administrative users who have permission to access the affected Newsletter Module and view the stored newsletter content. Execution requires the affected content to be rendered in the user's browser.

### 4.1 Persistent Execution

The submitted content remains stored in the database.

JavaScript execution was reproduced:

- After submitting and saving the newsletter.
- During a subsequent request to access the stored newsletter preview.

The second execution did not require submitting the payload again.

### 4.2 Cross-User Execution

Cross-user validation was performed using two separate accounts.

**Account A — Payload Submission**

Account A was an existing administrative account used to submit and store the proof-of-concept payload.

**Account B — Cross-User Validation**

Account B was originally created as a standard customer account. Using Account A, administrative permissions were subsequently granted to Account B, including permission to access the Newsletter Module.

Account B accessed the previously stored newsletter through a separate authenticated session, triggering JavaScript execution without submitting the payload again.

This confirms that the stored content can execute in a separate authenticated administrative session.

The test does not establish that every administrative role or permission configuration is affected.

### 4.3 Same-Origin Request Test

A separate HTTP request test was manually performed through the browser Developer Tools Console while authenticated as Account B.

The following JavaScript was executed manually:

```javascript
fetch('/admin/module_newsletter.php?ID=1', {
  credentials: 'same-origin'
})
.then(response => response.text())
.then(html => console.log('Status: conteúdo recebido', html.length))
.catch(error => console.error(error));
```

Observed results:

| Field | Result |
|---|---|
| Requested Endpoint | `/admin/module_newsletter.php?ID=1` |
| HTTP Status | 200 OK |
| Final URL | `http://192.168.56.144:8080/admin/module_newsletter.php?ID=1` |
| Redirected | No |
| Response Body Length | 30,313 characters |

This test documents the behavior of a manually initiated same-origin request in the authenticated browser session.

It was not triggered by the stored XSS payload.

The HTTP status and response length alone do not establish the contents or sensitivity of the returned response. No unauthorized administrative action was demonstrated through this test.

### 4.4 Session Cookie Attributes

The following attributes were observed on the application session cookie during testing in the laboratory environment:

| Attribute | Observed Value |
|---|---|
| HttpOnly | Present |
| Secure | Not present |
| SameSite | Lax |

The presence of HttpOnly provides protection against direct JavaScript access to the session cookie.

However, HttpOnly does not prevent JavaScript executing in the application's origin from potentially making same-origin requests using the browser's existing authenticated session.

The absence of the Secure attribute means the cookie is not explicitly restricted to HTTPS transmission.

These observations are security-relevant configuration findings. They do not establish that session theft or session hijacking occurred.

### 4.5 Actions Not Demonstrated

The following activities were not performed or demonstrated:

- Session cookie extraction.
- Session hijacking.
- Unauthorized administrative actions.
- Privilege escalation.
- Unauthorized account modification.
- Data exfiltration.
- Account compromise.
- Execution against users without access to the affected administrative functionality.

The impact assessment must remain limited to the demonstrated behavior.

---

## 5. Vulnerability Classification

| Classification | Value |
|---|---|
| CVE | CVE-2026-154856 |
| CWE | CWE-79 — Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting') |
| OWASP Top 10 | A03:2021 – Injection |
| Vulnerability Type | Stored Cross-Site Scripting |
| Attack Surface | Administrative web interface |
| Attacker Privileges | Administrative access with permission to modify newsletter content |
| Victim Access | Authenticated administrative access with permission to access and render the affected newsletter content |
| User Interaction | Required — the victim must access and render the affected content |
| CVSS Version | 3.1 |
| CVSS Base Score | 2.4 (Low) — assigned by VulDB |
| CVSS Temporal Score | 2.3 — according to VulDB |
| Severity | Low — according to the VulDB assessment |

The tested exploitation scenario required an administrative account with permission to submit or modify newsletter content.

Cross-user validation demonstrated JavaScript execution in a separate authenticated account that had also been granted administrative permissions, including access to the Newsletter Module.

Exploitation by an unprivileged customer account was not demonstrated.

The CVSS score presented above reflects the assessment published by VulDB. No independent CVSS vector is asserted in this advisory.

---

## 6. Proof of Concept

### 6.1 Payload

The following benign payload was used to validate JavaScript execution:

```html
<img src=x onerror=alert(document.domain)>
```

The payload displays the current document domain when the browser processes the injected HTML.

No external communication, credential collection, session extraction, or destructive operation is performed by this payload.

### 6.2 Reproduction Steps

1. Authenticate to the Modified Shop administrative interface using an account with permission to modify newsletter content.
2. Navigate to the Newsletter Module.
3. Create or edit a newsletter with content that can be submitted through the newsletter_body parameter.
4. Submit the proof-of-concept payload through the `newsletter_body` parameter.
5. Save the newsletter.
6. Observe JavaScript execution in the browser.
7. Access the stored newsletter through a subsequent preview request.
8. Observe that JavaScript executes again without resubmitting the payload.
9. Authenticate using a separate account that has been granted administrative permissions, including permission to access the Newsletter Module.
10. Access the previously stored newsletter.
11. Observe JavaScript execution in the second account's browser session.

### 6.3 Expected Result

User-controlled content should not execute as JavaScript when rendered in the administrative interface.

### 6.4 Actual Result

JavaScript execution was confirmed in two separate authenticated administrative sessions. The second execution occurred when the previously stored newsletter content was accessed by another account with permission to use the affected module, without resubmitting the payload.

---

## 7. Source Code Verification

Static source-code analysis confirmed the complete source-to-sink flow:

| Stage | Location | Behavior |
|---|---|---|
| Input | Line 39 | Receives `newsletter_body` |
| Persistence | Lines 55–68 | Stores submitted content |
| Retrieval | Lines 172–175 | Retrieves stored newsletter |
| Output | Line 375 | Renders stored content without appropriate contextual encoding or sanitization |

### 7.1 Source Integrity

The official release source file and the corresponding laboratory source file were compared.

The official source was identified using the release tag and commit documented in Section 2 of this advisory.

The comparison identified a difference in the revision-control header. The executable code was otherwise identical.

SHA-256 hashes of the compared files:

**Official release source file:**

```text
fc5d364e85e83d76972db4a35f7820dbc8e390ce8c0861c3b9802df124f482ba
```

**Laboratory source file:**

```text
65956b2366a917653933b2b3b306b87405819b04d3ffcf91240220b1b936bdfa
```

The differing hashes reflect the identified file-level difference and do not, by themselves, indicate a difference in executable behavior.

The source-code comparison supports the conclusion that the relevant executable code was identical in both compared files.

The hashes are provided to support file identification and integrity verification.

The source-code excerpts and their corresponding SHA-256 manifest are available in the evidence repository.

---

## 8. Cross-User Validation

Cross-user validation was performed on 2026-11-15.

The objective was to determine whether the stored payload could execute in a separate authenticated session.

### 8.1 Test Configuration

| Account | Description |
|---|---|
| Account A | Existing administrative account used to submit and store the payload. |
| Account B | Originally a standard customer account. Administrative permissions, including access to the Newsletter Module, were granted using Account A. |

### 8.2 Procedure

1. Account A submitted the benign payload.
2. The application stored the content.
3. Account B authenticated through a separate browser session.
4. Account B accessed the same stored newsletter.
5. The browser executed the stored JavaScript without a new payload submission.

### 8.3 Result

Cross-user execution was confirmed.

The stored payload executed in Account B's separate authenticated browser session when the account accessed the previously stored newsletter through the Newsletter Module.

This demonstrates that execution is not restricted to the original submitting session and can affect another authenticated administrative account with the required module permissions.

The test does not establish that every administrative role, permission configuration, or application user is affected.

Screenshots documenting the test are available in:

`evidence/03-cross-user/`

---

## 9. HTTP Request Evidence

HTTP request evidence was captured on 2026-11-17 using Firefox Developer Tools.

The captured request corresponds to the submission of newsletter content through:

`POST /admin/module_newsletter.php?action=save`

The request includes the `newsletter_body` parameter containing the proof-of-concept payload.

The evidence package contains:

| File | Description |
|---|---|
| `01-post-request.txt` | Captured HTTP POST request headers |
| `02-post-payload.txt` | Captured HTTP POST request body containing the submitted payload |
| `SHA256SUMS.txt` | SHA-256 integrity manifest |

The session cookie was redacted from the published request evidence.

The captured request documents how the proof-of-concept payload was transmitted to the application.

Database persistence and subsequent JavaScript execution were independently validated through source-code analysis and dynamic testing.

Evidence directory:

`evidence/04-http-requests/`

---

## 10. Evidence Repository

The supporting evidence is organized into the following directories:

```text
Stored-XSS/
├── ADVISORY.md
└── evidence/
    ├── README.md
    ├── 01-source-code/
    ├── 02-poc/
    ├── 03-cross-user/
    ├── 04-http-requests/
    └── 05-validation/
```

### 10.1 Evidence Categories

**01-source-code/**

Contains source-code excerpts documenting the input, database persistence, retrieval, and vulnerable output sink.

**02-poc/**

Contains screenshots documenting payload submission and JavaScript execution.

**03-cross-user/**

Contains screenshots documenting execution in two separate authenticated accounts.

**04-http-requests/**

Contains the captured HTTP POST request, submitted payload, and SHA-256 manifest.

**05-validation/**

Contains the validation record, confirmed results, testing methodology, and limitations.

The evidence repository provides supporting materials for independent technical review and reproduction of the reported vulnerability. It documents the source-code analysis, proof-of-concept execution, cross-user validation, HTTP request evidence, and the scope and limitations of the testing performed.

---

## 11. Remediation Recommendations

### 11.1 If Newsletter Content Is Intended to Be Plain Text

Apply contextual HTML output encoding before inserting the content into the HTML response.

For PHP, an appropriate encoding operation at the output location is:

```php
echo htmlspecialchars(
    $newsletters_data['body'],
    ENT_QUOTES | ENT_SUBSTITUTE,
    'UTF-8'
);
```

Output encoding must be applied at the rendering point, according to the output context, rather than relying exclusively on input filtering or database preparation.

---

### 11.2 If Newsletter Content Is Intended to Contain HTML

If the application requires HTML formatting in newsletter content, applying `htmlspecialchars()` to the entire body may break legitimate functionality.

In this case, implement server-side HTML sanitization using a maintained allowlist-based sanitizer.

The sanitizer should:

- Allow only explicitly required HTML elements.
- Restrict permitted attributes.
- Remove event-handler attributes such as `onerror` and `onclick`.
- Reject dangerous URL schemes.
- Prevent script execution through injected markup.
- Ensure that all output paths handling the stored newsletter content apply the required sanitization.

### 11.3 Additional Security Recommendations

- Review all administrative output locations that render newsletter content to identify similar injection vulnerabilities.
- Apply context-appropriate output encoding consistently across the application.
- Review and enforce least-privilege access controls for the Newsletter Module, separating content creation, modification, and viewing permissions where appropriate.
- Consider implementing Content Security Policy (CSP) as an additional defense-in-depth measure.
- Review session cookie configuration and enable the Secure attribute when the application is served exclusively over HTTPS.
- Implement regression tests covering newsletter creation, modification, preview, and subsequent retrieval to ensure that stored content cannot execute unauthorized JavaScript.
- Review other application modules that accept and persist user-controlled HTML content for similar stored injection vulnerabilities.

Content Security Policy should not be considered a replacement for proper contextual output encoding or HTML sanitization.

---

## 12. Detection and Defensive Considerations

Potential indicators of exploitation include:

- Unexpected HTML markup in newsletter content.
- Event-handler attributes such as `onerror`, `onload`, or `onclick`.
- Suspicious content submitted through the `newsletter_body` parameter.
- Unexpected JavaScript execution when administrators access stored newsletters.

Defensive review should include:

- Inspection of existing newsletter records.
- Review of administrative access logs.
- Examination of newsletter creation and modification events.
- Validation of stored HTML content.
- Review of other application components that render user-controlled content.

The presence of suspicious HTML in a newsletter should be investigated in context. HTML content alone is not sufficient to establish exploitation.

---

## 13. Disclosure Timeline

| Date | Event |
|---|---|
| 2026-11-13 | Initial vulnerability identification |
| 2026-11-13 | Static source-code analysis and source-to-sink identification |
| 2026-11-13 | Dynamic reproduction of Stored XSS |
| 2026-11-14 | Public advisory published |
| 2026-11-14 | Vulnerability submission sent to VulDB |
| 2026-11-15 | Cross-user execution confirmed using two separate authenticated accounts |
| 2026-11-15 | Same-origin request behavior examined through manual browser testing |
| 2026-11-17 | HTTP POST request and payload evidence captured and documented |
| 2026-11-17 | Evidence repository updated with HTTP request and validation documentation |
| 2026-12-17 | VulDB submission accepted |
| 2026-12-17 | CVE-2026-154856 assigned |
| 2026-12-17 | Public VulDB record VDB-460278 published |

The vulnerability was accepted and assigned CVE-2026-154856 through VulDB.

Vendor communication and remediation status are addressed separately in the following section.

---

## 14. Vendor Communication

**Researcher-to-vendor notification status:** No direct notification performed by the researcher.

The researcher did not independently contact the vendor regarding this vulnerability.

According to the public VulDB record, VulDB contacted the vendor during its vulnerability handling process.

VulDB reports that the vendor did not respond to its contact regarding this vulnerability.

The researcher did not independently contact the vendor or receive a direct vendor response.

The vulnerability has been publicly documented under CVE-2026-154856.

Any future vendor response or remediation status will be reflected in a subsequent advisory revision.

---

## 15. Credits

**Researcher:** Diego Teixeira  
**Research Type:** Independent security research  
**Disclosure Status:** Public advisory; CVE assigned — CVE-2026-154856

The vulnerability was identified and validated through authorized testing in a controlled RedScan Academy laboratory environment.

The research included static source-code analysis, dynamic vulnerability reproduction, cross-user validation, and documentation of the technical evidence.

---

## 16. References

1. **CVE-2026-154856** — CVE Record  
   https://www.cve.org/CVERecord?id=CVE-2026-154856

2. **VulDB VDB-460278** — Public vulnerability record  
   https://vuldb.com/vuln/460278

3. **CWE-79** — Improper Neutralization of Input During Web Page Generation ('Cross-site Scripting')  
   https://cwe.mitre.org/data/definitions/79.html

4. **OWASP Cross Site Scripting Prevention Cheat Sheet**  
   https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html

5. **OWASP Top 10:2021 — A03 Injection**  
   https://owasp.org/Top10/A03_2021-Injection/

6. **PHP Documentation — htmlspecialchars()**  
   https://www.php.net/manual/en/function.htmlspecialchars.php

7. **Research Repository — Modified Shop Stored XSS**  
   https://github.com/DBTxx/Sec-Advisories/tree/main/Modified-Shop/Stored-XSS

---

## 17. Revision History

| Version | Date | Changes |
|---|---|---|
| 1.0 | 2026-11-13 | Initial vulnerability documentation |
| 1.1 | 2026-11-14 | Public advisory publication and technical description updates |
| 1.2 | 2026-11-15 | Cross-user validation results added |
| 1.3 | 2026-11-17 | HTTP request evidence and validation documentation added |
| 1.4 | 2026-11-17 | Evidence repository and technical documentation updates |
| 1.5 | 2026-12-17 | CVE assignment, VulDB record publication, CVSS assessment, and disclosure status updates |

---

## 18. Legal Notice

All testing described in this advisory was conducted in a controlled laboratory environment using authorized infrastructure and test accounts.

The proof of concept was designed to demonstrate the reported Stored Cross-Site Scripting vulnerability.

The testing did not demonstrate credential theft, session extraction, unauthorized administrative actions, privilege escalation, data exfiltration, destructive operations, or unauthorized modifications to external systems.

This advisory is provided for security research, vulnerability awareness, and defensive remediation purposes.

No claim is made regarding exploitation or impact outside the tested environment without independent verification.

---

## 19. Researcher & Acknowledgments

**Researcher:** Diego Teixeira  
**GitHub:** https://github.com/DBTxx  
**Research Focus:** Independent vulnerability research, application security, and cybersecurity.

### Acknowledgments

Special thanks to **RedScan Academy** for providing the educational resources, technical environment, and controlled laboratory infrastructure that supported this security research.

The laboratory environment played an important role in enabling the vulnerability identification, controlled reproduction, technical investigation, and validation documented in this advisory.

The researcher acknowledges the contribution of RedScan Academy to practical cybersecurity education and hands-on security research.

This acknowledgment does not imply that RedScan Academy discovered, independently validated, or formally endorses the vulnerability findings described in this advisory.
