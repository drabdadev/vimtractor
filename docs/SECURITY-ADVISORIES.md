# Security advisories – vimtractor

> **Aggiornamento automatico del 2026-11-05:** primo file di monitoraggio per questo repository. Creato il file di monitoraggio giornaliero. Nessun problema serio aperto verificato sulle dipendenze correnti.

> **Aggiornamento automatico del 2026-12-10:** rilevate **4 nuove vulnerabilità** di gravità ALTA verificate (advisory ufficiale Node.js del 9 dicembre 2026 + NVD + CVE.org) sul runtime `node` 24.22.3 (prod): CVE-2026-143941 (CVSS 7.5), CVE-2026-143942 (CVSS 7.5), CVE-2026-143943 (CVSS 7.4) e CVE-2026-143948 (CVSS 7.5), corrette in **22.24.0 / 24.24.0 / 26.15.0** (a seconda della linea). Le altre voci non sono cambiate.

Ultimo controllo: **2026-12-11** (prima analisi: 2026-11-05; monitoraggio automatico dipendenze).
Criteri: solo vulnerabilità con CVSS ≥ 7 o presenti nel catalogo CISA KEV, che colpiscono la versione esatta installata nel lockfile, con fix disponibile, verificate su almeno due fonti ufficiali (GitHub Advisory Database + NVD e/o advisory del progetto).

Legenda ambito: **prod** = dipendenza di runtime; **dev** = solo sviluppo/build.

## Riepilogo

| Pacchetto | Versione installata | Ambito | N. advisory | Gravità max | Versione corretta minima | Stato |
|---|---|---|---|---|---|---|
| `node` (runtime Node.js) | 24.22.3 | prod | 4 | ALTA (7.5) | 24.24.0 | aperto |

## Dettaglio

### `node` (runtime Node.js) 24.22.3 (prod)

File: `Dockerfile` (`FROM node:24.22.3-alpine`, fasi builder e production)

**Azione consigliata:** aggiornare il tag/versione Node.js a **24.24.0 o successiva** nei file indicati (per i `Dockerfile` aggiornare tag ed eventuale digest), ricostruire e ridistribuire le immagini e rieseguire build e test. Il rischio concreto dipende dalle funzioni usate (HTTP/2 `respondWithFD()`, TLS con certificati client, client verso IPv6 letterali, parsing di chiavi PEM non attendibili). Il rilascio di sicurezza Node.js del 2026-12-09 corregge anche 13 vulnerabilità di gravità media e 1 bassa.

- **CVE-2026-143941** — gravità ALTA (CVSS 7.5, NVD)
  - Problema: HTTP/2: use-after-free di una lettura file in corso quando uno stream `respondWithFD()` viene resettato (crash remoto)
  - Impatto: Denial of Service: un client HTTP/2 remoto e non autenticato può far andare in crash (segmentation fault) un server Node.js che risponde con `stream.respondWithFD()`, resettando lo stream mentre la lettura del file è ancora in corso. Riguarda solo le applicazioni che usano HTTP/2 con `respondWithFD()`.
  - Versione corretta: 24.24.0 (linea 24.x)
  - Fonti verificate: [Node.js](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143941) · [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-143941)
  - Rilevata il: 2026-12-10
  - Stato: aperto

- **CVE-2026-143942** — gravità ALTA (CVSS 7.5, NVD)
  - Problema: TLS: dopo una rinegoziazione con un altro certificato client `authorized` resta `true` anche se il certificato non è attendibile
  - Impatto: Impersonificazione: su un server TLS configurato con `requestCert`, `ca` e `rejectUnauthorized: false` che si fida di `socket.authorized`, un client già autenticato può rinegoziare presentando il certificato di un'altra identità emesso da una CA non attendibile ed essere comunque riconosciuto come autorizzato. Riguarda solo i server che terminano TLS in Node.js con autenticazione a certificato client.
  - Versione corretta: 24.24.0 (linea 24.x)
  - Fonti verificate: [Node.js](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143942) · [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-143942)
  - Rilevata il: 2026-12-10
  - Stato: aperto

- **CVE-2026-143943** — gravità ALTA (CVSS 7.4, NVD)
  - Problema: Correzione incompleta di CVE-2026-106072: un IPv6 tra parentesi quadre salta il controllo degli IP SAN, quindi un certificato con solo nome DNS autentica un endpoint IPv6
  - Impatto: Intercettazione del traffico: un attaccante in grado di presentare un certificato con solo nome DNS (tipicamente emesso da una CA privata o interna) può impersonare un server raggiunto tramite un indirizzo IPv6 tra parentesi quadre (es. `[::1]`) con `https.request()` o `tls.connect()` e leggere o modificare il traffico. Riguarda i client Node.js che si collegano a indirizzi IPv6 letterali.
  - Versione corretta: 24.24.0 (linea 24.x)
  - Fonti verificate: [Node.js](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143943) · [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-143943)
  - Rilevata il: 2026-12-10
  - Stato: aperto

- **CVE-2026-143948** — gravità ALTA (CVSS 7.5, NVD)
  - Problema: crypto: una chiave pubblica PEM con intestazioni Proc-Type/DEK-Info fa leggere a OpenSSL una passphrase da stdin/TTY e blocca l'event loop
  - Impatto: Denial of Service: se l'applicazione passa chiavi PEM non attendibili a `crypto.createPublicKey()`, `crypto.verify()`, `publicEncrypt()` e simili, una singola richiesta con una chiave appositamente costruita blocca l'intero processo. Riguarda solo le applicazioni che analizzano chiavi pubbliche fornite dall'esterno.
  - Versione corretta: 24.24.0 (linea 24.x)
  - Fonti verificate: [Node.js](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-143948) · [CVE.org](https://www.cve.org/CVERecord?id=CVE-2026-143948)
  - Rilevata il: 2026-12-10
  - Stato: aperto
