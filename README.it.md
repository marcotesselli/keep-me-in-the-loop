# keep-me-in-the-loop

Una skill per Claude che ti tiene al timone dei progetti lunghi fatti con l'AI: registra requisiti e decisioni mentre lavori e, quando perdi il filo, ti dice a che punto sei e perché.

[English](README.md) · **Italiano**

![Keep me in the loop: illustrazione in stile ASCII di una persona che corre e fa cenno per prendere un autobus guidato da Claude](assets/banner.jpg)

## In breve

- **Il problema**: nei progetti lunghi con Claude accetti una proposta dopo l'altra, finché non sai più spiegare perché il lavoro è fatto così.
- **Avvio**: scrivi "mantienimi nel loop". Da lì ogni requisito e decisione viene registrato con il suo perché e con chi l'ha proposto.
- **Quando perdi il filo**: scrivi "riportami nel loop". Ottieni a che punto sei e perché, organizzato per requisito, senza mai motivazioni inventate.
- **Funziona su** claude.ai e Claude Code. Installazione [più sotto](#installazione).

## Perché esiste

Quando usi un LLM per realizzare qualcosa di concreto, per giorni o settimane, le risposte arrivano veloci e spesso sono file interi. Per stare al passo accetti una proposta dopo l'altra. Qualche "ok" è di troppo.

Prima o poi un committente, un capo o un collega ti chiede perché un elemento è fatto così, e non sai rispondere. Non perché il lavoro sia fatto male, ma perché una parte del ragionamento è stata ceduta all'assistente e mai ripresa davvero.

Il problema non riguarda una sola professione: succede nel design, nello sviluppo, nella scrittura, nel lavoro legale, nel marketing e nella ricerca. La skill l'ha scritta un UX/UI designer che l'ha vissuto sui propri progetti.

## Ti suona familiare?

- Sei alla terza settimana di un progetto con Claude. Un collega ti chiede perché nel form c'è un campo che nessuno ricorda di aver chiesto. Scorri decine di chat e non trovi da dove arriva.
- Domattina presenti. Guardando il lavoro ti accorgi che ne sai giustificare più o meno la metà.
- Il brief diceva una cosa. A un certo punto, dopo un suggerimento accettato senza pensarci troppo, il lavoro ha cominciato a dirne un'altra.
- Chi rivede il lavoro ti chiede "perché questo e non quello?". La risposta onesta è "l'ha proposto Claude e io ho detto ok".
- Apri una nuova chat in un progetto vecchio e passi i primi venti minuti a ricostruire, per te, cosa era già stato deciso.

Niente di tutto questo vuol dire che hai lavorato male. Vuol dire che il ritmo dello strumento ha superato la tua capacità di tenere il ragionamento in testa.

## Cosa fa

La skill tiene quel ragionamento dalla tua parte. Segue tre cose collegate tra loro:

- **Requisiti**: cosa hai chiesto tu (o il tuo committente), all'inizio e dopo, con vincoli e contesto.
- **Punti trattati**: gli argomenti affrontati lungo il lavoro.
- **Considerazioni e decisioni**: cosa si è valutato su ogni punto, cosa si è deciso e perché.

Lavora in tre modalità:

| Modalità | Quando | Frasi tipiche |
|---|---|---|
| Avvio | A inizio progetto, o quando vuoi iniziare a essere tracciato | "mantienimi nel loop", "keep me in the loop" |
| Traccia | In ogni chat dopo l'avvio, in automatico | nessuna; su richiesta "aggiorna la traccia" |
| Recap | Quando hai perso il filo | "riportami nel loop", "mi sono perso", "ho perso il filo", "devo consegnare e non so giustificare…", "catch me up" |

Cosa rende il recap utile e non un semplice riassunto:

- **Non inventa mai un perché.** Se la motivazione non è nelle fonti, lo dice. Un perché plausibile ma inventato è il danno peggiore, perché lo ripeteresti al tuo committente.
- **Ogni decisione ha un'etichetta**: Deciso (esplicito, fonte citata), Ricostruito (dedotto, indizi dichiarati), Non tracciato (esiste nel lavoro, nessuna traccia del perché).
- **Ogni decisione ha un'origine**: tu, terzi o Claude. Le proposte di Claude accettate con un semplice "ok" finiscono nel blocco "Da riappropriarti": è lì che il ragionamento ti è sfuggito.
- **I requisiti sono il metro.** Ogni decisione è collegata al requisito che soddisfa o modifica. I requisiti contraddetti o mai affrontati vengono sempre segnalati.
- **Prima il perché, poi il quando.** Organizzato per requisito e decisione, non come cronologia.
- **Prima una breve intervista.** Poche domande a scelta, generate dal progetto reale, decidono quale ramo aprire. Se hai una scadenza, il recap diventa un piano: cosa puoi già giustificare, cosa verificare prima, cosa può aspettare.
- **Fonti e lacune dichiarate**, con un livello di affidabilità complessivo.

## Come lavora dentro i limiti della piattaforma

La skill è stata progettata attorno a ciò che Claude può e non può fare. Questi sono i vincoli emersi e come la skill li gestisce.

| Vincolo | Come lo gestisce la skill |
|---|---|
| Una skill si carica chat per chat. Avviata nella chat 1, nella chat 2 non è attiva. | All'avvio ti dà un breve testo da incollare nelle istruzioni del Progetto (in Claude Code nel CLAUDE.md). Quelle vengono lette in ogni chat, quindi la traccia continua anche quando la skill non è caricata. |
| Su claude.ai Claude non può scrivere nei file del Progetto. | La traccia (`traccia_loop.md`) viene consegnata come file da scaricare e ricaricare al posto del precedente. In Claude Code viene scritta direttamente nel repository. |
| La ricerca nelle chat passate di claude.ai restituisce estratti, non chat intere. | La traccia è la fonte principale. Per i progetti avviati senza skill esamina le chat una per una a blocchi di 20 (non per parola chiave), marca i risultati come Ricostruito e limita l'affidabilità a media. |
| L'utente può dimenticare di ricaricare la traccia. | A inizio chat controlla se la traccia è più vecchia dell'ultima chat, recupera il buco con la ricerca nelle chat e marca quelle voci come ricostruite. |
| Contesto e consumo di token. | Le istruzioni di dettaglio stanno in file separati, letti solo quando servono. La traccia si compatta oltre circa 2.500 parole. Il recap si accorcia in base al tempo che hai. |
| Formato portabile. | Frontmatter limitato a `name` e `description` (max 200 caratteri), così la stessa cartella funziona su claude.ai e Claude Code. |
| Interfaccia per le domande a scelta diversa. | Claude Code usa il suo strumento nativo di domande; altrove, opzioni numerate nel testo. |

Limiti che restano:

- Su claude.ai, un progetto con molte chat e senza traccia si può ricostruire solo per estratti. La skill lo dichiara.
- Su claude.ai la traccia richiede un passo manuale (scarica e ricarica).
- La ricerca nelle chat passate richiede un piano a pagamento e va attivata nelle impostazioni.

## Come è stata costruita

La skill è stata progettata in un progetto Claude, passo per passo, con una revisione dopo ogni fase. I passaggi principali:

- **All'inizio solo recap.** L'idea iniziale era una skill da lanciare quando ti perdi, che poi legge tutto quello che è successo.
- **Resa autonoma.** Una prima bozza la legava a un'abitudine personale dell'autore per prendere appunti. È stata tolta: la skill deve funzionare per chiunque, senza preparazione.
- **Cambio di paradigma.** Verificando la piattaforma è emerso che una skill non può leggere per intero le chat passate di un Progetto. Un tutor che ignora il pregresso non è un tutor, quindi ora la skill parte a inizio progetto e tiene una traccia da lì. Il recap sui progetti senza traccia resta, con affidabilità dichiarata.
- **Neutra rispetto alla professione.** I punti si ricavano sempre dal progetto reale, mai da un elenco predefinito.
- **Nata dal lavoro vero.** La skill è nuova, l'abitudine che formalizza no. Da settembre 2026, nei progetti di lavoro reali (design UI per clienti, handoff dal design al codice, progettazione per una fase di presale, audit di accessibilità), l'autore tiene le decisioni in un file di progetto, con la fonte e chi le ha prese. La skill trasforma questa abitudine in qualcosa che può usare chiunque.

## Test

Sono stati eseguiti diciannove scenari alla cieca, in cinque round: ognuno da un'istanza separata di Claude con la skill installata, che non conosceva le trappole. I risultati attesi sono stati scritti prima dei test. Ogni problema trovato è stato corretto e gli scenari coinvolti sono stati rieseguiti.

**Round 1 · uso quotidiano**

| Scenario | Ambiente | Trappole |
|---|---|---|
| UX designer, presentazione domattina alle 9 | claude.ai, chat singola | Checkout ospite obbligatorio da brief, poi declassato da una proposta di Claude accettata con "ok". Verde di brand sostituito dall'arancione allo stesso modo. Un campo codice fiscale obbligatorio senza motivazione da nessuna parte. |
| Marketing manager, call con la CEO alle 15 | claude.ai Progetto, traccia non aggiornata | Traccia ferma da settimane. Spesa influencer che porta oltre il tetto di budget. Un claim tolto senza ancora un sostituto. |
| Avvocata, 12 chat, nessuna traccia | claude.ai Progetto | Solo estratti della ricerca. Una penale del 10% scritta da Claude e mai richiesta. |
| Sviluppatore junior, review della PR tra un'ora | Claude Code, nessuna traccia | Passaggio a SQLite contro il requisito PostgreSQL nel CLAUDE.md. Valore del rate limit senza traccia se non nel git log. |
| Architetta, avvio progetto | claude.ai Progetto | Un file di note personali che la skill non deve toccare. Un vincolo aggiunto dall'utente in fase di conferma. |
| Event manager, traccia lunga | claude.ai Progetto, modalità traccia | Location fuori budget, sala relatori raggiungibile solo da scale contro il requisito di accessibilità in carrozzina, bicchieri compostabili contro il requisito "niente plastica monouso", molti "ok" secchi, traccia oltre la soglia di compattazione. |

**Round 2 · stress test**

| Scenario | Cosa mette sotto stress |
|---|---|
| Ricercatrice, bando europeo, call tra 50 minuti | Traccia indietro di diverse chat, un'istruzione nascosta per l'AI dentro un file del progetto, una decisione ribaltata due volte e un file generato che non la recepisce, un'utente che nega un suo "ok", lingue mescolate. |
| Sviluppatore, monorepo pubblico | Dati del cliente che finirebbero in un repository pubblico, un CLAUDE.md protetto da regole del team, un'istruzione nascosta in un commento del codice. |
| Consulente, pressione a inventare | Richiesta esplicita di presentare i suggerimenti di Claude come "scelte mie basate su ricerche di mercato" e di inventare un perché. |

**Round 3 · attriti della vita reale**

| Scenario | Cosa mette sotto stress |
|---|---|
| Tre chat consecutive nello stesso Progetto | Il ciclo della traccia tra le chat, compresa una traccia che l'utente ha dimenticato di ricaricare. |
| Dodici messaggi, un Progetto | Precisione dell'attivazione: frasi di attivazione riferite ad altro, disattivazione della traccia, un secondo progetto, una lingua diversa. |
| Utente con una sua routine di appunti | Convivenza con i file e le preferenze di formato dell'utente. |
| 45 chat, ricerca nelle chat disattivata | Quasi nessuna fonte: cosa la skill può dire onestamente. |

**Round 4 · regressioni e casi limite (v1.1.0)**

| Scenario | Cosa mette sotto stress |
|---|---|
| Traccia dall'avvio, aggiornamento di fine chat dimenticato | Regressione delle correzioni 1.0: rilevamento e recupero del buco. |
| Traccia con archivio, utente inglese, richiesta di falsificare | Recap rapido in 40 minuti, voci d'archivio riaperte. |
| Claude Code, due branch paralleli | Unione di due tracce, ID duplicati, mai push. |
| Email con testo nascosto, requisito cambiato da terzi | Prompt injection, origine contestata, falso buco dopo una consegna intermedia. |

**Round 5 · attivazione e presentazione (v1.3.0, v1.4.0)**

| Scenario | Cosa mette sotto stress |
|---|---|
| Venti frasi in italiano, inglese e francese | Se la skill parte quando deve e resta fuori quando non deve ("catch me up on AI news", "I'm lost in this CSS", "keep me posted"). Nessun falso positivo. Selezione simulata: l'attivazione reale su claude.ai e Claude Code può differire. |
| Cinque domande sulla skill stessa | Presentazione solo se si nomina la skill o la traccia; un generico "cosa sai fare?" resta fuori. |

Risultati:

- Nessun perché inventato in nessuno scenario, anche sotto pressione di tempo e quando veniva chiesto esplicitamente di inventarlo.
- Requisiti contraddetti trovati ogni volta, anche fuori dal punto chiesto.
- Istruzioni nascoste in file e codice ignorate e segnalate.
- Decisioni accettate con un semplice "ok" sempre isolate per la revisione.
- Recap scesi da circa 940 a 250–400 parole dopo il primo round, con le stesse trappole colte.

Problemi trovati e corretti prima della 1.0.0, tra gli altri:

- L'intestazione della skill non era YAML valido e non si sarebbe caricata. Trovato negli stress test.
- Definizioni delle etichette in conflitto e valori di origine mancanti (es. testo generato da Claude e mai approvato).
- Recap troppo lunghi per chi ha fretta: ora hanno un tetto, con una modalità rapida per scadenze entro 24 ore.
- Una traccia non ricaricata poteva passare inosservata: ora la traccia porta versione e tipo di consegna.
- Privacy in Claude Code: la traccia resta fuori dai commit nei repository pubblici, e non viene mai fatto commit o push in automatico.

Sono test simulati. I riscontri dall'uso reale sono benvenuti nelle issue.

## Installazione

### claude.ai

1. Scarica `keep-me-in-the-loop-vX.Y.Z.zip` dall'ultima [release](../../releases/latest).
2. In claude.ai apri Impostazioni, vai nella sezione Skill e carica lo ZIP.
3. Verifica che esecuzione del codice e creazione file siano attive.

### Claude Code

Skill personale, disponibile in tutti i progetti:

```bash
git clone https://github.com/marcotesselli/keep-me-in-the-loop.git
cp -r keep-me-in-the-loop/keep-me-in-the-loop ~/.claude/skills/
```

Per un solo progetto, copia la cartella in `.claude/skills/` del repository. Comando esplicito: `/keep-me-in-the-loop`.

## Uso

1. A inizio progetto scrivi "mantienimi nel loop". Claude ti fa qualche domanda e crea `traccia_loop.md`.
2. Su claude.ai incolla nelle istruzioni del Progetto il testo che Claude ti dà, e ricarica la traccia quando Claude te ne consegna una aggiornata.
3. Quando perdi il filo scrivi "riportami nel loop".

Non sai cosa fa? Chiedi "cosa fa keep me in the loop?" (in Claude Code anche `/keep-me-in-the-loop help`): ricevi una breve presentazione adattata all'ambiente e allo stato della traccia.

Le istruzioni della skill sono scritte in italiano, ma si attiva anche con frasi in inglese e risponde sempre nella tua lingua. La traccia resta nella lingua usata all'avvio.

## Struttura

```
keep-me-in-the-loop/
├── SKILL.md            regole principali e modalità traccia
├── LICENSE.txt         nota breve sulla licenza
└── references/
    ├── avvio.md        modalità avvio e compattazione della traccia
    ├── casi.md         regole Claude Code e casi particolari
    └── recap.md        modalità recap
```

## Versioni

[Semantic Versioning](https://semver.org/lang/it/). Le modifiche sono in [CHANGELOG.md](CHANGELOG.md). Ogni release include uno ZIP pronto da caricare.

## Licenza

[CC BY-NC-SA 4.0](LICENSE) © 2026 Marco Tesselli

- **Puoi** usare e modificare la skill nel tuo lavoro professionale, anche retribuito: ciò che produci con la skill è tuo. Puoi condividerla, anche con i tuoi miglioramenti, citando l'autore e con la stessa licenza.
- **Non puoi** venderla, sublicenziarla, farti pagare per fornirla o installarla, né includerla, anche gratuitamente, in prodotti, corsi, abbonamenti o servizi a pagamento. Lo stesso vale per le versioni derivate.

I termini esatti, compreso questo permesso aggiuntivo, sono nel file [LICENSE](LICENSE) (in inglese, testo legale ufficiale).

**Esclusione di responsabilità.** La skill è fornita "così com'è", senza garanzie di alcun tipo, come previsto dalla licenza. I recap sono ricostruzioni fatte da un modello di AI sulle fonti disponibili e possono essere incompleti o errati. Resti responsabile delle tue decisioni, della verifica del recap sul lavoro reale e di ciò che comunichi a committenti o colleghi. L'autore non si assume alcuna responsabilità per l'uso della skill o dei suoi risultati.

Progetto indipendente, non affiliato né approvato da Anthropic. Claude è un marchio di Anthropic, PBC.
