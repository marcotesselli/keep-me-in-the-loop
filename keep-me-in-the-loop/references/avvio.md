# Keep me in the loop · Modalità AVVIO

Leggi questo file in modalità avvio o per compattare la traccia. Principi, etichette, origini e stati sono in SKILL.md.

Obiettivo: da questo momento ogni chat o sessione del progetto lascia traccia di requisiti, punti e decisioni.

## A1 · Raccogli il minimo, con una sola domanda

· Avvio subito dopo un recap: usa requisiti e decisioni appena ricostruiti e confermati, senza chiedere di nuovo. Vai ad A2.
· Se ci sono un brief, un documento o file del progetto (anche CLAUDE.md, README): leggili ed estrai tu obiettivo, per chi, scadenze e requisiti. Mostra l'elenco dei requisiti (una riga ciascuno) e chiedi "Confermi? Manca qualcosa?". Non chiedere ciò che è già scritto.
· Se non c'è nulla: chiedi in una domanda obiettivo, per chi, scadenza, requisiti e vincoli noti.
· Ciò che deduci tu (es. l'obiettivo in una frase) va marcato "(ricostruito)".
· Non insistere: i campi mancanti restano "da definire". I requisiti si aggiungono in qualsiasi momento.
· Claude Code, prima della domanda controlla:
  · privacy: `git remote -v`, README, regole in CLAUDE.md. Se il repository è pubblico o le regole vietano dati di clienti, la traccia non va nei commit: escludila con `.git/info/exclude` (o tienila fuori dal repository) e dillo;
  · regole di modifica di CLAUDE.md: se il team ne vieta la modifica diretta, l'ok dell'utente non basta. Metti il testo in CLAUDE.local.md (se previsto o già ignorato da git) e dai il testo per una PR.
  · Nella stessa domanda chiedi l'ok per il punto scelto (CLAUDE.md o CLAUDE.local.md) e per la posizione della traccia.

## A2 · Crea traccia_loop.md

Formato compatto: la traccia entra nel contesto di ogni chat, ogni parola costa.

```
# Traccia loop · [progetto]
Aggiornata: AAAA-MM-GG HH:MM · v[n] · avvio|intermedia|fine chat · [descrizione breve della chat o sessione]

## Progetto
· Obiettivo: … · Per chi: … · Scadenze: …

## Stato
· Fatto: …
· Aperto: …
· Prossimo passo: …

## Requisiti
· R-001 · AAAA-MM-GG · [testo] · requisito|vincolo|info · [origine] · [stato] · [fonte]

## Punti
· P-001 · AAAA-MM-GG · [argomento] · R-001 · aperto|chiuso|sospeso (motivo)
  Considerazioni: [1-2 righe; "(Claude)" se nota di Claude]

## Decisioni
· D-001 · AAAA-MM-GG · P-001 · [decisione]
  Perché: … · Origine: … · Requisito: soddisfa|modifica|contraddice R-00x · Stato: …
  Scartate: … · Fonte: …

## Da chiarire
· [requisito non verificabile, punto sospeso, perché mancante, elemento che manca]

## Registro
· AAAA-MM-GG · [chat o sessione] · P-001 · D-001, D-002

## Archivio
· [voci chiuse compresse: vedi compattazione]
```

Regole:
· Intestazione: la versione cresce di 1 a ogni consegna. Ora non nota: solo la data, la versione basta per l'ordine.
· Data non nota (decisione ricostruita senza fonte datata): "data non nota". Requisiti ricostruiti: data di registrazione e "(ricostruito)".
· Voce d'archivio che si riapre: torna completa nella sezione attiva; in archivio resta "riaperta il [data]".
· Incoerenze segnalate a inizio chat: correggile alla consegna successiva, se le fonti lo permettono. Registro: aggiungi righe, non riscrivere quelle vecchie.
· Non cancellare mai una voce: superata, modificata o contraddetta, resta con lo stato giusto.
· Un requisito emerso a metà lavoro ha la sua data: si vede cosa era chiesto all'inizio e cosa dopo.
· Le considerazioni si scrivono anche senza decisione: spesso sono il perché che si dimentica.
· Il perché con le parole dell'utente, quando le ha date.
· Una decisione confermata in un recap: origine invariata, aggiungi "confermata il [data]" nella fonte.
· Progetto già avviato: compila con quanto ricostruibile (chat corrente, ricerca chat, git), fonte marcata "(ricostruita)".
· Titolo della chat non noto: usa una descrizione breve.

## Compattazione

Quando: al momento di consegnare la traccia, se supera circa 2.500 parole. Dillo in una riga nello stesso messaggio, senza chiedere.

Passo 1, sempre:
· Punti chiusi → Archivio, una riga: `P-004 · 2026-10-05 · Programma pomeriggio · chiuso · D-007, D-008`. Se le considerazioni contengono un perché che non è già nelle decisioni, aggiungilo in mezza riga.
· Requisiti soddisfatti o abbandonati → Archivio, una riga: ID, data, testo, origine, stato.
· Decisioni superate e decisioni valide di punti chiusi → Archivio, una riga: `D-007 · 2026-10-05 · [cosa] · perché: … · origine: … · valida|superata da D-008`. Si tolgono alternative scartate e fonte dettagliata.
· Registro oltre 15 righe: accorpa le righe più vecchie per mese (`· 2026-10 · 12 chat · P-001…P-012`).

Passo 2, solo se ancora sopra soglia:
· Accorcia le considerazioni dei punti aperti a una riga.
· Accorpa in Archivio le decisioni dello stesso punto con lo stesso perché.

Mai togliere: ID, perché, origine, stati "contraddetto" e "da rivedere", voci di Da chiarire. Se dopo il passo 2 la traccia resta lunga, va bene così: dillo all'utente, la completezza vale più della soglia.

## A3 · Testo per le istruzioni del Progetto o per CLAUDE.md

Testo breve di proposito: viene letto a ogni messaggio. Non allungarlo. Va aggiunto sotto le istruzioni esistenti, non al loro posto. Traducilo nella lingua dell'utente. In Claude Code aggiungilo tu, solo con l'ok dell'utente, dove scelto in A1; sostituisci "Consegnami la traccia aggiornata" con "Aggiorna la traccia" e indica il percorso del file.

```
KEEP ME IN THE LOOP · traccia attiva in traccia_loop.md
· A inizio chat o sessione leggila; se è più vecchia dell'ultima chat, avvisami.
· Annota: requisiti e vincoli nuovi; punti trattati con le considerazioni; decisioni con perché, alternative, origine (io, terzi, tua proposta accettata senza discutere) e requisito collegato.
· Se una decisione contraddice un requisito, avvisami subito.
· Se accetto con un semplice "ok" una tua proposta di merito, chiedimi se aggiungere un perché.
· Consegnami la traccia aggiornata a fine chat, se scrivo "aggiorna la traccia" o con 5 decisioni non salvate. Non cancellare voci.
· Se mi perdo o scrivo "riportami nel loop", usa la skill keep-me-in-the-loop.
```

## A4 · Chiusura dell'avvio

Un solo messaggio, in quest'ordine:
1. Requisiti registrati (se appena confermati, solo le aggiunte).
2. Il testo A3 in blocco copiabile, con dove incollarlo.
3. Il ciclo in tre righe:
   · "Da ora annoto requisiti, punti e decisioni mentre lavoriamo."
   · claude.ai: "A fine chat ti do traccia_loop.md aggiornato: caricalo nel Progetto al posto del precedente, altrimenti la chat successiva non vedrà le ultime decisioni." Claude Code: "Aggiorno io traccia_loop.md nel repository."
   · "Quando ti perdi, scrivi 'riportami nel loop'."
4. La prima versione di traccia_loop.md (claude.ai: file da scaricare; Claude Code: scritta nella cartella principale del progetto o dove indica l'utente).
5. claude.ai, solo alla prima consegna: guida passo per passo, numerata.
   1. Apri le istruzioni del Progetto e incolla il testo sotto quelle esistenti, poi salva.
   2. Scarica traccia_loop.md da questo messaggio.
   3. Aggiungilo ai file del Progetto.
   4. A fine di ogni chat ti darò la versione aggiornata: elimina dal Progetto quella vecchia e carica la nuova. Il nome resta traccia_loop.md, così non si creano doppioni.
   Chiudi con: "Alla prossima chat controllo io che la traccia sia quella giusta."
