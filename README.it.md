# pierdolabs/codice-fiscale-names

[English](README.md) · **Italiano**

Pacchetto di **soli dati** per [`pierdolabs/codice-fiscale`](https://packagist.org/packages/pierdolabs/codice-fiscale): contiene il dizionario di nomi e cognomi con le loro frequenze, per paese e per provincia italiana. La libreria lo usa in `CodiceFiscale::suggestNames()` per proporre i nomi e cognomi più probabili dato un codice fiscale.

Il dizionario sta in un pacchetto separato perché pesa circa 24 MB. Chi usa la libreria solo per generare, validare o decodificare non deve scaricarlo.

```bash
composer require pierdolabs/codice-fiscale pierdolabs/codice-fiscale-names
```

Non c'è nulla da configurare: la libreria trova il pacchetto da sola. Per usare una copia dei dati in un'altra cartella: `PierdoLabs\CodiceFiscale\Names::setDataDir('/percorso/data')`.

## Contenuto

`data/` contiene un file TSV per ogni ambito:

| File | Ambito |
|---|---|
| `WLD.tsv` | mondo, solo Wikidata |
| `<ISO3>.tsv` | un paese (`ITA`, `FRA`, `ESP`, …, anche stati cessati come `SUN`, `YUG`) |
| `IT-<sigla>.tsv` | una provincia italiana (`IT-RM`, `IT-MT`, …), per comune di nascita |

Ogni riga corrisponde a una tripletta del codice fiscale, con i nomi in ordine di frequenza:

```
G<tripletta>\t<nome>|<wd_m>|<wd_f>|<off_m>|<off_f>;<nome>|...     nomi propri
S<tripletta>\t<cognome>|<wd>|<off>;<cognome>|...                 cognomi
```

- `wd`: numero di persone su Wikidata. Nei file dei paesi conta la cittadinanza, in quelli delle province il comune di nascita.
- `off`: conteggi delle statistiche ufficiali, sommati su tutti gli anni disponibili. Possono essere nati o residenti, secondo la fonte.
- Le grafie che per il codice fiscale si equivalgono sono già unite: `Mariagrazia` è contato come `Maria Grazia`.

Il formato è pensato per essere letto da qualunque linguaggio. L'algoritmo di punteggio è descritto nel [README della libreria](https://github.com/PierdoLabs/codice-fiscale/blob/main/README.it.md#nomi-e-cognomi-più-probabili-suggestnames), sezione "Nomi e cognomi più probabili".

## Aggiornamento

I file si rigenerano dalla libreria principale con `composer build-names`, che scrive in `../codice-fiscale-names/data` (oppure nella cartella indicata da `CF_NAMES_DIR`). Poi in questo pacchetto si pubblica una nuova versione con un tag.

## Licenze e attribuzioni

Il dizionario è un'opera derivata da più fonti, ognuna con la sua licenza. Chi riusa questi dati deve citarle tutte e mantenere la [nota](NOTICE.md). La raccolta è distribuita con licenza [CC BY 4.0](LICENSE).

| Fonte | Paese | Licenza / attribuzione |
|---|---|---|
| Wikidata (tramite QLever) | tutti | CC0 |
| ISTAT, Contanomi | Italia | CC BY 4.0, © ISTAT |
| Open data comunali (Vittorio Veneto, Unione Valle Savio, Bergamo, Brescia, Matera, Lecce e 60 comuni della piattaforma Maggioli) | Italia | CC0 / CC BY 4.0, © rispettivi Comuni |
| INSEE, Fichier des prénoms | Francia | Licence Ouverte 2.0, "Source : Insee" |
| INE, nombres de la población | Spagna | "Fuente: INE (www.ine.es)" |
| Statbel | Belgio | CC BY 4.0, "Source: Statbel" |
| UST/BFS, STATPOP | Svizzera | "Fonte: UST – STATPOP" |
| SSB | Norvegia | CC BY 4.0, Statistics Norway |
| SCB | Svezia | CC BY 4.0, Statistics Sweden |
| ONS | Inghilterra e Galles | Open Government Licence v3.0, "Source: Office for National Statistics" |
| Statistik Austria | Austria | condizioni d'uso di Statistik Austria (uso libero, anche commerciale, citando la fonte): "Fonte: STATISTIK AUSTRIA; dati elaborati" |
| UCI Gender by Name (DOI 10.24432/C55G7X) | USA, Canada, Australia | CC BY 4.0 |

Nessun dato proviene da leak o da scraping di social network.

## Contribuire

Leggi la [guida per contribuire](CONTRIBUTING.md) e il [codice di comportamento](CODE_OF_CONDUCT.md). Per segnalare un nome mancante o sbagliato apri una [issue](https://github.com/PierdoLabs/codice-fiscale-names/issues/new/choose); per le domande usa le [Discussions](https://github.com/orgs/PierdoLabs/discussions). Le modifiche di ogni versione sono nel [CHANGELOG](CHANGELOG.md).
