# Osservatorio concorsi — dati aperti sui concorsi pubblici italiani

Il conteggio dei concorsi pubblici italiani tenuto da **[FaiCarriera](https://faicarriera.com/osservatorio-concorsi?utm_source=github&utm_medium=referral&utm_campaign=osservatorio)**: quanti bandi sono aperti, in quali regioni, in quali enti, per quali titoli di studio. Un dataset per periodo, in JSON e CSV, con licenza CC BY 4.0.

Questa è una copia dei file pubblicati su [faicarriera.com/osservatorio-concorsi](https://faicarriera.com/osservatorio-concorsi), che resta la fonte primaria: lì trovi le stesse tabelle in pagina, i numeri correnti e la nota di metodo completa.

## Periodi

| Periodo | Tipo | JSON | CSV | Pagina |
|---------|------|------|-----|--------|
| 2026-12 (numero zero) | fotografia al 31/12/2026 | in arrivo a inizio gennaio 2027 | | [osservatorio-concorsi/2026-12](https://faicarriera.com/osservatorio-concorsi/2026-12) |

Dopo il numero zero i periodi sono **trimestrali** (`2027-q1`, `2027-q2`…). Un periodo pubblicato non cambia più: chi lo cita ritrova sempre lo stesso numero.

## I file

- `dati/<periodo>.json` — lo snapshot del periodo, così com'è pubblicato sul sito. Contiene `periodo` (etichetta, tipo, date, `generato_il`), `fotografia` (i bandi aperti alla data di fine periodo) e, dal 2027, `flusso` (i bandi pubblicati nel periodo).
- `dati/<periodo>.csv` — la versione lunga dello stesso snapshot, una riga per voce, con le colonne:

| Colonna | Significato |
|---------|-------------|
| `periodo` | etichetta del periodo, `AAAA-MM` o `AAAA-qN` |
| `base` | `aperti` (fotografia) o `pubblicati` (flusso) |
| `blocco` | il gruppo di dati: regioni, enti, titoli di studio, materie, stipendio, totali… |
| `chiave` | identificativo stabile della voce |
| `etichetta` | nome leggibile della voce |
| `bandi`, `posti`, `quota` | per i blocchi a lista |
| `valore`, `unita` | per i blocchi scalari |

Le celle vuote indicano che il dato non si applica alla voce.

## Fonte e metodo

Bandi raccolti da [inPA](https://www.inpa.gov.it) e dalla Gazzetta Ufficiale, 4ª serie speciale «Concorsi ed esami», normalizzati e revisionati dalla redazione di FaiCarriera. Lo storico comincia il 25/11/2026.

Un bando che riguarda più regioni è contato intero in ognuna: la somma delle righe per regione supera il totale. Il numero da citare è `concorsi_aperti_al_cittadino` (concorsi, mobilità esclusa, aperti a chi non è già di ruolo). La nota di metodo completa, con i limiti di quello che contiamo, è sulla [pagina dell'Osservatorio](https://faicarriera.com/osservatorio-concorsi).

## Come citare

I dati si possono riprendere, anche per uso commerciale, citando la fonte con un link:

> Fonte: Osservatorio concorsi di FaiCarriera — https://faicarriera.com/osservatorio-concorsi

## Licenza

[Creative Commons Attribuzione 4.0 Internazionale (CC BY 4.0)](LICENSE).

## Avvertenza

FaiCarriera è un servizio privato e non è collegato ad alcuna pubblica amministrazione: non gestiamo i concorsi e non raccogliamo domande di partecipazione. Fa sempre fede il bando pubblicato dall'ente.
