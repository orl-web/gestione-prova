# Gestione — versione di prova

Programma per Windows per tenere in ordine case, affitti (brevi e lunghi), carte, scadenze e conti di famiglia.
Questa pagina contiene **solo il programma da installare**, non il codice.

## Scarica

| Il tuo computer | Scarica |
|---|---|
| **Windows** | 👉 [Gestione-setup.exe](https://github.com/orl-web/gestione-prova/releases/latest/download/Gestione-setup.exe) |
| **Linux Mint, Zorin OS, Ubuntu, Debian** | 👉 [Gestione-linux.deb](https://github.com/orl-web/gestione-prova/releases/latest/download/Gestione-linux.deb) |
| **Fedora** | 👉 [Gestione-linux.rpm](https://github.com/orl-web/gestione-prova/releases/latest/download/Gestione-linux.rpm) |
| Altri Linux | [Gestione-linux.AppImage](https://github.com/orl-web/gestione-prova/releases/latest/download/Gestione-linux.AppImage) |

(Tutte le versioni: [pagina delle versioni](https://github.com/orl-web/gestione-prova/releases))

## Installare

**Windows**
1. Apri il file scaricato `Gestione-setup.exe`.
2. Windows può dire «PC protetto»: premi **«Ulteriori informazioni» → «Esegui comunque»**. Il programma non è ancora firmato.

**Linux Mint / Zorin / Ubuntu**: doppio clic su `Gestione-linux.deb` → «Installa pacchetto» (chiede la tua password).
Da terminale: `sudo apt install ./Gestione-linux.deb`

**Fedora**: doppio clic su `Gestione-linux.rpm` → si apre «Software» → «Installa».
Da terminale: `sudo dnf install ./Gestione-linux.rpm`

**Altri Linux**: tasto destro su `Gestione-linux.AppImage` → Proprietà → Permessi → «Consenti l'esecuzione come programma», poi doppio clic.

Poi apri **Gestione** dal menu dei programmi. Alla prima apertura scegli una password e **scrivi su carta il codice di recupero**.

## E il NAS?

Sul NAS (OpenMediaVault, fnOS…) **non si installa niente**: basta una cartella condivisa da scegliere nella pagina «Sincronizza» di ogni computer, così tutti vedono gli stessi dati.
Per chi vuole sperimentare il servizio per il telefono c'è [gestione-nodo-linux-x86_64.tar.gz](https://github.com/orl-web/gestione-prova/releases/latest/download/gestione-nodo-linux-x86_64.tar.gz) (istruzioni nel file `LEGGIMI.md` dentro l'archivio; non ancora per dati veri).

I dati restano solo sul tuo computer, cifrati. Il programma non manda niente su internet.

## Le tre versioni

Dal tuo nome in alto (o dalla pagina Impostazioni) → **Versione dell'interfaccia**:

- **Semplice**: poche voci, affitti brevi e lunghi separati, la casa scelta in alto, il Fascicolo con tutte le carte di ogni casa.
- **Completa**: tutte le funzioni (calendario, ospiti, soldi, Una casa, famiglia…).
- **Originale**: il menu di prima.

Prova tutte e tre per qualche giorno e dì quale usi più volentieri.

## Cosa provare

1. **Metti dentro le carte**: una cartella intera di rogito, APE, regolamento, contratti. Controlla «dove va ogni carta».
2. **Fascicolo della casa**: per ogni casa, che cosa c'è e che cosa manca.
3. **Ritrova una carta**: 🔎 Cerca (Ctrl K), poi «Apri il file» o «Mostra nella cartella».
4. **Chiedi** (💬, Ctrl J): «dov'è il rogito di …?», «cosa devo fare oggi?».
5. **Una prenotazione** dall'inizio alla fine: date a parole, ospiti, ricevuta.
6. **Un contratto lungo** con deposito e fideiussione.

Prima prova con poche carte.

## Quando qualcosa non va, o hai un'idea

Premi **🐞 Segnala** in alto: copri con i riquadri neri quello che è privato, scrivi in due righe cosa è successo, «Invia».
La segnalazione viene salvata in `Documenti\Gestione segnalazioni`: mandala a chi ti ha passato il programma (WhatsApp o e-mail). Va benissimo anche un messaggio vocale.

## Cosa non c'è ancora

- Caricare foto direttamente dal telefono.
- Lettura automatica dei documenti d'identità dalla foto.
- Le regole di legge e fiscali mostrate sono **da verificare** con il commercialista.
