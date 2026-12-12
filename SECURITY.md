# Security policy

## Report a vulnerability privately

Report a vulnerability in Outfit's builds through GitHub's private vulnerability reporting, never on GitHub Issues, in an email thread, or anywhere else others can read it:

1. Open [the repository's Security tab](https://github.com/outfit-rb/builds/security) and choose **Report a vulnerability**, or go straight to [a new private advisory](https://github.com/outfit-rb/builds/security/advisories/new).
2. Fill in the form. Only the project's maintainers can see what you send.

If you aren't sure that a problem is a vulnerability, report it privately anyway.

## Known vulnerabilities in a published ruby

Each known vulnerability in code that a ruby of this repository's releases holds, which OSV or the security advisories a project publishes on GitHub record, has a public issue here, titled `Known vulnerability in NAME: RECORD`. The issue lists each release and ruby that holds an affected version, and what fixes it, and closes once the newest release of each ruby holds no affected version. Such a vulnerability is public already, so it needs no private report; report privately one that no published record describes.

## What to include

- The version of Outfit's builds, from the tag of the release you downloaded.
- Your system: the build's platform and your operating system's version.
- How to reproduce the problem: the commands you ran, and what happened.

## Which versions get fixes

Outfit fixes its newest release. It makes no promise that an earlier release gets a fix. A fix ships in a new release, so install [the latest release](https://github.com/outfit-rb/builds/releases/latest).
