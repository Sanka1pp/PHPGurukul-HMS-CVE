<div align="center">

<h1>Security Advisory: Multiple Critical Vulnerabilities in PHPGurukul Hospital Management System v4.0</h1>

<p>
  <a href="https://packetstorm.news/files/id/213711"><img src="https://img.shields.io/badge/Packet_Storm-Advisory_Published-blue" alt="Packet Storm" /></a>
  <img src="https://img.shields.io/badge/Severity-Critical-red" alt="Severity" />
  <img src="https://img.shields.io/badge/CVEs_Assigned-5-black" alt="CVEs Assigned" />
  <img src="https://img.shields.io/badge/Status-Unpatched_%280--Day%29-orange" alt="Status" />
</p>

<p><em>"Featured Publication: Jan 2026" — Packet Storm Security</em></p>

</div>

> **"Featured Publication: Jan 2026"** — *Packet Storm Security*

</div>

| Advisory Property | Details |
| :--- | :--- |
| **Vendor** | PHPGurukul |
| **Product** | Hospital Management System (HMS) |
| **Affected Version** | 4.0 |
| **Assigned CVEs** | `CVE-2025-70062`, `CVE-2025-70063`, `CVE-2025-70064`, `CVE-2026-26495`, `CVE-2026-26497` |
| **Status** | Unpatched (0-Day) |
| **Disclosure Date** | January 2026 (Updated December 2026) |
| **Discoverer** | Sankalp Devidas Hanwate (Syntropy Security) |

## 1. Executive Summary
Syntropy Security identified six (3 Critical, 3 High) vulnerabilities in PHPGurukul Hospital Management System v4.0, resulting in five new CVE assignments and one confirmed duplicate of an existing flaw. Together, these vulnerabilities allow unauthenticated remote attackers to bypass administrative authentication, dump the underlying database, access confidential Protected Health Information (PHI) across patient accounts, and achieve full administrative takeover.

Because no vendor patch has been released, immediate compensating controls or decommissioning of exposed instances is recommended.

## 2. Vulnerability Index & Proof of Concept

| Vulnerability | CWE | Severity | CVE ID | Status | Proof Artifacts |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Admin Authentication Bypass (SQLi)**<br>Endpoint: `/hospital/hms/admin/index.php` | CWE-89 | **Critical** | **CVE-2026-26495** | Assigned (Publication Requested) | [PDF Report (Page 7)](Syntropy_Security_HMS_Report_Final.pdf) |
| **Broken Access Control (RBAC)**<br>Endpoint: `/hospital/hms/admin/` | CWE-284 | **Critical** | [**CVE-2025-70064**](https://www.cve.org/CVERecord?id=CVE-2025-70064) | Published | [Exploit Code](RBAC_Privilege_Escalation.txt) |
| **Cross-Site Request Forgery (CSRF)**<br>Endpoint: `/hospital/hms/admin/add-doctor.php` | CWE-352 | **High** | [**CVE-2025-70062**](https://www.cve.org/CVERecord?id=CVE-2025-70062) | Published | [Exploit Code](CSRF_Add_Doctor.txt) / [Video PoC](https://youtu.be/jP3iIFMMA_0) |
| **Insecure Direct Object Reference (IDOR)**<br>Endpoint: `/hospital/hms/view-medhistory.php` (`viewid`) | CWE-639 | **High** | [**CVE-2025-70063**](https://www.cve.org/CVERecord?id=CVE-2025-70063) | Published | [PDF Report (Page 2)](Syntropy_Security_HMS_Report_Final.pdf) / [Video PoC](https://youtu.be/Zmdcmx_cXH0) |
| **Stored Cross-Site Scripting (XSS)**<br>Component: User Profile (`Patient Name` field) | CWE-79 | **High** | **CVE-2026-26497** | Assigned (Publication Requested) | [PDF Report (Page 6)](Syntropy_Security_HMS_Report_Final.pdf) / [Video PoC](https://youtu.be/1Jg05Dsp1NA) |
| **Unauthenticated SQL Injection**<br>Endpoint: `/hospital/hms/get_doctor.php` (`specilizationid`) | CWE-89 | **Critical** | Duplicate of [CVE-2024-10170](https://www.cve.org/CVERecord?id=CVE-2024-10170) | Confirmed | [PDF Report (Page 2)](Syntropy_Security_HMS_Report_Final.pdf) / [Nuclei Template](phpgurukul-hms-sqli.yaml) |

## 3. Technical Analysis

### 3.1 SQL Injection (CWE-89) — `CVE-2026-26495`
The administrative login portal (`/hospital/hms/admin/index.php`) concatenates user-supplied `username` and `password` values directly into SQL queries without parameterization. Tautology payloads (e.g., `admin' OR '1'='1`) bypass authentication completely and grant full administrative access. Separately, `/hospital/hms/get_doctor.php` (`specilizationid`, tracked under `CVE-2024-10170`) permits unauthenticated error-based XPATH injection for full database extraction.

### 3.2 Broken Access Control & IDOR (CWE-284, CWE-639) — `CVE-2025-70064`, `CVE-2025-70063`
Administrative endpoints under `/hospital/hms/admin/` check only for an active session rather than verifying an `admin` role, allowing any self-registered patient to access administrative dashboards via forced browsing (`CVE-2025-70064`). In `/hospital/hms/view-medhistory.php`, the `viewid` parameter is queried without verifying ownership against `$_SESSION['id']`, allowing authenticated patients to enumerate and read other patients' medical histories (`CVE-2025-70063`).

### 3.3 Client-Side & Request Integrity Failures (CWE-352, CWE-79) — `CVE-2025-70062`, `CVE-2026-26497`
The Add Doctor workflow (`/hospital/hms/admin/add-doctor.php`) lacks anti-CSRF tokens, enabling remote attackers to force an authenticated administrator into creating rogue Doctor accounts (`CVE-2025-70062`). In the User Profile module, the `Patient Name` field stores unsanitized input that executes arbitrary JavaScript in the Doctor Dashboard and Admin Panel, enabling session hijacking (`CVE-2026-26497`).

## 4. Remediation Recommendations
No official vendor patch is available. Operators running this codebase should:
1. **Isolate the administrative surface:** Restrict `/hospital/hms/admin/` to trusted internal networks or VPN access.
2. **Parameterize all SQL queries:** Replace concatenated `mysqli_query()` calls with PDO or `mysqli_prepare()` bound parameters.
3. **Enforce server-side authorization:** Verify both `$_SESSION['role'] === 'admin'` on every administrative script and record ownership (`row['UserID'] === $_SESSION['id']`) on patient medical history queries.
4. **Harden state-changing and output paths:** Implement per-session CSRF tokens on all POST forms and context-appropriate HTML output encoding (`htmlspecialchars(..., ENT_QUOTES, 'UTF-8')`) on user-controlled fields.

## 5. Credits & References
- **Research & Discovery:** Sankalp Devidas Hanwate (Syntropy Security)
- **Packet Storm Advisory:** [https://packetstorm.news/files/id/213711](https://packetstorm.news/files/id/213711)
- **Published NVD Records:** [CVE-2025-70062](https://nvd.nist.gov/vuln/detail/CVE-2025-70062) | [CVE-2025-70063](https://nvd.nist.gov/vuln/detail/CVE-2025-70063) | [CVE-2025-70064](https://nvd.nist.gov/vuln/detail/CVE-2025-70064)
- **License:** Educational Use / Responsible Disclosure
