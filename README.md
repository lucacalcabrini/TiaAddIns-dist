# TiaAddIns-dist

Repository di distribuzione: contiene **solo i binari** di CTF ProDiag Setup, lo
strumento che configura ProDiag nei progetti TIA Portal. I sorgenti stanno in una
repository privata separata.

Serve all'aggiornamento automatico: l'applicazione installata interroga le release
di questa repository e, se ne trova una più recente, la scarica e si riavvia.

## Contenuto delle release

| File | Cosa è |
|---|---|
| `CtfProDiag.App-<versione>.zip` | applicazione desktop, da usare sulla macchina dove gira TIA Portal |
| `CtfProDiag.App-<versione>.zip.sig` | firma dello zip: l'applicazione la controlla prima di aggiornarsi |

Dalla 0.11.2 la release contiene **solo lo zip** (e dalla 0.15.0 la sua firma). Il vecchio add-in
`CtfProDiag-V21.addin` non viene più pubblicato: serviva a lanciare
l'applicazione dal menu di TIA, ma dalla 0.10.0 l'applicazione trova da sola le
sessioni di TIA aperte e fa scegliere su quale lavorare. Chi ha già l'add-in
installato può tenerlo, continua a funzionare.

Le release precedenti alla 0.15.0 sono state ritirate: si parte da quella.

## Installazione

Scarica lo zip ed estrailo in una cartella qualsiasi, dove vuoi. Avvia
`CtfProDiag.App.exe`.

L'applicazione è **portatile**: tutto quello che legge e scrive sta sotto la
cartella da cui viene lanciata.

```
CtfProDiag\
   CtfProDiag.App.exe   manuale.html   settings.json
   Standard\    i riferimenti da applicare ai progetti (.dat e .json)
   Progetti\    una cartella per progetto, con le fotografie prima e dopo
   Log\
```

Sposti la cartella dove vuoi e non perdi niente. Non serve installare altro: le
librerie Openness vengono trovate da sole nella TIA Portal già presente sulla
macchina.

Dalla 0.11.4 il contenuto di `Standard\` **non va procurato**: al primo avvio
l'applicazione ci scrive da sola i riferimenti dello standard CTF, e le pagine
funzionano subito. Se il tuo standard è diverso, sostituisci il file in
`Standard\` con il tuo: un riferimento che c'è già non viene mai toccato, né al
riavvio né agli aggiornamenti. Per tornare a quello di serie si cancella il file
e si riavvia.

Il manuale utente è dentro lo zip e si apre anche dal menu **? → Manuale utente**.

## Aggiornamento

All'avvio l'applicazione controlla le release di questa repository e, se ce n'è
una più recente, propone il passaggio. L'aggiornamento sovrascrive i file del
programma e **non tocca** le tue cartelle `Standard\`, `Progetti\` e `Log\`.

Dalla 0.15.0 ogni zip è **firmato**. Prima di toccare qualunque file,
l'applicazione controlla che la firma (`.sig`) corrisponda a quello zip e a quel
numero di versione, e che il download venga da questa repository. Se il controllo
non passa, non installa niente, cancella quello che ha scaricato e resta com'era.
Una versione senza firma non viene nemmeno proposta. Chi ha una versione
precedente alla 0.15.0 arriva alla 0.15.0 senza controllo, perché quelle versioni
non lo sapevano fare. Da lì in poi ogni aggiornamento è controllato.

## Requisiti

- TIA Portal installato sulla stessa macchina dell'applicazione
- utente Windows appartenente al gruppo **Siemens TIA Openness**
- .NET Framework 4.8
