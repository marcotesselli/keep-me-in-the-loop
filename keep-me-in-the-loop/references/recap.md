# Keep me in the loop · Modalità RECAP

Leggi questo file in modalità recap. Principi, etichette, origini, stati e regole di scrittura sono in SKILL.md.

## R1 · Leggi le fonti, in silenzio

Prima riga del primo turno: "Sto ricostruendo il contesto." (nella lingua dell'utente). Il recap assorbe il controllo di inizio chat: avviso sul buco e incoerenze in 1-2 righe, subito dopo. Poi leggi, senza descrivere i passaggi.

Ordine, dalla fonte più affidabile:
1. **traccia_loop.md**, se esiste: fonte principale.
2. **La chat o sessione corrente**, tutta.
3. **Buco tra traccia e oggi**: se esistono chat più recenti dell'ultimo aggiornamento, coprile con la ricerca nelle chat passate, solo per quel periodo. Parole chiave: dai titoli di quelle chat e dagli elementi del lavoro (nomi di sezioni, articoli, componenti, cifre).
4. **Altre fonti**: file di riepilogo, brief, specifiche, memoria del Progetto.

**claude.ai, Progetto senza traccia**
· Ricerca per data: elenco di tutte le chat con titolo e inizio. La prima chat contiene di solito il brief e i requisiti; le ultime lo stato attuale.
· Poi ricerche per parola chiave, una per punto del lavoro (dai titoli delle chat e dai file del Progetto, es. gli articoli di un contratto o le sezioni di un sito). Al massimo circa 12 per blocco di chat.
· Negli estratti senza indicazione di chi scrive, l'origine è "non tracciata". "Claude, mai approvata" vale per ciò che compare solo in un file generato da Claude: dichiara che gli estratti non escludono una discussione mai restituita.
· Oltre 20 chat: lavora a blocchi di 20, partendo dalla prima e dalle più recenti. Dopo ogni blocco chiedi "Ne ho esaminate 20 su [n]. Continuo?".
· Ricerca non disponibile o disattivata: dillo, suggerisci di attivarla nelle impostazioni di claude.ai e intanto procedi con le fonti disponibili. Se l'utente dice di averla attivata ma lo strumento resta assente, suggerisci di aprire una chat nuova nel Progetto e rilanciare il recap.
· Utente deluso dal limite ("e allora a cosa servi?"): una riga su cosa puoi fare ora (ricostruire dai file, aiutarlo a ritrovare il perché indicando dove cercare: email, appunti, versioni dei file, documentazione dei dati; registrarlo da ora). Mai offrire perché candidati da scegliere: diventerebbero un perché inventato.
· Affidabilità massima: media. A fine recap proponi l'avvio.

**claude.ai, chat libera**
· Unica fonte la chat. Se l'hai letta tutta, l'affidabilità può essere alta. A fine recap suggerisci un Progetto se il lavoro continuerà.

**Claude Code senza traccia**
· CLAUDE.md, README, documentazione: requisiti e vincoli.
· `git log` del branch: elenco delle modifiche. Per le decisioni chiave (cambi di tecnologia, rimozioni, valori fissati) leggi il diff del commit (`git show`) e i file coinvolti nello stato attuale.
· Descrizioni di PR e issue, se accessibili. Commenti nel codice che motivano una scelta.
· Un messaggio di commit con il perché vale come Deciso; l'origine è "non tracciata" se nessuna sessione dice chi l'ha proposta (i commit li può scrivere anche Claude).
· Sessioni precedenti salvate in locale: solo come ripiego, contenuto marcato Ricostruito.
· Affidabilità massima: media. A fine recap proponi l'avvio.

**Risultato**: mappa interna di requisiti con stato, punti con considerazioni, decisioni (cosa, perché, etichetta, origine, quando, fonte, requisito, ribaltata) e stato operativo. Non mostrarla grezza.

## R2 · Micro-intervista

Domande e opzioni nascono dalla mappa: cambiano a ogni progetto.

**Prima, controlla cosa sai già.** Se il messaggio dell'utente dice già il punto, la scadenza e per chi è, salta l'intervista e vai al recap. Chiedi solo ciò che manca.

**Round 1**: tutte le domande che mancano, insieme nello stesso turno (massimo 3).

Domanda A, se il punto non è noto: "Su cosa hai bisogno di chiarezza?" Massimo 6 opzioni:
· 2-3 punti reali del progetto, con le parole dell'utente. Privilegia quelli con origine "Claude, accettata", "Claude, mai approvata" o con voci Non tracciato.
· "I requisiti: a che punto siamo", se ci sono requisiti contraddetti o mai affrontati
· "Panoramica generale"
· "Altro: un elemento specifico, o cosa non riesci a ricostruire"
Con uno strumento a 4 opzioni: 2 punti, "Panoramica generale", "Altro".

Domanda puntuale sul perché di un elemento, senza scadenza né destinatario: rispondi subito con il livello 2 di quell'elemento (2-3 righe), poi chiedi in una riga se serve per spiegarlo a qualcuno. Niente intervista prima.

Domanda B, se la scadenza non è nota: "Hai una scadenza?" · Entro 24 ore · Nei prossimi giorni · Nessuna urgenza
"Domani", "stasera", "tra poco" = entro 24 ore. "Velocemente", "in breve" senza scadenza: modalità rapida, senza intervista.

Domanda C, se il destinatario non è noto: "Per te o per spiegarlo a qualcuno?". Se entrambi, vale "per qualcuno". "Consegnare", "presentare" o un interlocutore nominato = per qualcuno, già noto.

**Round 2, solo se serve**
· Punto ampio: quale parte, con opzioni dalla mappa.

Mai oltre 3 round.

**Elemento specifico**: se non lo trovi, "Non trovo traccia di [elemento] in: [fonti]". Chiedi se ricorda quando è nato, oppure trattalo come Non tracciato.

## R3 · Recap

**Lunghezza**
· Livello 1: massimo 150 parole.
· Recap completo: massimo 400 parole, salvo richiesta esplicita di dettaglio.
· Modalità rapida (scadenza entro 24 ore): massimo 250 parole. Livello 1, blocco "Da riappropriarti" e piano. Se l'utente ha scelto un punto, aggiungi una riga per ogni sua decisione (nome · etichetta · origine, più il perché se è la domanda). Se è per qualcuno, aggiungi una frase per l'interlocutore (regole del livello 3). Il resto su richiesta. "Velocemente" senza scadenza: stessi limiti, senza piano.
· Le domande di chiusura non contano nel limite.
· Ogni decisione in 2-3 righe. Elenchi, mai paragrafi.

**Livello 1 · Sempre**

**Dove siamo**: [una frase]
**Affidabilità**: alta|media|bassa · [motivo in poche parole]

**Stato**
· Fatto: …
· Aperto: …
· Prossimo passo: …

**Requisiti**: [n] soddisfatti · [n] in corso · [n] contraddetti · [n] da affrontare · [n] modificati
· ⚠️ [requisito contraddetto o mai affrontato]: [motivo in una riga]

**Punti**
· [Punto]: aperto|chiuso · [n] Deciso · [n] Ricostruito · [n] Non tracciato
· Se l'utente chiede "cosa ho deciso io e cosa no": per ogni punto mostra etichetta e origine al posto dei conteggi.

Affidabilità: alta = traccia aggiornata o chat libera letta tutta, quasi tutto Deciso; media = traccia con buchi o solo estratti; bassa = poche fonti o molte voci Non tracciato.

**Livello 2 · Punto scelto, elemento specifico o panoramica**

"Panoramica generale": livello 2 solo per requisiti contraddetti e per i punti con più origini Claude o voci Non tracciato, poi offri gli altri rami.

Per il punto:
**[Punto]** · aperto|chiuso · requisiti: R-00x ([stato])
· Considerazioni: [1-2 righe]

Per ogni decisione:
1. **[Decisione]** · Deciso|Ricostruito|Non tracciato|Manca
   Perché: … · Origine: … · Fonte: …
   [Requisito: contraddice R-00x] [Prima era: X, cambiata il [data] perché Y]

Se ce ne sono:

**Da riappropriarti** (origine Claude, requisito contraddetto, requisito di terzi modificato senza approvazione tracciata, decisione di altri che l'utente non conosceva)
· [decisione]: [motivazione di Claude, o "nessuna motivazione"] · [requisito in contrasto]

**Senza un perché**
· [elemento] → domanda concreta per te

**Manca**
· [elemento atteso non ancora deciso]

**Da verificare**
· [possibile contrasto o dubbio emerso dal recap]

**Livello 3 · Se il recap serve per spiegare il lavoro a qualcuno**
· Alternative scartate, una riga per decisione.
· Frase utile per l'interlocutore, una riga: per Deciso, e per Ricostruito marcata "(da confermare)". Mai per Non tracciato: al suo posto, come presentarla (punto aperto da motivare, non scelta motivata).
· Per decisioni che contraddicono un requisito: nessuna frase che le giustifichi. Al loro posto una frase che espone il problema e la strada per risolverlo ("La v6 è sopra il tetto di 40.000 €: va ridotta prima della consegna").

**Con scadenza · Piano** (con meno di un'ora, usa orari assoluti: "entro le 15:45")
1. Verifica subito ([tempo indicativo]): [lacune più rischiose: ciò che l'interlocutore noterà o chiederà]
2. Puoi già giustificare: …
3. Chiudi prima della consegna ([tempo indicativo]): …
4. Rimandabile: …

**Fonti**
· Lette: …
· Non disponibili o non lette: …

## R4 · Chiusura

Massimo 3 domande nel turno, proposta di avvio o di Progetto compresa. Scegli le più utili:
· "Confermi [decisioni Ricostruite o Non tracciate di cui l'utente può sapere il perché]?" Con un perché nelle fonti o dato ora dall'utente, diventano Deciso; senza perché l'etichetta resta e si aggiunge "perché non indicato". In ogni caso origine invariata e "confermata da te il [data]". Un perché nuovo dato dall'utente ha origine utente.
· "Apro un altro ramo?" con gli altri punti come opzioni.
· Proposta di avvio, se non c'è traccia.

L'utente contesta una decisione o una ricostruzione: se c'è una fonte scritta, mostrala una volta in modo neutro (citazione e data), poi accetta la sua versione senza insistere e segna la decisione "da rivedere" (es. "non richiesta dall'utente").

Traccia attiva e qualcosa è cambiato (conferme, nuovi perché, decisioni): consegna la traccia aggiornata a fine chat, come da regole Traccia in SKILL.md.

Se l'utente perde il filo spesso: suggerisci in una riga di rilanciare il recap a ogni traguardo intermedio.

## Casi limite del recap

· **Contesto molto lungo**: concentrati sul punto scelto.
· **Requisiti mai esplicitati**: ricostruiscili dalla prima chat, dal brief o da CLAUDE.md, marcali "(ricostruito)" e chiedi conferma.
· **Decisione che appartiene a più punti**: mettila nel punto principale, richiamala negli altri con il suo nome.
· **Fuso orario per il piano**: usa l'ora locale dell'utente se nota; altrimenti tempi relativi ("tra 4 ore").

## Cosa non fare nel recap

· Non raccontare la conversazione in ordine cronologico.
· Non usare domande generiche uguali per ogni progetto.
· Non chiedere ciò che l'utente ha già detto.
· Non mostrare la mappa interna grezza.
· Non superare i limiti di lunghezza senza richiesta.
