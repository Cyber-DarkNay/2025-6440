<p align="center">
  <img src="https://img.shields.io/badge/CVE-2025--6440-red?style=for-the-badge&logo=common-vulnerabilities-and-exposures"/>
  <img src="https://img.shields.io/badge/CVSS-9.8-CRITICAL?style=for-the-badge&logo=securityscorecard"/>
  <img src="https://img.shields.io/badge/WordPress-Plugin-blue?style=for-the-badge&logo=wordpress"/>
  <img src="https://img.shields.io/badge/WooCommerce-purple?style=for-the-badge&logo=woocommerce"/>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python"/>
  <img src="https://img.shields.io/badge/Author-Cyber%20DarkNay-ff69b4?style=for-the-badge"/>
</p>

<h1 align="center">🧨 CVE-2025-6440 – WooCommerce Designer Pro Unrestricted File Upload</h1>
<p align="center">
  <strong>Unauthenticated Arbitrary File Upload via <code>wcdp_save_canvas_design_ajax</code></strong><br>
  <em>WooCommerce Designer Pro plugin – Remote Code Execution (RCE)</em>
</p>

---

## 📖 Description

The **WooCommerce Designer Pro** plugin for WordPress contains an **unauthenticated arbitrary file upload** vulnerability in the AJAX action `wcdp_save_canvas_design_ajax`. An attacker can upload any file (including malicious PHP scripts) without authentication, leading to **Remote Code Execution (RCE)**.

> **CVSS Score:** 9.8 (Critical)  
> **CWE:** CWE-434 (Unrestricted Upload of File with Dangerous Type)  
> **Attack Vector:** Network | **Complexity:** Low | **Privileges:** None

---

## ⚡ Affected Versions

| Plugin                        | Vulnerable Versions |
| :---------------------------- | :------------------ |
| WooCommerce Designer Pro      | All versions (unpatched) |

> **Note:** This vulnerability has been assigned **CVE-2025-6440**. The plugin may be discontinued. No patch is available.

---

## 🔬 Proof of Concept (PoC)

### 🐍 Python Exploit

```bash
python CVE-2025-6440.py -u http://target.com/wordpress
