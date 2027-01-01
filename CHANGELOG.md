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

## [1.6.0] - 2027-01-01

### Changed

- outfit-rb/patches e7801ae, from 4d72938.

## [1.5.0] - 2026-12-31

### Changed

- outfit-rb/patches 4d72938, from 02898be.
- manylinux 2026.12.31-1, from 2026.12.26-1.

## [1.4.0] - 2026-12-30

### Changed

- outfit-rb/patches 02898be, from 404e644.

## [1.3.0] - 2026-12-29

### Changed

- outfit-rb/patches 404e644, from e7633ad.

## [1.2.0] - 2026-12-28

### Changed

- outfit-rb/build-tools 1.8.0, from 1.6.0.
- outfit-rb/patches e7633ad, from 818b001.
- Rust 1.101.0, from 1.100.1.

## [1.1.0] - 2026-12-26

### Changed

- outfit-rb/build-tools 1.6.0, from a62be25.
- outfit-rb/patches 818b001, from 785cee5.
- manylinux 2026.12.26-1, from 2026.12.24-1.

## [1.0.2] - 2026-12-26

### Fixed

- `notices/NOTICES.txt` in each ruby, and the release's `notices.txt` for it, have these words from the source of the code the ruby holds, to their last sentence: CLISP's explanation of the algorithm behind `rationalize`, which the permission to use that algorithm asks for; the exception for the files that Racc writes; the warranty disclaimer in OpenSSL's assembly code and the links that end its CRYPTOGAMS and Camellia terms; the terms of musl's `crypt_blowfish.c`; and the line that offers files of Rust's `libm` under `MIT OR Apache-2.0`.

## [1.0.1] - 2026-12-26

### Fixed

- `notices/NOTICES.txt` in each ruby, and the release's `notices.txt` for it, list the copyright lines in the source of Ruby, of its bundled gems, and of the libraries compiled into the ruby, such as OpenSSL, libffi, and Rust's standard library, each under its license, with the license's words as the source has them. The notices and the SBOM give each component the licenses that its source files give, such as `dtoa` for bigdecimal and `Zlib` for nkf, and give the Windows rubies the runtime code of the compiler that built them. A ruby whose source has a copyright or license notice that Outfit's license map doesn't account for fails its build.

## [1.0.0] - 2026-12-25

### Added

