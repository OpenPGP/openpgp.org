---
title: "Postfach"
permalink: /software/postfach/
excerpt: "Email Encryption"
---

Postfach is a mail app for Mac, iPhone, and iPad that speaks IMAP and SMTP with the user's own mail server and has OpenPGP built in, with no plug-in. It reads and writes PGP/MIME (RFC 3156) and reads inline PGP. A key is made in the app or imported from GnuPG or Thunderbird, kept in the device's keychain, and backed up as a file those programs read. Postfach encrypts by itself once every recipient of a message has a key, hides the subject of an encrypted message the way Thunderbird does, and reads Autocrypt headers. A recipient's key is looked up only when the user asks for it, through the Web Key Directory and keys.openpgp.org.

The OpenPGP code is the developer's own, written in Swift on the cryptographic primitives of Apple's systems. It is not public and has not been reviewed by an independent firm; what it does and what it does not do is written out in technical detail on the app's website.

### Key Facts

* Developer/Publisher: [esense GmbH](https://www.postfach-app.com/), Basel, Switzerland
* License: Proprietary (Closed Source)
* Encryption Library: the developer's own, on Apple's CryptoKit, CommonCrypto, and Security framework. It reads RFC 9580 and RFC 4880, and writes version 4 keys and SEIPD version 1
* Requirements: macOS 15, iOS 18, or iPadOS 18, or later
* Price:
	* Free for 60 days
	* Then one purchase of US$ 29.99 for Mac, iPhone, and iPad together, with no subscription
	* Encrypting and signing with OpenPGP: a second purchase of US$ 9.99, once, after 14 days of trying it. Reading encrypted mail and checking signatures do not need it
* Web: [https://www.postfach-app.com/openpgp.html](https://www.postfach-app.com/openpgp.html)
* Help:
	* [OpenPGP in Postfach, in technical detail](https://www.postfach-app.com/openpgp-technical.html)
	* [Questions and contact](https://www.postfach-app.com/support.html)
	* [Reporting a vulnerability](https://www.postfach-app.com/openpgp-technical.html#report)
