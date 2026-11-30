# Changelog

All notable changes are listed here, in English and Italian. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/): data updates are patch versions.

Tutte le modifiche rilevanti sono elencate qui, in inglese e in italiano. Il formato segue [Keep a Changelog](https://keepachangelog.com/it-IT/1.1.0/) e il progetto usa il [versionamento semantico](https://semver.org/lang/it/): gli aggiornamenti dei dati sono versioni patch.

## [Unreleased]

## [1.0.3] - 2026-11-30

### Changed / Modificato

- Minimum PHP version lowered from 7.4 to 7.3, like `pierdolabs/codice-fiscale` 1.0.3. The package only contains data, so it never needed 7.4. / Versione minima di PHP abbassata da 7.4 a 7.3, come `pierdolabs/codice-fiscale` 1.0.3. Il pacchetto contiene solo dati, quindi non ha mai richiesto la 7.4.

## [1.0.2] - 2026-11-28

### Added / Aggiunto

- English README: `README.md` (the Italian version is now `README.it.md`). / README in inglese: `README.md` (la versione italiana ora è `README.it.md`).
- Community files: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`, issue and pull request templates. / File della community: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`, modelli per issue e pull request.
- `NOTICE.md` with the compilation copyright and the source licences. / `NOTICE.md` con il copyright della raccolta e le licenze delle fonti.

### Changed / Modificato

- `LICENSE` now contains the official CC BY 4.0 text, so GitHub and other tools recognize it. The notes on the sources moved to `NOTICE.md`. / `LICENSE` ora contiene il testo ufficiale della CC BY 4.0, così GitHub e gli altri strumenti la riconoscono. Le note sulle fonti sono passate in `NOTICE.md`.

## [1.0.1] - 2026-11-28

### Added / Aggiunto

- `homepage` and `support` links in `composer.json`. / Link `homepage` e `support` in `composer.json`.

### Fixed / Corretto

- Statistik Austria attribution: the data is used under the terms of use of their website, not CC BY 4.0. Also listed in the licence notes. / Attribuzione di Statistik Austria: i dati si usano secondo le condizioni d'uso del sito, non con CC BY 4.0. Citata anche nelle note sulla licenza.

## [1.0.0] - 2026-11-28

### Added / Aggiunto

- First release: 333 TSV files (world, countries, Italian provinces) with first names and surnames by fiscal code triplet, from Wikidata and official statistics. / Prima versione: 333 file TSV (mondo, paesi, province italiane) con nomi e cognomi per tripletta del codice fiscale, da Wikidata e statistiche ufficiali.

[Unreleased]: https://github.com/PierdoLabs/codice-fiscale-names/compare/v1.0.3...HEAD
[1.0.3]: https://github.com/PierdoLabs/codice-fiscale-names/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/PierdoLabs/codice-fiscale-names/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/PierdoLabs/codice-fiscale-names/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/PierdoLabs/codice-fiscale-names/releases/tag/v1.0.0
