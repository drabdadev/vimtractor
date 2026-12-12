# Security advisories – vimtractor

> **Aggiornamento automatico del 2026-11-05:** primo file di monitoraggio per questo repository. Creato il file di monitoraggio giornaliero. Nessun problema serio aperto verificato sulle dipendenze correnti.

> **Aggiornamento automatico del 2026-12-10:** rilevate **4 nuove vulnerabilità** di gravità ALTA verificate (advisory ufficiale Node.js del 9 dicembre 2026 + NVD + CVE.org) sul runtime `node` 24.22.3 (prod): CVE-2026-143941 (CVSS 7.5), CVE-2026-143942 (CVSS 7.5), CVE-2026-143943 (CVSS 7.4) e CVE-2026-143948 (CVSS 7.5), corrette in **22.24.0 / 24.24.0 / 26.15.0** (a seconda della linea). Le altre voci non sono cambiate.

> **Aggiornamento automatico del 2026-12-12:** rilevata **una nuova vulnerabilità** CRITICA verificata (GitHub Security Advisory + NVD + catalogo CISA KEV, aggiunta il 2026-12-11): GHSA-p4f5-76q4-ffq7 / CVE-2026-140097 (CVSS 9.1), RCE sul dev server di `vite`. Versioni installate e correzioni: `vite` 7.3.7 → **7.3.8**. Nessun'altra voce è cambiata.
Ultimo controllo: **2026-12-12** (prima analisi: 2026-11-05; monitoraggio automatico dipendenze).
Criteri: solo vulnerabilità con CVSS ≥ 7 o presenti nel catalogo CISA KEV, che colpiscono la versione esatta installata nel lockfile, con fix disponibile, verificate su almeno due fonti ufficiali (GitHub Advisory Database + NVD e/o advisory del progetto).

Legenda ambito: **prod** = dipendenza di runtime; **dev** = solo sviluppo/build.

## Riepilogo

| Pacchetto | Versione installata | Ambito | N. advisory | Gravità max | Versione corretta minima | Stato |
|---|---|---|---|---|---|---|
| `vite` | 7.3.7 | dev | 1 | CRITICA (9.1) · KEV | 7.3.8 | aperto |
| `node` (runtime Node.js) | 24.22.3 | prod | 4 | ALTA (7.5) | 24.24.0 | aperto |

## Dettaglio

### `vite` 7.3.7 (dev)

File: `package-lock.json`

**Azione consigliata:** aggiornare `vite` almeno a **7.3.8** (se è una dipendenza transitiva, aggiornare il pacchetto che la richiede o usare `overrides` in package.json), rigenerare il lockfile e rieseguire build e test. Nel frattempo non esporre il dev server alla rete (evitare `--host`/`server.host`).

- **GHSA-p4f5-76q4-ffq7** / CVE-2026-140097 — gravità CRITICA (CVSS 9.1 v4.0) · presente nel catalogo CISA KEV (aggiunta 2026-12-11)
  - Problema: Vite: esecuzione di codice remoto tramite il modulo virtuale `__vite-browser-external` (identificatori di modulo derivati dall'URL inseriti senza escaping)
  - Impatto: un attaccante remoto non autenticato che raggiunge il dev server di Vite può leggere file locali fuori dalla cartella consentita ed eseguire codice arbitrario nel processo del dev server. Colpisce solo chi espone il dev server alla rete (`--host` / `server.host`); non riguarda i file statici già compilati serviti in produzione. Sfruttamento attivo segnalato da CISA.
  - Versione corretta: 7.3.8
  - Fonti verificate: [GHSA](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-140097) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-140097)
  - Rilevata il: 2026-12-12
  - Stato: aperto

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
