# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Releases follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
for what Outfit promises: each release holds the newest release of Ruby,
for each platform, under the names and layout it documents. A newer release
of the same major and minor version of Ruby, such as 4.1.1 after 4.1.0, or a
platform added, is a minor change; a newer major or minor version of Ruby,
such as 4.2.0 after 4.1.5, a platform taken out, or a change to the names or
layout, is a breaking one.

## [Unreleased]

### Changed

- Each ruby holds the Common CA Database's root certificates that Mozilla trusts for TLS, from webpki-root-certs 1.0.12, under CDLA-Permissive-2.0, in place of Mozilla's CA certificates as curl publishes them, under MPL-2.0. The bundle is where it was, `libexec/cert.pem`, or `lib/ruby/ABI/etc/ssl/cert.pem` on Windows, and holds 112 certificates. Of the 113 in curl's extract of 2026-12-03, it leaves out DigiCert Trusted Root G4, which the Common CA Database's report of Mozilla's root store doesn't list as trusted for TLS.
- outfit-rb/build-tools 0.4.0, from c99059d.
