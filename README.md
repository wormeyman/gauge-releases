# Gauge releases

Downloads and the update feed for Gauge, a private system monitor for macOS made by Alex ([byalex33](https://github.com/byalex33)). The source code is in a private repo. This repo holds only the builds and `appcast.xml`.

- **Download** the newest `Gauge-<version>.dmg` from [Releases](https://github.com/wormeyman/gauge-releases/releases).
- **First launch:** the builds are not notarized by Apple, so macOS warns you the first time. Control-click Gauge in Applications and choose Open.
- **Updates:** if you turn on update checks, Gauge reads `appcast.xml` from this repo. Every update is signed, and Gauge checks the signature before it installs anything.
- **Gauge 0.5.0 and older** check `gauge.alex.codes`, which is offline, and they use an older signing key. Install a build from this repo once to get updates again.

## License

MIT. See [LICENSE](LICENSE).
