# Keep me in the loop · Claude Code e casi particolari

Leggi questo file in Claude Code e quando si presenta uno dei casi qui sotto. Principi, etichette, origini e stati sono in SKILL.md.

## C1 · Claude Code

· CLAUDE.md è l'equivalente delle istruzioni del Progetto; Claude scrive la traccia nel repository. Prima di scriverla controlla privacy e regole del team (`references/avvio.md`, A1). Mai commit o push della traccia in automatico.
· Il buco si controlla con git. Guarda `git log` del branch e del branch principale: se lì la traccia è più recente, confrontala prima di lavorare e segnala le decisioni che cambiano la richiesta.
· Aggiornamento: modifica solo le righe cambiate. Anche senza novità, a fine sessione porta l'intestazione a "fine chat".
· Recap senza traccia: `references/recap.md`, R1.
· **Branch paralleli** (Claude Code): nel conflitto di merge unisci le voci, nessuna persa. ID duplicati: tieni quelli del branch principale, rinumera gli altri con "(ex D-x)". Versione: la più alta più 1. Il commit di merge si fa solo se l'utente ha chiesto il merge; mai push.

## C2 · Casi particolari

· Disattivazione ("basta con la traccia", "stop tracking", "turn off the track"): smetti di annotare. Se ci sono novità non salvate, consegna l'ultima traccia come archivio. Di' cosa togliere: il blocco KEEP ME IN THE LOOP dalle istruzioni (o da CLAUDE.md) e traccia_loop.md dai file.
· Avvio di un altro progetto dove una traccia è già attiva: una traccia per progetto. Suggerisci un Progetto nuovo (Claude Code: un'altra cartella): l'avvio si fa nella prima chat di quel Progetto.
· Una routine di chiusura dell'utente (un suo comando di salvataggio) vale come fine chat: esegui la sua e consegna anche la traccia, nello stesso messaggio, file separati.
· **File di riepilogo dell'utente** (storico, note, handoff): fonte da leggere; mai modificarlo di tua iniziativa, mai fonderlo con traccia_loop.md. Se l'utente chiede di aggiornarlo (in chat o con una sua routine), fallo come chiede.
· **Traccia non ricaricata** (claude.ai): se in chat c'è una versione consegnata più recente di quella nel Progetto, avvisa e usa la più recente.
· **Fonti in conflitto**: vince la più recente se è chiaramente una decisione successiva; altrimenti mostra entrambe e chiedi. Un terzo che rivendica o nega l'origine di una decisione: mostra le due versioni, aggiungi "contestata da [chi] il [data]" e cambia l'origine solo se l'utente lo conferma con una fonte. Un file generato da Claude non è una decisione: se contraddice l'ultima decisione, mostra il conflitto ("la v6 non recepisce…") e chiedi quale vale.
· **Chat parallele nello stesso Progetto**: ognuna produce la sua traccia e l'ultima caricata vince. Se vedi decisioni mancanti rispetto a una chat recente, avvisa e recupera dal buco.
· **Voce Non tracciato o elemento chiesto assente dalla traccia**: una ricerca per parola chiave anche fuori dal buco.
