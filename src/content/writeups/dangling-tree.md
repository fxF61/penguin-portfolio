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
cover: ../../assets/images/dangling-tree.png
coverAlt: "Dangling Tree HTB"
tags: ["windows", "active-directory", "adcs", "dpapi", "smartermail", "dcsync"]
chain: ["SmarterMail: decrypt stored mailbox password → service account", "DPAPI: decrypt master key → unseal credential blob → second user", "AD CS: create the dangling template via CREATE_CHILD on the templates container", "Enroll the forged template for Administrator → PKINIT → TGT", "DCSync → Domain Admin"]
featured: false
retired: false
locked: true
---

<!-- ACTIVE BOX: full walkthrough intentionally withheld from this public repo
     until Dangling Tree retires. The public page shows only the executive
     summary and machine-info card above. To publish on retirement:
       1. paste the ported walkthrough body below this comment,
       2. copy its screenshots into src/assets/images,
       3. add a `cover:` line to the frontmatter if you have machine art,
       4. set `locked: false` and `retired: true`. -->
