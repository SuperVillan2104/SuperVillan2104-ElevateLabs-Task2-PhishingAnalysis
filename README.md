# 🛡️ Task 2: Phishing Email Forensic Analysis

## 📌 Case Overview
**Objective:** To analyze a suspicious email sample, identify indicators of compromise (IoC), and determine if it is a phishing attempt.
**Sample Type:** Simulated "Urgent Account Alert" Phishing Email.

## 🛠️ Tools Used
* **Google Admin Toolbox (Messageheader):** Used to analyze SMTP headers for SPF/DKIM verification.
* **Text Editor:** Used for manual inspection of the raw email source code.
* **URL Defanging:** Applied safety protocols to handle malicious links safely.

## 🔎 Forensic Analysis Findings

### 1. Header Analysis (Technical Indicators)
* [cite_start]**SPF Status:** `SOFTFAIL` [cite: 69]
    * *Analysis:* The IP address `192.168.1.55` is not authorized to send emails on behalf of the domain, indicating spoofing.
* **DKIM Status:** `FAIL`
    * *Analysis:* The cryptographic signature does not match, meaning the email contents may have been altered or the sender is faked.
* **Return-Path Mismatch:**
    * *Claimed Sender:* `support@paypal-secure.com`
    * *Actual Return Path:* `transitionng@bad-actor-site.ru`

### 2. Body & Content Analysis (Visual Indicators)
* **Spoofed Sender:** The display name is "PayPal Security Team," but the domain is `paypal-secure.com`, which is not the official `paypal.com`.
* [cite_start]**Urgency & Threat:** The email threatens "permanent account suspension" and "deletion" within 24 hours to panic the victim[cite: 71].
* **Malicious URL:**
    * *Displayed Link:* "Secure Your Account"
    * *Actual Destination:* `hxxp://paypal-login-secure-verify.com.bad-site[.]ru/login.php`
    * *Flag:* The URL uses a deceptive subdomain (`paypal-login...`) but actually leads to a Russian (`.ru`) domain.

## 📸 Evidence of Compromise

### Exhibit A: Header Analysis (SPF Failure)
![Header Analysis](header_analysis.png)
*Figure 1: Google Messageheader tool showing SPF Softfail and DKIM Failure.*

### Exhibit B: Email Body Red Flags
![Body Analysis](email_body_flags.png)
*Figure 2: Annotation of the email body highlighting the spoofed sender and malicious link.*

## 🛡️ Conclusion & Recommendations
This email is a confirmed **Phishing Attempt**.
* **Action Taken:** The sender has been blocked. The malicious URL has been defanged (`hxxp`) for reporting.
* **Recommendation:** Do not click links. Mark as spam and report to the official organization (e.g., `phishing@paypal.com`).

## 🧠 Interview Prep: Key Concepts
* **Defanging:** The practice of breaking a URL (e.g., changing `http` to `hxxp`) so it cannot be accidentally clicked during analysis.
* [cite_start]**Spoofing:** Forging the "From" address to look like a legitimate source[cite: 80].
* **SPF (Sender Policy Framework):** An email authentication method that detects forged sender addresses during delivery.