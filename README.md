# Ghaith Abdulreda

**Application Security | DevSecOps | Python/Django Developer | 7 published CVEs**

I work in IT as both a developer and a security tester. I test websites, mobile apps and APIs, build web applications with Python and Django, and run services with Docker, Kubernetes and Linux. I also look for bugs in open-source software, and seven of them have been published as CVEs.

Babylon, Iraq | [LinkedIn](https://www.linkedin.com/in/ghaith-abdul-reda/)

## What I do

- **Web, mobile and API security:** I test login, access control and business logic, write clear reports, and retest the fixes with developers.
- **Web development:** Python/Django APIs and management screens, PHP backends, and project work with ASP.NET Core and Next.js/React.
- **DevSecOps and servers:** automated deployment and updates, health monitoring and service recovery on Linux, Docker and Kubernetes.
- **Networks and VoIP:** security reviews of network devices, and FreePBX/SIP setup.
- **Open-source security research:** the CVEs below.

## Published CVEs

| CVE | Project | Bug | CVSS | Fixed in | Credit |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [CVE-2026-55971](https://www.cve.org/CVERecord?id=CVE-2026-55971) | Apache Thrift (C++) | Heap buffer overflow (write) in `THeaderTransport::untransform()` | 9.3 Critical (v4.0) | 0.24.0 | [CVE record](https://www.cve.org/CVERecord?id=CVE-2026-55971) |
| [CVE-2026-144287](https://www.cve.org/CVERecord?id=CVE-2026-144287) | FreeRTOS-Plus-TCP (AWS) | Use-after-free in the TCP listen handler | 8.1 High (v3.1), 9.2 Critical (v4.0) | V4.4.3 | [AWS bulletin](https://aws.amazon.com/security/security-bulletins/2026-236-aws/), [GitHub advisory](https://github.com/FreeRTOS/FreeRTOS-Plus-TCP/security/advisories/GHSA-xqw2-gmf2-cjr5) |
| [CVE-2026-55969](https://www.cve.org/CVERecord?id=CVE-2026-55969) | Apache Thrift | Integer overflow in `TProtocol::checkReadBytesAvailable()`, six language bindings affected | 8.7 High (v4.0) | 0.24.0 | [CVE record](https://www.cve.org/CVERecord?id=CVE-2026-55969) (joint) |
| [CVE-2026-62349](https://www.cve.org/CVERecord?id=CVE-2026-62349) | TDengine | Off-by-one stack buffer overflow in the SQL parser | 8.3 High (v3.1) | 3.4.1.14 | [GitHub advisory](https://github.com/taosdata/TDengine/security/advisories/GHSA-4v5h-fxjw-vrmq) |
| [CVE-2026-62351](https://www.cve.org/CVERecord?id=CVE-2026-62351) | TDengine | Unauthenticated remote DoS, out-of-bounds read in `transDecompressMsg` | 7.5 High (v3.1) | 3.4.1.15 | [GitHub advisory](https://github.com/taosdata/TDengine/security/advisories/GHSA-8pc4-p252-f5m7) |
| [CVE-2026-55970](https://www.cve.org/CVERecord?id=CVE-2026-55970) | Apache Thrift (C++) | Heap out-of-bounds read in `THeaderTransport::readHeaderFormat()` | 6.9 Medium (v4.0) | 0.24.0 | [CVE record](https://www.cve.org/CVERecord?id=CVE-2026-55970) |
| [CVE-2026-62353](https://www.cve.org/CVERecord?id=CVE-2026-62353) | TDengine | Authenticated out-of-bounds read in the SQL lexer `tGetToken` | 5.4 Medium (v3.1) | 3.4.1.14 | [GitHub advisory](https://github.com/taosdata/TDengine/security/advisories/GHSA-5r9p-3j4f-gmgp) |

The Credit column links to the official page that names me as finder or reporter.

> "We would like to thank Ghaith Abdulreda (ghaithabdulreda@) for collaborating on this issue through the coordinated vulnerability disclosure process."
> [AWS Security Bulletin 2026-236](https://aws.amazon.com/security/security-bulletins/2026-236-aws/)

Amazon credits individual researchers in its security bulletins rather than in the CVE record.

Short notes on each one are in [security-research](https://github.com/ghaithabdulreda/security-research).

## Open-source contributions

- **google/libphonenumber**: [#4010](https://github.com/google/libphonenumber/pull/4010), merged. Caps `number_of_leading_zeros` in the Java and C++ implementations to prevent an out-of-memory denial of service from malicious protobuf input.

## Projects

- [**Crypto-Mining-OS**](https://github.com/ghaithabdulreda/Crypto-Mining-OS): a small 32-bit x86 operating system written from scratch, with an assembly bootloader, a C++ kernel, SHA-256 and an interactive shell. Runs in QEMU.

## Tools

- **Security testing:** Burp Suite, OWASP ZAP, Nmap, Wireshark, SQLMap
- **Development:** Python, Django, PHP, REST APIs, Java/Android, Bash
- **Infrastructure:** Linux, Docker, Kubernetes, PostgreSQL, MySQL, FreePBX
- **Code and binary analysis:** Ghidra, GDB, pwndbg, AddressSanitizer, with C, C++ and x86 assembly