- Version 1.0.0: each release has the newest release of Ruby for each platform, under the names and layout in [Releases](https://github.com/outfit-rb/.github/blob/trunk/docs/reference/releases.md). From this release on, a newer major or minor version of Ruby, such as 4.2.0, a platform taken out, or a change to the names or layout raises the major version. A newer release of the same minor version of Ruby, such as 4.1.1, or a platform added raises the minor version.

### Changed

- outfit-rb/build-tools 2d0fdc2, from 0.23.4.
- `File.lchmod` raises `NotImplementedError` in the default ruby of `arm64_linux`, as in the other glibc Linux rubies.

### Fixed

- `String#crypt` works in the default rubies of `x86_64_linux` and `arm64_linux`, where it raised `NotImplementedError` in 0.5.4. For a traditional DES, extended DES, MD5, bcrypt, SHA-256, or SHA-512 salt, it gives the opt-in rubies' hash. The opt-in rubies still have libxcrypt, which knows more kinds of salt, such as yescrypt's (`$y$`); a default ruby raises `Errno::EINVAL` for those. The hash functions are musl's, compiled into Ruby's library in `lib/`, so the rubies don't need the computer's libcrypt. Ruby 4.1 deprecates the method, and Ruby 4.2 removes it.
- The opt-in rubies of `macos`, `x86_64_linux`, and `arm64_linux` compile a gem's C extension in a folder whose path has a space. In 0.5.4, `gem install` stopped at the first check of the gem's `extconf.rb` there.

## [0.5.4] - 2026-12-25

### Changed

- outfit-rb/build-tools 0.23.4, from 0.23.3.
- outfit-rb/patches 785cee5, from e11dae8.
- Ruby 4.1.0, from 4.1.0-preview2.
- manylinux 2026.12.24-1, from 2026.12.19-1.

## [0.5.3] - 2026-12-24

### Changed

- outfit-rb/build-tools 0.23.3, from 0.23.2.
- outfit-rb/patches e11dae8, from fdc8b7b.

## [0.5.2] - 2026-12-23

### Changed

- MSYS2's packages 2026-12-23, from 2026-12-21.

### Fixed

- The notices and SBOM of each macOS, Linux, and Android ruby give the Rust standard library's full license, `MIT AND Apache-2.0 WITH LLVM-exception AND (MIT OR Apache-2.0)`, with the license texts of its `compiler_builtins`. Before, they gave `MIT OR Apache-2.0` and left those texts out.

## [0.5.1] - 2026-12-23

### Added

- The x64 and ARM64 Windows rubies have YJIT, off until a program turns it on with `--yjit` or `RubyVM::YJIT.enable`, as on macOS, Linux, and Android. Ruby's maintainers support YJIT on Windows only in builds made with Microsoft's compiler, and these rubies are MinGW builds. With YJIT, Ruby's DLL holds Rust's standard library, under `MIT AND Apache-2.0 WITH LLVM-exception AND (MIT OR Apache-2.0)`, and on ARM64 also LLVM's libunwind, under `Apache-2.0 WITH LLVM-exception`. The x64 DLL is about 1.5 MB larger. ZJIT stays out of the Windows rubies, since its Rust doesn't compile for Windows.

### Changed

- outfit-rb/build-tools 0.23.2, from 0.23.0.
- outfit-rb/patches fdc8b7b, from 73e1ebf.

## [0.5.0] - 2026-12-23

### Changed

- **Breaking:** in the Windows rubies, x64 and ARM64, `rb_len_t`, the C type of String and Array lengths and indices, is 64 bits, where it was 32. rake-compiler-dock 1.13.0.rc2 compiles gems for Ruby 4.1 on Windows with 64-bit lengths. Compile again each extension, and each program that embeds Ruby, that you compiled against an earlier Windows ruby of 4.1: Ruby loads them with no error, and they read wrong lengths and indices. Check your C code for a `long *` passed where Ruby's headers take `rb_len_t *`, as in `rb_range_beg_len`. GCC 14 or later and Clang 22 or later, such as the GCC that builds the x64 ruby and the Clang that builds the ARM64 ruby, reject such a call. An earlier compiler only warns, with `-Wincompatible-pointer-types`, and when the extension runs, Ruby writes 8 bytes into your 4-byte `long`.
- outfit-rb/build-tools 0.23.0, from 0.22.14.
- outfit-rb/patches 73e1ebf, from fe461e4.

## [0.4.2] - 2026-12-23

### Added

- The ARM64 Windows opt-in ruby holds GMP 6.3.0, which its Ruby calls for arithmetic on large Integers, and `Integer::GMP_VERSION` is `"GMP 6.3.0"`. GMP is `LGPL-3.0-or-later OR GPL-2.0-or-later`, so the ruby holds it as `bin/libgmp-10.dll`, which you can replace, with its source and how to replace it in `notices/sources/gmp/`, which the release's `sources.tar.gz` for the ruby holds too.

### Changed

- outfit-rb/build-tools 0.22.14, from 0.22.13.
- outfit-rb/patches fe461e4, from 94e0ca1.

## [0.4.1] - 2026-12-22

### Changed

- outfit-rb/build-tools 0.22.13, from 0.22.12.

### Fixed

- The iOS ruby has Ruby's `expect` library again, so `require "expect"` gives you `IO#expect`. `require "pty"` still raises `LoadError`, since pty needs `fork`.

## [0.4.0] - 2026-12-22

### Added

- The opt-in rubies for aarch64 Linux (glibc and musl), iOS, and Android hold GMP 6.3.0, which their Ruby calls for arithmetic on large Integers, and `Integer::GMP_VERSION` is `"GMP 6.3.0"`. GMP is `LGPL-3.0-or-later OR GPL-2.0-or-later`, so each of these rubies holds it as a shared library that you can replace, with its source and how to replace it in `notices/sources/gmp/`, which the release's `sources.tar.gz` for the ruby holds too. On Android, `OutfittedRuby.aar` holds `libgmp.so` for each ABI beside `libruby.so`. On iOS, each slice holds `lib/libgmp.dylib`, and its `outfit.links` lists it, after Ruby's library, as the framework `OutfittedRubyGMP`. An app that embeds the iOS opt-in ruby without that framework ends as it starts.

### Changed

- outfit-rb/build-tools 0.22.12, from 0.21.0.

### Removed

- **Breaking:** support for Android 8.0 to 13 (API levels 26 to 33) in the Android ruby. It needs Android 14 (API level 34) or later, the oldest Android that Google still gave security updates to on 2026-12-16, so an app that supports Android 8.0 to 13 can't take it. The build of an app that depends on `OutfittedRuby.aar` and has a `minSdkVersion` below 34 fails with an error of Android's Gradle plugin that gives 34. An app that copies the AAR's libraries into its folders builds with any `minSdkVersion`.

### Fixed

- Android's Gradle plugin no longer adds the permissions `READ_PHONE_STATE`, `READ_EXTERNAL_STORAGE`, and `WRITE_EXTERNAL_STORAGE` to each app that depends on `OutfittedRuby.aar`.
- The SBOMs of the iOS and Android rubies relate each compiled file to the library of its own slice or ABI. Before, a file of one slice could depend on the other slice's `OutfittedRuby`, and a file of one ABI on the other ABI's `libruby.so`.

## [0.3.10] - 2026-12-22

### Added

- The opt-in rubies for x86_64 Linux (glibc and musl), macOS, and x64 Windows hold GMP 6.3.0, which their Ruby calls for arithmetic on large Integers, and `Integer::GMP_VERSION` is `"GMP 6.3.0"`. GMP is `LGPL-3.0-or-later OR GPL-2.0-or-later`, so each of these rubies holds it as a shared library that you can replace, with its source and how to replace it in `notices/sources/gmp/`, which the release's `sources.tar.gz` for the ruby holds too.

## [0.3.9] - 2026-12-21

### Changed

- outfit-rb/patches 94e0ca1, from 24536d9.
- MSYS2's packages 2026-12-21, from 2026-12-17.

## [0.3.8] - 2026-12-20

### Changed

- outfit-rb/patches 24536d9, from 10eaf78.

## [0.3.7] - 2026-12-19

### Changed

- outfit-rb/patches 10eaf78, from 852ffc2.
- manylinux 2026.12.19-1, from 2026.12.11-1.

## [0.3.6] - 2026-12-18

### Changed

- outfit-rb/patches 852ffc2, from d0e0b97.
- MSYS2's packages 2026-12-17, from 2026-12-12.

## [0.3.5] - 2026-12-16

### Changed

- outfit-rb/patches d0e0b97, from 80e2f69.

## [0.3.4] - 2026-12-16

### Changed

- outfit-rb/build-tools 0.21.0, from 0.20.1.
- outfit-rb/patches 80e2f69, from 961d68e.

## [0.3.3] - 2026-12-16

### Changed

- outfit-rb/build-tools 0.20.1, from 0.19.9.
- outfit-rb/patches 961d68e, from 1c26798.

## [0.3.2] - 2026-12-16

### Changed

- outfit-rb/patches 1c26798, from 15d4018.
- outfit-rb/build-tools 0.19.9, from 0.19.1.
- llvm-mingw 20261215, from 20261202.

## [0.3.1] - 2026-12-13

### Changed

- outfit-rb/build-tools 0.19.1, from 0.19.0.

## [0.3.0] - 2026-12-13

### Added

- The notices and SBOM of the Windows rubies list the bundled gem win32ole under `(Ruby OR BSD-2-Clause) AND (GPL-1.0-or-later OR Artistic-1.0-Perl)`, and each Windows ruby carries the gem as `notices/sources/ruby/gems/win32ole-*.gem`.
- Each Windows ruby carries Ruby's `win32/win32.c` and `include/ruby/win32.h` in `notices/sources/ruby/`, and its notices and SBOM list them under `GPL-1.0-or-later OR Artistic-1.0-Perl`.

### Changed

- The musl Linux and Android rubies trust the computer's CA certificate file, the first of `/etc/ssl/certs/ca-certificates.crt`, `/etc/pki/tls/certs/ca-bundle.crt`, `/etc/ssl/ca-bundle.pem`, and `/etc/ssl/cert.pem` that they can read, and their own `libexec/cert.pem` only where the computer has none of those files, as the macOS and glibc Linux rubies do. A ruby that trusts its own file finds it through `SSL_CERT_FILE`, which its `openssl.rb` sets, as the macOS and glibc Linux rubies' does, in place of `PORTABLE_RUBY_SSL_CERT_FILE`, which no ruby sets or reads. The iOS and Windows rubies look at none of the computer's files.
- Every ruby leaves out its own CA certificate file when `SSL_CERT_DIR` is set, as it does when `SSL_CERT_FILE` is, and the Android ruby's OpenSSL reads the folder in `SSL_CERT_DIR` in an app.
- The notices and SBOM of the musl Linux, Android, iOS, and Windows rubies list the code Outfit's patches took from jdx/ruby, in place of rv-ruby's.
- outfit-rb/patches 15d4018, from b912799.
- **Breaking:** outfit-rb/build-tools 0.19.0, from 0.17.0. A release holds each ruby's bundle of sources as `ruby-VERSION.WORD.sources.tar.gz`, which `ruby-VERSION.WORD.lgpl-sources.tar.gz` named before, and the bundle's top folder is `ruby-WORD-sources`. The notices and SBOM of each ruby give the new name. Download the bundle by its new name.

## [0.2.4] - 2026-12-13

### Added

- The notices and SBOM of the iOS ruby list the code that Outfit's build took from xord/cruby, under MIT, with xord/cruby's license text.

### Changed

- outfit-rb/build-tools 0.17.0, from 0.16.3.
- outfit-rb/patches b912799, from d8019f7.

## [0.2.3] - 2026-12-13

### Changed

- outfit-rb/build-tools 0.16.3, from 0.15.2.
- outfit-rb/patches d8019f7, from cfccc85.

## [0.2.2] - 2026-12-13

### Changed

- outfit-rb/build-tools 0.15.2, from 0.15.1.

## [0.2.1] - 2026-12-13

### Changed

- outfit-rb/build-tools 0.15.1, from 0.11.1. Each ruby's `NOTICES.txt` carries the text of every license and exception its SBOM names. Its SBOM gives each file the license of the code the file is made of, where it gave `NOASSERTION`, and each `LicenseRef-` license's full text. The notices and SBOM also list the code of others that Ruby's `LEGAL` lists, each with its license; the three IBM mapping tables of Ruby's Big5 transcoder; and the C library's start files that the linker puts into the ruby's programs and libraries: glibc's in the glibc rubies, musl's in the musl rubies, and bionic's in the Android ruby.
- outfit-rb/patches cfccc85, from 8648eb8.

## [0.2.0] - 2026-12-12

### Changed

- **Breaking:** outfit-rb/build-tools 0.11.1, from 0.10.0. The `arm64_linux` ruby needs glibc 2.39 or later, where it needed glibc 2.28: every program holds the start code of the glibc it was built against, and glibc's start code for ARM64 carries glibc's linking exception only from glibc 2.37, so this ruby is built against glibc 2.39. The `arm64_linux_optin` ruby still needs glibc 2.28, and holds glibc 2.28's start code, under LGPL-2.1-or-later, in its `bin/ruby`; it carries, in `notices/sources/glibc/`, the source of that glibc and the rest of `bin/ruby`'s object code, with how to link `bin/ruby` again, as its `lgpl-sources.tar.gz` does. The `x86_64_linux` and `x86_64_linux_optin` rubies still need glibc 2.28.

## [0.1.2] - 2026-12-12

### Changed

- outfit-rb/patches 8648eb8, from 6906e34.
- manylinux_2_28 2026.12.11-1, from 2026.12.08-1.
- MSYS2's packages 2026-12-12, from 2026-12-08.

## [0.1.1] - 2026-12-12

### Changed

- outfit-rb/build-tools 0.10.0, from 0.9.0.

## [0.1.0] - 2026-12-12

### Added

- The `arm64_windows` ruby holds LLVM's C++ runtime, `libc++.dll` and `libunwind.dll`, in `bin/`, beside `ruby.exe`, under Apache-2.0 with LLVM's exception, with its license texts in `notices/`. A gem's C++ extension compiled with MSYS2's CLANGARM64 `clang++`, or precompiled for `aarch64-mingw-ucrt` against that runtime, loads on a computer without MSYS2.
- The `x86_64_windows` and `arm64_windows` rubies hold `libz-1.dll` and `libffi-8.dll` in `bin/`, beside `ruby.exe` and Ruby's DLL, so a gem's extension compiled against MSYS2's zlib or libffi loads with nothing of MSYS2 on `PATH`, through `bin\ruby.exe`, or through a program that embeds Ruby's DLL from `bin\` or gives `bin\` to `SetDllDirectoryW`.
- Each release holds an opt-in ruby for every platform beside its default ruby, its files named with `_optin` after the platform's word, such as `ruby-VERSION.macos_optin.tar.gz`. On every platform but glibc Linux, it holds the same files as the default ruby.
- A program that embeds a ruby, on every platform, names the CA certificate file its OpenSSL trusts by default with `ruby_embed_ssl_cert_file`, which it sets before CRuby starts, with nothing in the environment of the Ruby it runs. OpenSSL takes that file whatever the environment holds; `SSL_CERT_FILE` names another only when the program honors it. [What a program that embeds a patched ruby sets](https://github.com/outfit-rb/.github/blob/trunk/docs/reference/patches.md#ruby_embed_ssl_cert_file) describes the variable.

### Changed

- Each ruby holds the Common CA Database's root certificates that Mozilla trusts for TLS, from webpki-root-certs 1.0.12, under CDLA-Permissive-2.0, in place of Mozilla's CA certificates as curl publishes them, under MPL-2.0. The bundle is where it was, `libexec/cert.pem`, or `lib/ruby/ABI/etc/ssl/cert.pem` on Windows, and holds 112 certificates. Of the 113 in curl's extract of 2026-12-03, it leaves out DigiCert Trusted Root G4, which the Common CA Database's report of Mozilla's root store doesn't list as trusted for TLS.
- The default rubies of `x86_64_linux` and `arm64_linux` hold no libxcrypt. Their `String#crypt` computes the traditional DES hash and no other: a salt of another format, such as SHA-512's `$6$...`, gives a DES hash and raises no error. Their opt-in rubies hold libxcrypt, for its other formats, and only they have an `lgpl-sources.tar.gz`, with its source.
- No ruby holds the Silk icons of rdoc's Darkfish template, which nothing in rdoc uses.
- outfit-rb/build-tools 0.8.6, from c99059d. The notices of each ruby hold the address of outfit-rb/builds and the commit that built it.
- outfit-rb/patches 280ec02, from 57ea2bb.
- outfit-rb/build-tools 0.8.7, from 0.8.6. The notices and SBOM of each ruby take the address of the releases from outfit-rb/builds, the repository that builds it, and read as they did.
- outfit-rb/build-tools 0.8.10, from 0.8.7.
- outfit-rb/patches 6906e34, from 280ec02.
- outfit-rb/build-tools 0.9.0, from 0.8.10. Each ruby's OpenSSL takes Outfit's changes to its source, and each ruby's `openssl.rb` the lines that tell OpenSSL where its CA certificates are, from outfit-rb/patches, and trusts the same CA certificates as it did.

### Fixed

- Each ruby's `notices/NOTICES.txt` holds, as `ruby/LEGAL`, the `LEGAL` of the Ruby source the ruby is built from. It held a copy from another Ruby, which had no entry for `win32/vcpkg-ports/mimalloc` and listed `ext/json/ext/vendor/ryu.h` where Ruby 4.1.0-preview2's `LEGAL` lists `ext/json/vendor/fast_float_parser.h`.

[Unreleased]: https://github.com/outfit-rb/builds/compare/v1.6.0...HEAD
[1.6.0]: https://github.com/outfit-rb/builds/releases/tag/v1.6.0
[1.5.0]: https://github.com/outfit-rb/builds/releases/tag/v1.5.0
[1.4.0]: https://github.com/outfit-rb/builds/releases/tag/v1.4.0
[1.3.0]: https://github.com/outfit-rb/builds/releases/tag/v1.3.0
[1.2.0]: https://github.com/outfit-rb/builds/releases/tag/v1.2.0
[1.1.0]: https://github.com/outfit-rb/builds/releases/tag/v1.1.0
[1.0.2]: https://github.com/outfit-rb/builds/releases/tag/v1.0.2
[1.0.1]: https://github.com/outfit-rb/builds/releases/tag/v1.0.1
[1.0.0]: https://github.com/outfit-rb/builds/releases/tag/v1.0.0
[0.5.4]: https://github.com/outfit-rb/builds/releases/tag/v0.5.4
[0.5.3]: https://github.com/outfit-rb/builds/releases/tag/v0.5.3
[0.5.2]: https://github.com/outfit-rb/builds/releases/tag/v0.5.2
[0.5.1]: https://github.com/outfit-rb/builds/releases/tag/v0.5.1
[0.5.0]: https://github.com/outfit-rb/builds/releases/tag/v0.5.0
[0.4.2]: https://github.com/outfit-rb/builds/releases/tag/v0.4.2
[0.4.1]: https://github.com/outfit-rb/builds/releases/tag/v0.4.1
[0.4.0]: https://github.com/outfit-rb/builds/releases/tag/v0.4.0
[0.3.10]: https://github.com/outfit-rb/builds/releases/tag/v0.3.10
[0.3.9]: https://github.com/outfit-rb/builds/releases/tag/v0.3.9
[0.3.8]: https://github.com/outfit-rb/builds/releases/tag/v0.3.8
[0.3.7]: https://github.com/outfit-rb/builds/releases/tag/v0.3.7
[0.3.6]: https://github.com/outfit-rb/builds/releases/tag/v0.3.6
[0.3.5]: https://github.com/outfit-rb/builds/releases/tag/v0.3.5
[0.3.4]: https://github.com/outfit-rb/builds/releases/tag/v0.3.4
[0.3.3]: https://github.com/outfit-rb/builds/releases/tag/v0.3.3
[0.3.2]: https://github.com/outfit-rb/builds/releases/tag/v0.3.2
[0.3.1]: https://github.com/outfit-rb/builds/releases/tag/v0.3.1
[0.3.0]: https://github.com/outfit-rb/builds/releases/tag/v0.3.0
[0.2.4]: https://github.com/outfit-rb/builds/releases/tag/v0.2.4
[0.2.3]: https://github.com/outfit-rb/builds/releases/tag/v0.2.3
[0.2.2]: https://github.com/outfit-rb/builds/releases/tag/v0.2.2
[0.2.1]: https://github.com/outfit-rb/builds/releases/tag/v0.2.1
[0.2.0]: https://github.com/outfit-rb/builds/releases/tag/v0.2.0
[0.1.2]: https://github.com/outfit-rb/builds/releases/tag/v0.1.2
[0.1.1]: https://github.com/outfit-rb/builds/releases/tag/v0.1.1
[0.1.0]: https://github.com/outfit-rb/builds/releases/tag/v0.1.0
