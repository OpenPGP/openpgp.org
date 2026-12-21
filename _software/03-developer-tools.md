---
title: "Developer Libraries/Tools"
permalink: /software/developer/
excerpt: "Developer Libraries/Tools"
---

All applications on this page implement the OpenPGP standard.
The authors of this webpage are not actively participating in the development of each of these third-party apps.
No security audits have been done by us and, thus, we cannot provide any security guarantees.

## OpenPGP Libraries

* [Bouncy Castle](https://www.bouncycastle.org/) (Low-level Java/C#)
* [calccrypto/OpenPGP](https://github.com/calccrypto/OpenPGP) (C++)
* [Crypt::OpenPGP](https://github.com/perl-Crypt-OpenPGP/Crypt-OpenPGP) (Perl)
* [DidiSoft OpenPGP Library](https://didisoft.com/) (High-level Java/C#/PL/SQL/T-SQL)
* [GnuPG Made Easy (GPGME)](https://www.gnupg.org/related_software/gpgme/) (C,
  with Python and Lisp bindings) [^gpg]
* [go-crypto (ProtonMail fork)](https://github.com/ProtonMail/go-crypto) (Go, low level)
* [GOpenPGP](https://gopenpgp.org) (Go, high level)
* [Haskell OpenPGP](https://hackage.haskell.org/package/openpgp) (Haskell)
* [hOpenPGP](https://hackage.haskell.org/package/hOpenPGP) (Haskell)
* [IPWorks OpenPGP](https://www.nsoftware.com/ipworks/pgp/) (.NET, Java, C++, Python, Delphi, PHP, Node.js, Android, iOS)
* [kbpgp](https://github.com/keybase/kbpgp/) (JavaScript)
* [minipgp6](https://minipgp6.org/) (Rust, v6 only)
* [NeoPG](https://github.com/das-labor/neopg) (C++, GnuPG fork as a library)
* [NetPGP](http://www.netpgp.com/) (C, with Python, Perl and Lua bindings)
* [ObjectivePGP](https://github.com/krzyzanowskim/ObjectivePGP) (Objective C)
* [OCaml PGP](https://github.com/cfcs/ocaml-openpgp) (OCaml)
* [OneCrypto](https://recursiveai.org/onecrypto/) (C#/.NET)
* [OpenKeychain API](https://github.com/open-keychain/openpgp-api) (Java)
* [OpenPGP-PHP](https://github.com/singpolyma/openpgp-php) (PHP)
* [OpenPGP.js](https://openpgpjs.org/) (Javascript)
* [PGPainless](https://pgpainless.org) (Java)
* [PGPy](https://github.com/SecurityInnovation/PGPy/) (Python)
* [RNP](https://www.rnpgp.com/) (C++)
* [rPGP](https://github.com/rpgp/) (Rust)
* [Sequoia PGP](https://sequoia-pgp.org/) (Rust)
* [Swift-PGP](https://github.com/kryptco/swift-pgp/) (Swift)
* [TMCG / dkgpg](http://www.nongnu.org/dkgpg/) (C++)

## Libraries Supporting OpenPGP Smartcards

* [GnuPG Made Easy (GPGME)](https://www.gnupg.org/related_software/gpgme/) (C,
  with Python and Lisp bindings) [^gpg]
* [Hardware Security SDK](https://hwsecurity.dev) (Java)
* [openpgp-card](https://codeberg.org/openpgp-card/openpgp-card) (Rust)
* [OpenSC](https://github.com/OpenSC/OpenSC/wiki/OpenPGP-card) (C)

## Developer Tools

* [Debian Package Signing with GnuPG](https://wiki.debian.org/SecureApt)
* [Git Tools - Signing Your Work with GnuPG](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work)
* [GNOME Keysign](https://wiki.gnome.org/Apps/Keysign)

## Project Missing?

If a project is missing and you would like it included, please open a pull request at [github.com/OpenPGP/openpgp.org](https://github.com/OpenPGP/openpgp.org).
Please note that we only include published, working software, which implements the standard.
The software is ordered alphabetically within the sections.

[^gpg]: GnuPG only supports OpenPGP up to [RFC4880+RFC5581+RFC6637](/about/gnupg) and newer versions generate incompatible formats by default
