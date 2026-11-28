# Contributing / Contribuire

[English](#english) · [Italiano](#italiano)

## English

Thanks for helping improve the names dictionary. You can write issues, discussions and pull requests in English or Italian.

### How this package works

The files in `data/` are **generated**: don't edit them by hand. They are rebuilt by `composer build-names` in the main library, [PierdoLabs/codice-fiscale](https://github.com/PierdoLabs/codice-fiscale), whose scripts (`bin/build-names.php`, `bin/name-sources.php`) download the sources and compute the counts. A pull request that edits a TSV file directly would be overwritten at the next rebuild.

So:

- **A name is missing, wrong or ranked oddly:** open an issue here with the "Data problem" form. Include the triplet, the country or province and the expected name.
- **A new source of names:** open an issue here with the "New data source" form, or a pull request in [codice-fiscale](https://github.com/PierdoLabs/codice-fiscale) that adds it to `bin/name-sources.php`.
- **Questions** go in [Discussions](https://github.com/orgs/PierdoLabs/discussions).
- **Personal data:** never paste real fiscal codes or data of real people. Use invented data; public statistics are fine.

### Rules for data sources

- Only sources with an **open licence** that allows redistribution, with the licence stated. The attribution must be added to both READMEs (`README.md` and `README.it.md`) and, if it is a new kind of licence, to [NOTICE.md](NOTICE.md).
- Official statistics and open data from public bodies are preferred. Wikidata is already included.
- **Never** datasets derived from leaks, scraping or personal data collected without a legal basis (for example the many datasets derived from the 2021 Facebook leak).

### Releases

After a rebuild, the maintainer commits the new `data/`, adds a line to [CHANGELOG.md](CHANGELOG.md) and tags a new version. Data updates are patch versions; a change in the TSV format would be a new major version of both packages.

### Licence

By contributing, you agree that your contribution is released under the licence of this package ([CC BY 4.0](LICENSE) for the compilation), within the terms of the original sources.

## Italiano

Grazie per voler migliorare il dizionario dei nomi. Issue, discussioni e pull request si possono scrivere in italiano o in inglese.

### Come funziona questo pacchetto

I file in `data/` sono **generati**: non modificarli a mano. Li rigenera `composer build-names` nella libreria principale, [PierdoLabs/codice-fiscale](https://github.com/PierdoLabs/codice-fiscale), i cui script (`bin/build-names.php`, `bin/name-sources.php`) scaricano le fonti e calcolano i conteggi. Una pull request che modifica direttamente un file TSV verrebbe sovrascritta alla rigenerazione successiva.

Quindi:

- **Un nome manca, è sbagliato o ha una posizione strana:** apri qui una issue con il modulo "Problema nei dati". Indica la tripletta, il paese o la provincia e il nome atteso.
- **Una nuova fonte di nomi:** apri qui una issue con il modulo "Nuova fonte di dati", oppure una pull request in [codice-fiscale](https://github.com/PierdoLabs/codice-fiscale) che la aggiunge a `bin/name-sources.php`.
- **Le domande** vanno nelle [Discussions](https://github.com/orgs/PierdoLabs/discussions).
- **Dati personali:** non incollare mai codici fiscali o dati di persone reali. Usa dati inventati; le statistiche pubbliche vanno bene.

### Regole per le fonti di dati

- Solo fonti con **licenza aperta** che permetta la ridistribuzione, indicando la licenza. L'attribuzione va aggiunta in entrambi i README (`README.md` e `README.it.md`) e, se è un tipo di licenza nuovo, in [NOTICE.md](NOTICE.md).
- Sono preferite le statistiche ufficiali e gli open data di enti pubblici. Wikidata è già inclusa.
- **Mai** dataset derivati da leak, scraping o dati personali raccolti senza base giuridica (per esempio i tanti dataset derivati dal leak di Facebook del 2021).

### Rilasci

Dopo una rigenerazione, il manutentore fa il commit della nuova `data/`, aggiunge una riga nel [CHANGELOG.md](CHANGELOG.md) e crea il tag di una nuova versione. Gli aggiornamenti dei dati sono versioni patch; un cambio del formato TSV sarebbe una nuova major di entrambi i pacchetti.

### Licenza

Contribuendo accetti che il tuo contributo sia distribuito con la licenza di questo pacchetto ([CC BY 4.0](LICENSE) per la raccolta), nel rispetto delle condizioni delle fonti originali.
