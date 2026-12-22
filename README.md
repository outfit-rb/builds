# Outfit's builds

The [releases here](https://github.com/outfit-rb/builds/releases) have Outfit's rubies of the newest release of [Ruby](https://www.ruby-lang.org/), for macOS, Linux, Windows, iOS, and Android. A ruby is Ruby in a folder that runs from anywhere. The rubies are for developers who put Ruby in their software or on their computer, and for tools that download rubies. The repository has the version pins, licenses, and notices that the rubies are built from, and the workflows that build and release them.

## Documentation

- [Outfit's documentation](https://github.com/outfit-rb/.github/blob/trunk/docs/README.md): where to start, with a tutorial and guides for each goal.
- [Install a ruby with mise](https://github.com/outfit-rb/.github/blob/trunk/docs/how-to/install-with-mise.md) on your computer.
- [Download rubies from a tool](https://github.com/outfit-rb/.github/blob/trunk/docs/how-to/download-rubies-from-a-tool.md), such as a packager or a version manager.
- [Releases](https://github.com/outfit-rb/.github/blob/trunk/docs/reference/releases.md): platforms, file names, versions, and URLs.
- [Rubies](https://github.com/outfit-rb/.github/blob/trunk/docs/reference/rubies.md): what is in a ruby on each platform.
- [Licenses in a ruby](https://github.com/outfit-rb/.github/blob/trunk/docs/explanation/licenses-in-a-ruby.md): what you distribute when you distribute a ruby.
- [Changelog](CHANGELOG.md): what changes in each release.
- [Get help](https://github.com/outfit-rb/.github/blob/trunk/docs/README.md#get-help) with a question or a problem.

Report a vulnerability privately, as the [security policy](SECURITY.md) says. To change the builds, read [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Outfit's code here is under [AGPL-3.0-or-later](LICENSES/AGPL-3.0-or-later.txt) and its documentation under [CC-BY-SA-4.0](LICENSES/CC-BY-SA-4.0.txt). Files that go into a ruby have other licenses: [`REUSE.toml`](REUSE.toml) gives the license of every file.

## How this was made

I use three words for how code and prose comes to exist. Code or prose I wrote, I typed by hand, with nothing generated. Code or prose I wrought, an AI agent generated while I iterated with it, and I reviewed every change before committing it, so I take responsibility for every diff. Code or prose I requested, an agent built with little or no review from me, in the style of a "dark factory."

The version pins, license map, and workflows here, and this README, were requested. Agents built them from my goals and decisions, with little review of the diffs. In place of review, a release goes out only when the ruby of every platform builds and passes [ruby/spec](https://github.com/ruby/spec), but for [the examples listed with a reason](https://github.com/outfit-rb/.github/blob/trunk/docs/reference/ruby-spec.md). [declare-ai.org](https://declare-ai.org/1.0.0/total.html).
