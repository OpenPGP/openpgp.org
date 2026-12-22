---
title: "Minutes of the OpenPGP Email Summit Interim (2026-12-21)"
permalink: /community/email-summit/2026-interim/minutes/
---

{% include toc %}

Attendees:

* Daniel Kahn Gillmor \[dkg\]
* Andrew Gallagher (hockeypuck)
* Daniel Huigens \[twiss\] (Proton)
* Kai Engert (Thunderbird)
* Patrick Brunschwig (Enigmail)
* Aron Wussler (Proton, PQC)
* Jasper Spaans (StartMail)
* Heiko Schaefer (rPGP, OpenPGP card)
* Clint Adams (hOpenPGP, hopenpgp-tools)
* Gunnar Wolf (Debian)
* Michael Richardson
* Stefan Selbitschka
* Thomas Oberndörfer (Mailvelope)
* Bart Butler (Proton)

## Updates

dkg:

* [RFC 9580](https://www.rfc-editor.org/info/rfc9580/)
* [RFC 9980](https://www.rfc-editor.org/info/rfc9980/)
* [tests.openpgp.org](https://tests.openpgp.org/)
* WG drafts:
    * [draft-ietf-openpgp-replacementkey](https://datatracker.ietf.org/doc/draft-ietf-openpgp-replacementkey/)
    * [draft-dkg-openpgp-external-secrets](https://datatracker.ietf.org/doc/draft-dkg-openpgp-external-secrets/)
    * [draft-ietf-openpgp-hkp](https://datatracker.ietf.org/doc/draft-ietf-openpgp-hkp/)
    * [draft-ietf-openpgp-nist-bp-comp](https://datatracker.ietf.org/doc/draft-ietf-openpgp-nist-bp-comp/)
    * [draft-ietf-openpgp-persistent-symmetric-keys](https://datatracker.ietf.org/doc/draft-ietf-openpgp-persistent-symmetric-keys/)
* What do we need to do to make OpenPGP work well with email?
    * We are at a moment in time where we need to use algorithmic agility
    * What should you do today? What should you / your code be able to handle in future?

Status of other topics:

* Fingerprint verification: no progress
* JSON: high level discussions only
* Second device: Kai waiting for PQC availability (in a stable rnp release)
* Unobtrusive signatures: adopted by the mailmaint WG, interest by Microsoft and Apple, S/MIME may drop multipart/signed, Thunderbird has beta support but not shipping by default yet
* Autocrypt v2: implemented in testing, see [draft-autocrypt-openpgp-v2-cert](https://datatracker.ietf.org/doc/draft-autocrypt-openpgp-v2-cert/) (works cleanly in Delta Chat, but is likely to shift choice of primary key algorithm)
* Confidence levels: no progress
* The "keys.openpgp.org" organization is now the "openpgp.org" organization (after a vote), and the board is now in charge of steering all services under openpgp.org (such as tests.openpgp.org), and can operate mailing lists
* Key transparency: not much progress towards standardized KT for OpenPGP. Open question: how to resolve the tension between privacy / right to be forgotten and a public KT record

## PQC Migration

Current state:

* Thunderbird: blocked on RNP progress until recently; the latest RNP RC supports RFC 9580/9980. Can be enabled in Thunderbird daily with a preference. Initially will support v4 ML-KEM encryption subkeys, target early 2027 (depending on library support). v6 key management needs further usability work
* Enigmail: complete new backend with rPGP
* StartMail: using GnuPG 2.4, looking to move to PySequoia
* Proton: v6/PQC keys can be generated and used now in some circumstances
* Aron: we should not let uncertainty about ECC prevent us from deploying ML+ECC now
* OpenKeychain: no sign of RFC 9580/9980 yet, in turn depends on Bouncy Castle
* Mailvelope: needs an OpenPGP.js update (supports v6 but not yet PQC)

Guidance:

* dkg: we should give immediate guidance for what to generate
    * Possible draft: [draft-dkg-openpgp-compat-2026](https://datatracker.ietf.org/doc/draft-dkg-openpgp-compat-2026/)
* Daniel H: we should generate two keys, one PQC and one P-384, and use a certificate bundle
    * Needs replacementkey draft progress?
* RSA-4096 in OpenPGP uses PKCS#1 v1.5 and is deprecated, but use of existing keys is acceptable \[according to RFC 9580, not according to NIST - ed.\]
