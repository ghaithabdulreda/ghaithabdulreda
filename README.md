### 🛡️ Security Research & Contributions

I have successfully identified and reported multiple security vulnerabilities in open-source projects, including [Apache Thrift](https://github.com/apache/thrift), [TDengine](https://github.com/taosdata/TDengine), and [Amazon FreeRTOS-Plus-TCP](https://github.com/FreeRTOS/FreeRTOS-Plus-TCP).

#### FreeRTOS-Plus-TCP (Amazon Web Services)

| Vulnerability | Type | Status | Reference | CVE |
| :--- | :--- | :--- | :--- | :--- |
| Use-After-Free (CWE-416) | High (8.1/10) / Critical (9.2/10) | Accepted/Published – Officially Acknowledged by AWS | [AWS Security Bulletin](https://aws.amazon.com/security/security-bulletins/2026-236-aws/) · [GitHub Advisory](https://github.com/FreeRTOS/FreeRTOS-Plus-TCP/security/advisories/GHSA-xqw2-gmf2-cjr5) | [CVE-2026-144287](https://www.cve.org/CVERecord?id=CVE-2026-144287) |

#### Apache Thrift
| Vulnerability | Type | Status | Reference | CVE |
| :--- | :--- | :--- | :--- | :--- |
| ZLIB Heap-based Buffer Overflow | Critical (9.3/10) | Accepted/Published | [CVE-2026-55971](https://www.cve.org/CVERecord?id=CVE-2026-55971) | CVE-2026-55971 |
| Integer Overflow | High (8.7/10) | Accepted/Published | [CVE-2026-55969](https://www.cve.org/CVERecord?id=CVE-2026-55969) | CVE-2026-55969 |
| Heap Out-of-Bounds Read | Medium (6.9/10) | Accepted/Published | [CVE-2026-55970](https://www.cve.org/CVERecord?id=CVE-2026-55970) | CVE-2026-55970 |

#### TDengine
| Vulnerability | Type | Status | Reference | CVE |
| :--- | :--- | :--- | :--- | :--- |
| Off-by-One Buffer Overflow | High (8.3/10) | Accepted/Published | [GHSA-4v5h-fxjw-vrmq](https://github.com/taosdata/TDengine/security/advisories/GHSA-4v5h-fxjw-vrmq) | CVE-2026-62349 |
| Unauthenticated Remote DoS | High (7.5/10) | Accepted/Published | [GHSA-8pc4-p252-f5m7](https://github.com/taosdata/TDengine/security/advisories/GHSA-8pc4-p252-f5m7) | CVE-2026-62351 |
| SQL Lexer OOB Read | Moderate (5.4/10) | Accepted/Published | [GHSA-5r9p-3j4f-gmgp](https://github.com/taosdata/TDengine/security/advisories/GHSA-5r9p-3j4f-gmgp) | CVE-2026-62353 |
