# TrackSET – aggiornamenti

<img src="assets/logo.svg" alt="TrackSET" width="360">

Questo repository contiene solo le **versioni pubblicate di TrackSET** (sezione [Releases](../../releases)). Il codice sorgente sta altrove.

## Installazione

Scarica dall'[ultima release](../../releases/latest) il file per il tuo sistema:

| Sistema | File |
|---|---|
| Windows 64 bit | `TrackSET-<versione>-windows-x64.exe` |
| macOS Apple Silicon | `TrackSET-<versione>-macos-arm64.dmg` |
| Linux 64 bit | `TrackSET-<versione>-linux-x64.tar.gz` |

Le app non sono firmate:

- **macOS**: trascina TrackSET in Applicazioni, poi al primo avvio tasto destro → Apri (oppure `xattr -dr com.apple.quarantine /Applications/TrackSET.app`).
- **Windows**: SmartScreen → Ulteriori informazioni → Esegui comunque. Tieni l'`.exe` in una cartella tua (Desktop, Documenti), non in Programmi, così può aggiornarsi da solo.
- **Linux**: estrai l'archivio e avvia `TrackSET/TrackSET`.

## Aggiornamenti

Basta installare una volta. A ogni avvio TrackSET controlla qui se c'è una versione nuova, la scarica, ne verifica l'impronta (`SHA256SUMS.txt`) e si riavvia aggiornato. Si può disattivare da Strumenti → Impostazioni → Aggiornamenti.
