# visage-web

[ovos-gui-visage](https://github.com/OscillateLabsLLC/ovos-gui-visage)'s web build, the way [Emkay](https://github.com/emkay-voice/emkay) uses it as its screen.

This is not a fork of visage. [`build.json`](build.json) names an upstream commit and the upstream pull requests that are still open, and the [workflow](.github/workflows/build.yml) builds exactly that: the commit, with those pull requests merged on top, through `flutter test` and `flutter build web`. Each build is a release with `ovos-gui-visage-web.tar.gz`, its `.sha256`, and a `SOURCE` file inside that says what went in.

Everything we change in visage goes upstream as a pull request. When upstream releases it, it comes off the `carry` list – the goal is an empty list, and then taking upstream's own build again (see OscillateLabsLLC/ovos-gui-visage#50).

## build.json

| Key | |
| --- | --- |
| `upstream` | The visage repository. |
| `version` | The upstream release the base belongs to; the release tag is `<version>-emkay.<run>`. |
| `base` | The upstream commit. |
| `flutter` | The Flutter version, as upstream's own build uses. |
| `carry` | Open upstream pull requests merged on top, by number. A pull request that doesn't merge stops the build. |

## Carried now

Nothing. The base is upstream's `main` just after 2.8.0, with OscillateLabsLLC/ovos-gui-visage#60 (live-stream position) merged; 2.8.1 will be the first release with it.

## Questions and ideas

Ask, share an idea or show what you made in [Emkay's discussions](https://github.com/orgs/emkay-voice/discussions) – reading needs no account. Something that doesn't work goes in this repo's [issues](https://github.com/emkay-voice/visage-web/issues).

## License

Apache-2.0, like ovos-gui-visage. The build is visage's work, by Oscillate Labs and its contributors.

Made by emkay-voice.
