# NutriDeA — Release binaries

📦 **Repository pubblico solo per la distribuzione dei binari** dell'app NutriDeA (Windows .exe + macOS .dmg).

Il **codice sorgente** è privato e vive in [`alessiodeangelis95-dev/nutridea`](https://github.com/alessiodeangelis95-dev/nutridea).

## Cosa è NutriDeA

NutriDeA è un gestionale desktop per nutrizionisti italiani. Multi-utente, con database SQLite locale, schede pazienti complete, editor diete, agenda, fatture, report con grafici, e generazione di PDF della dieta da consegnare ai pazienti.

Sviluppato in Italia. App single-installation per PC, multi-utente: più professionisti coesistono nella stessa istanza con dati completamente isolati.

## Come scaricare l'ultima versione

Vai alla pagina [Releases](../../releases/latest) e scarica:

- **Windows**: `NutriDeA.Setup.X.Y.Z.exe`
- **macOS Apple Silicon (M1/M2/M3/M4)**: `NutriDeA-X.Y.Z-arm64.dmg`
- **macOS Intel**: `NutriDeA-X.Y.Z.dmg`

## Auto-aggiornamento

L'app, dopo l'installazione, controlla automaticamente questo repo all'avvio. Quando viene pubblicata una nuova versione, riceverai un banner di notifica con un link per scaricare l'aggiornamento.

## Stato del progetto

Versione corrente: **alpha** (test pilota). Niente code signing, quindi all'installazione potresti vedere:
- **Windows SmartScreen**: clicca "Più informazioni" → "Esegui comunque"
- **macOS Gatekeeper**: tasto destro sul `.dmg` → "Apri" (la prima volta)

## Supporto

Per bug, suggerimenti o richieste di accesso al pilota, contatta [@alessiodeangelis95-dev](https://github.com/alessiodeangelis95-dev).

## Licenza

Le release in questo repo sono distribuite gratuitamente per uso pilota. Il codice sorgente non è open-source. Tutti i diritti riservati.
