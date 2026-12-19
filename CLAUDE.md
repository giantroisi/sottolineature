# Sottolineature — guida al progetto

Sito statico di citazioni da libri, verificate e curate a mano. Live su https://sottolineature.it (dominio registrato su Hostinger, DNS gestito lì con un record A verso Vercel `76.76.21.21`; resta raggiungibile anche su https://sottolineature.vercel.app). **Pubblico**, senza password — il gate d'accesso c'era in origine come deterrente e per un periodo di rifinitura del sito, poi rimosso il 2026-08-25 a lavoro concluso.

## Principi (non negoziabili)

1. **La correttezza prima di tutto.** Testo della citazione, autore, titolo, anno, contesto: ogni altro miglioramento (design, funzionalità, velocità) è secondario. Meglio scartare una citazione bella ma non verificabile che pubblicarla dubbia.
2. **L'esperienza deve funzionare per pubblici diversi** — giovani e adulti, studenti e insegnanti. Non ottimizzare solo per un tipo di visitatore (vedi le tre "interviste" a persone diverse più sotto).
3. **Si pubblica solo cio' che e' completo.** Una citazione, un'opera o un autore entrano nel sito quando hanno **tutto**: testo verificato, riferimenti, contesto, tema, raccolte, e le immagini — la copertina dell'opera e il ritratto dell'autore, con la loro licenza e il loro credito. La lista per intero, in ordine, e' la «lista di chiusura» del punto 8 di `CATALOGO.md`, e le regole sulle immagini stanno ai punti 8-bis (copertina) e 8-quater (ritratto). Se anche una sola voce non si riesce a chiudere, non si pubblica «in attesa di completare»: si scarta e si scrive il motivo in `LOG.md`. **L'unica eccezione e' l'immagine che non esiste** — un testo breve senza edizione propria, un autore senza foto libera su Commons: li' il vuoto e' la risposta giusta e va annotato, mentre una copertina di un'altra edizione o una foto di licenza ignota sono informazioni false su un sito che promette informazioni verificate.
4. **Ogni progresso, fatto o da fare, va tracciato.** Non fidarsi della sola memoria conversazionale: usare `LOG.md` per i lotti di citazioni e questo file per lo stato generale del progetto. Aggiornare la sezione Roadmap qui sotto ogni volta che si completa o si scopre qualcosa, senza aspettare che l'utente chieda "aggiornami".

## Come verificare una citazione

Le regole complete, scritte per i visitatori del sito, sono in `metodo.html` — questa è la versione operativa per chi lavora sul progetto.

**Fonti, in ordine di preferenza:**
1. Wikisource o l'edizione originale (testo di pubblico dominio o comunque reperibile integralmente)
2. Wikiquote, ma solo se riporta già un riferimento a capitolo/edizione — mai come unica fonte
3. Almeno due fonti indipendenti concordanti sul testo esatto (non due siti che si copiano a vicenda)

**Scartare sempre:**
- citazioni che esistono solo su siti aggregatori senza modo di risalire al testo pubblicato
- frasi attribuite al libro ma che appartengono solo al film/serie tratti da esso
- wording che cambia in modo sostanziale tra fonti senza modo di stabilire quale sia corretto
- citazioni il cui contesto (chi parla, quando) non è verificabile con la stessa fonte del testo

Ogni scarto va motivato in `LOG.md`, non semplicemente omesso.

**Copertine:** da Open Library (`covers.openlibrary.org`). Prima di accettare un `cover_i`: verificare che l'autore del risultato corrisponda (match sul cognome, non fidarsi del solo title-match), poi **guardare l'immagine** prima di pubblicarla — è già capitato che un cover_i "corretto" fosse in realtà una scansione di scheda di lettura scolastica o di pagina bibliografica. Se non si trova un'edizione affidabile, meglio nessuna copertina (la tile con le iniziali dell'autore si genera da sola via JS) che un'immagine sbagliata. Per le poesie senza edizione autonoma, la copertina di un'antologia dell'autore è un compromesso accettabile.

**Contesto:** da quando introdotto (Dante/Dostoevskij come prova), è lo standard per ogni nuova citazione. Regola di scrittura: **prima la storia in linguaggio semplice, poi il nome/riferimento** — mai dare per scontato che chi legge conosca già il libro. Quando rilevante, includere l'edizione o la traduzione a cui il testo fa riferimento.

**Ruolo degli strumenti:** la ricerca delle fonti si avvale di IA per velocizzare il lavoro — va detto apertamente, è scritto anche in `metodo.html`. Quello che non si delega mai è la verifica: ogni citazione è controllata contro le fonti prima di pubblicare.

## Convenzioni tecniche

- **Sito statico puro e rilascio via PR**: file gia' pronti serviti da Vercel. Ogni modifica passa da un ramo e da una pull request verso main; il controllo obbligatorio `SEO safety` deve passare prima del merge. Vercel produce preview sui rami e produzione dal solo main dopo il merge. Non usare push diretto a main, auto-merge o `vercel --prod` per aggirare la PR. Procedura e limiti in `PROTEZIONE-PR.md`; se le protezioni esterne non sono state effettivamente verificate, non dichiararle attive.
- **`data/citazioni.json` è la fonte di verità per le citazioni** (dal 2026-08-28, Fase 2 SEO): un array che preserva l'ordine di visualizzazione in home, un oggetto per citazione con `quote`, `author`, `title`, `year`, `context`, `cover`, `category`, `genre` (stringa vuota se assente), `added` (data `YYYY-MM-DD` o `null` se non ricostruibile con certezza). **Si edita quel file, mai `index.html` a mano.** Dopo ogni modifica (aggiunta/rimozione citazione, contesto, copertina, categoria, genere) **lanciare `python3 tools/build.py`**, che rigenera in ordine `index.html`, `citazioni/`, `temi/`, `generi/`, `autori/`, `assets/og/` e `sitemap.xml`. `index.html` è un file generato come gli altri: modificarlo a mano viene perso al giro successivo.
- **`templates/home_template.html`** è la parte fissa della home (header, filtri, script, footer) — qui si tocca markup/stile/comportamento che non dipende dalla singola citazione. Contiene i placeholder `{{CARDS}}`, `{{COUNT}}` e `{{COUNT_WORDS}}` (il numero in lettere nel paragrafo introduttivo, calcolato da `tools/generate_home.py::italian_number_words`), sostituiti a ogni build.
- **Il contesto (`card-context`) è pubblicato solo su `/citazioni/<slug>/`**, mai in home: la home mostra citazione, autore, titolo, anno e copertina ma non il contesto, per non competere con la pagina citazione sullo stesso testo (altrimenti Google vede due pagine con lo stesso contenuto e non sa quale preferire). Il contesto resta comunque nella fonte di verità (`data/citazioni.json`), da lì lo leggono sia `generate_quote_pages.py` (lo pubblica) sia `generate_home.py` (non lo pubblica).
- **Card**: `<article class="card" data-category="..." data-genre="...(opzionale, multi-valore separato da spazi)">`, contiene `card-quote`, `card-citation` (autore/titolo/anno), `card-hint` (il contesto non è più nel markup della home, vedi sopra). Il toggle "Sottolinea", il campo nota e il pulsante "Condividi" vengono iniettati via JS su ogni card, non sono nel markup statico.
- **Attenzione se si corregge il testo di una citazione già pubblicata** (refuso, wording impreciso rispetto alla fonte, ecc.): la chiave che congela lo slug in `tools/slugs.json` include le prime 6 parole della citazione (`quote_key()` in `generate_quote_pages.py`), quindi cambiare il testo cambia la chiave e genera uno slug **nuovo** al prossimo `build.py`, invece di riusare quello congelato — l'URL non deve cambiare per una correzione di refuso. Prima di correggere il testo: rinominare a mano in `slugs.json` la chiave vecchia con quella nuova (stesse prime 6 parole aggiornate), mantenendo il valore (slug) invariato — poi lanciare `build.py` e controllare che non compaiano pagine o immagini OG orfane nel rapporto finale. Scoperto e risolto durante la Fase 3 (lotto 1) su Boccaccio e Machiavelli.
- **Condividi**: genera un'immagine via canvas nel formato di `DEFAULT_SHARE_FORMAT` (oggi `post`, 1080×1350) e usa `navigator.share` con file quando supportato (apre il foglio di condivisione nativo, utile per storie/post Instagram), altrimenti scarica il PNG come fallback. Il formato `storia` (1080×1920) tiene margini verticali ampi perché Instagram sovrappone la propria interfaccia sopra e sotto.
- **Due trappole del canvas già incontrate**, da non ripetere: (1) `ctx.filter` non è affidabile su Safari — viene ignorato in silenzio; per ricolorare il logo si usa `globalCompositeOperation = 'source-in'`, che funziona ovunque. (2) `ctx.letterSpacing` aggiunge spazio anche **dopo** l'ultima lettera, quindi un testo centrato risulta spostato a sinistra di metà spaziatura: va compensato sommando `spacing/2` alla x.
- **Verificare le immagini generate misurando i pixel**, non a occhio: si estrae il blob intercettando `URL.createObjectURL`, poi si controllano dimensioni, colore di sfondo e centratura dei blocchi con PIL. Gli scarti di pochi pixel non si vedono ma si sommano.
- **Categorie** (mood, un solo valore, `data-category`): vita, amore, coraggio, liberta, tempo, solitudine, verita. Presentate esplicitamente come "un'atmosfera, non una classificazione" — non aggiungerne altre senza una ragione forte, il punto è restare poche e larghe.
- **Generi** (opzionali, multi-valore, `data-genre`, separati da spazio): fantasy, fantascienza, distopia, horror, saggistica. Regola per aggiungerne uno nuovo: **serve un numero sensato di titoli già presenti sul sito** (indicativamente 4+) prima di introdurre un filtro — altrimenti si scarta l'idea (vedi Giallo/Avventura, scartati per un solo titolo a testa).
- **Copertine mancanti**: gestite da un tile placeholder generato via JS (iniziali autore su colore derivato dal nome), non lasciare mai il buco vuoto.
- **Tema chiaro/scuro**: manuale via bottone in alto a sinistra, salvato in `localStorage['sottolineature-theme']`. Mai legarlo a `prefers-color-scheme` (richiesta esplicita passata, l'utente si era confuso quando cambiava da solo).
- **`localStorage` usato per**: `sottolineature-underlined` (array chiavi `autore|titolo`), `sottolineature-notes` (oggetto chiave→testo nota), `sottolineature-theme`.
- **Verifica prima di pubblicare**: server locale (`python3 -m http.server`) + Browser tool, controllare chiaro/scuro e mobile, poi commit + push + conferma deploy (`npx vercel ls sottolineature` o controllo diretto dell'URL). Il sito non ha più un gate d'accesso (rimosso il 2026-08-25), quindi non serve più sbloccarlo prima di testare.
- **`LOG.md`**: append-only, una riga per lotto (manuale o da routine), formato `- YYYY-MM-DD HH:MM UTC — added N quotes (total now T) — dettagli di cosa aggiunto/scartato e perché`.

## Roadmap

### Tema Verità · correzione dell’introduzione (2026-12-19)

Lotto locale da verificare prima di qualsiasi rilascio. L’introduzione del solo tema Verità elimina il vecchio conteggio e i riferimenti alla dimensione della raccolta. Il contatore generato resta a 151 citazioni.

Aggiornata: 2026-10-29.

### Verifica delle fonti — esperimento su due citazioni (2026-10-29)

Autorizzazione esplicita del proprietario nella chat di coordinamento, turno
01a1876f-5d83-7c93-a6f1-e10a417cee7d: procedere subito, senza attendere le 20:16,
con massimo due pagine e normale PR soltanto dopo tutti i gate. L'eccezione
riguarda l'attesa, non la verifica o il perimetro. Selezionate soltanto le
citazioni Una donna sul sacrificio materno e Le città invisibili su Zaira.
Usato il blocco fonti esistente, nessun generatore/template/componente/CSS nuovo.
Aleramo: trascrizione Gutenberg 47786, frontespizio Bemporad 1921, terza edizione,
parte terza capitolo XX, p. 252 nella numerazione trascritta; nessun ISBN moderno
attribuito al volume storico. Calvino: estratto digitale già registrato,
Le città e la memoria.3/Zaira, riscontro Treccani; Einaudi 1972 non presentata
come edizione consultata. Edizione e pagina possono variare, Amazon separato.

Karamazov e Mann non inclusi: nei tre record mancano URL, edizione e traduttore
della fonte. Recuperato il capitolo di Zosima, ma non la traduzione italiana;
per Mann Wikiquote rinvia all'Enciclopedia delle citazioni di Elena Spagnol,
Garzanti 2009, non alla traduzione Pocar dell'edizione commerciale. Nessun dato
Amazon trasferito alla fonte. Nessuna citazione o pagina nuova, nessun testo,
URL/title/meta/canonical/data/affiliazione/sitemap modificato.

Prova integrale isolata e baseline byte-identica: soltanto due HTML e i loro
riferimenti canonici cambiati, 1.314 HTML/1.312 URL invariati. Correlati di tutte
le 883 citazioni identici, impatto due URL, nessun file pubblico fuori perimetro.
Otto casi browser 390x844/1280x900, chiaro/scuro: zero errori console/overflow,
fonti e riferimento copiabile leggibili, due link commerciali per pagina intatti.
Stato: preparato e verificato localmente; PR, suite obbligatoria e pubblicazione
ancora da completare. Dopo Ready registrare qui e in LOG l'orario confermato;
48 ore di sola osservazione dal rilascio, pausa attiva se l'orario e' incerto.
Nessuna richiesta GSC/IndexNow o modifica a servizi/configurazioni.

### Protezione PR semplificata — integrata e pubblicata (2026-10-20; riverificata 2026-10-27)

La precedente dicitura «in verifica» descriveva la preparazione, non lo stato
attuale. PR [#2](https://github.com/giantroisi/sottolineature/pull/2) unita il
2026-10-20 alle 15:24:02 UTC nel commit pubblico
`4a6640c26ee1d1bdcddd149d0047c6eacdbd1430`, con parent `29010e3e` e
`10e7fa03bdda55f693ee02a0896fe28c579daff1`. Il tree
`dafb269a55212401d511d2e5c22c32a9943f0c3c` coincide con quello della PR
verificata: undici soli file tecnici/documentazione, nessun HTML, dato,
immagine, configurazione SEO o affiliazione modificati rispetto alla base.

Rilettura GitHub del 27 ottobre: main richiede PR aggiornata e check
`SEO safety` dell'App standard GitHub Actions 15368, anche agli amministratori;
force-push ed eliminazione disabilitati. Non sono richieste review aggiuntive
di un secondo gestore (conteggio zero): il merge resta esplicitamente autorizzato.
La [run positiva 39447002676](https://github.com/giantroisi/sottolineature/actions/runs/39447002676),
terminata il 20 ottobre alle 15:19:09 UTC, riporta `verified=true`,
due build e suite superate, zero errori/finding e nessun override.
La prova negativa [PR #1](https://github.com/giantroisi/sottolineature/pull/1),
run 39446099868, e' stata bloccata con `Invalid exact change manifest`
e chiusa senza merge. Sono prove storiche rilette, non nuove esecuzioni.

Vercel, riverificato in sola lettura: deployment Git
`dpl_Ao3UnuBmUMUGNg853iTncoyvqotu`, progetto
`prj_TWlTFfHb7FyDJVxHKMcJLAOWKOAe`, team
`team_5wnLmRfxPsCd8aEmcZUsfRKG`, ambiente production, READY sullo stesso
commit, alias `https://sottolineature.it`. Ready il 2026-10-20 alle
15:24:23.481 UTC; conferma Production success del bot GitHub alle 15:24:26 UTC.
Quest'ultimo orario e' la base prudenziale della pausa di 48 ore relativa
a quel rilascio: termine il 2026-10-22 alle 15:24:26 UTC
(17:24:26 Europe/Rome). Nessuna nuova pubblicazione in questo riallineamento;
un eventuale rilascio successivo richiede un nuovo calcolo.

Implementati e presenti nel commit: guard dalla base main, manifest esatto
HTML/sitemap, soglie 25 file/cinque HTML, invarianti date iniziali/slug,
doppia build isolata e suite; eccezione solo con commento proprietario
legato a SHA/digest/motivo. IndexNow soltanto manuale confermato dopo PR unita
e produzione riuscita, mai preview: nessun invio eseguito in questa verifica.
Limite in `PROTEZIONE-PR.md`: protezione pratica contro errori, non
certificazione crittografica indipendente; un amministratore puo' cambiare
regole o workflow. La proposta complessa locale non fa parte del rilascio.

Nessun passaggio tecnico di questo lotto risulta ancora da completare.
La sorgente autorevole recuperata e' quella indicata dalle routine; all'inizio
del riallineamento era pulita e identica a origin/main verificato via rete,
entrambi al commit pubblico sopra. Nessuna copia o fusione dalle altre cartelle.
**Prossimo passo:** approvazione del solo diff documentale CLAUDE.md/LOG.md
preparato il 27 ottobre, prima di qualsiasi commit/pubblicazione.
Finche' questo riallineamento e' aperto non iniziare altri lotti; lo stato
«in verifica» non va piu' attribuito alla protezione gia' pubblicata.
Nessun build rigenerante, modifica al sito, GSC, IndexNow, commit, push o deploy
eseguito per il riallineamento; nessuna autorizzazione implicita a nuovi lavori.

### Ultimo rilascio Amazon — pubblicato e verificato (2026-10-20)

Solo Dorian Gray e Norwegian Wood: sostituita la scheda Garzanti con
Mondadori 2019, ASIN 8804710217, curatela Nicholas Frankel e traduzione
Michele Piumini; dattiloscritto 1890 distinto dalle fonti delle citazioni.
Aggiunta mappatura Norwegian Wood, Einaudi 2013, ASIN 8806216465,
traduzione Giorgio Amitrano. Entrambe italiane cartacee Prime al controllo
odierno; due URL puliti verificati con Controllo Link ufficiale Amazon,
Tracking ID sottolineature-21 intatto. Soglia selettiva 134 -> 135 edizioni.
11 HTML generati: sette citazioni (sei Wilde, una Murakami), due autori,
opera Dorian e raccolta Bellezza che gia' la proponeva. Nessun URL nuovo:
Norwegian ha una citazione e nessuna pagina opera autonoma, per la regola
editoriale citazione=opera. Nessun altro prodotto o contenuto modificato.
Build su copia 1.314 HTML/1.312 URL, zero problemi link/JSON-LD e 90 test.
44 casi browser locali a 390x844/1280x900 chiaro/scuro, zero overflow o
errori console; CTA, rel, target e disclosure invariati. Confronto integrale:
solo blocchi commerciali, altri dati/fonti/HTML/datePublished/dateModified/
lastmod/metadati/immagini/sitemap e home/calendario byte-invariati.
Totali: 135 edizioni, 337 citazioni affiliate, 56 opere, 898 pulsanti.
Pubblicato commit 34a394cc51269ce6b650988cab2c00334ca3fb2a su main,
deploy dpl_5QSpzCrbZuvmVKczW97aH1N4VFaa Ready, build 19 s e alias canonico.
44 casi browser live superati, 26 risorse HTTPS byte-identiche e quattro
redirect www/Vercel 308 conservano percorso/query. Home 883, clic autore
e ritorno riusciti. Zero record errore restituiti nei cinque minuti letti,
drains non esaminati. Screenshot mobile live salvato. Registri conclusivi
locali nei due checkout, nessun secondo deploy o push del ramo sospeso.

### Fatto
- **Scheda Goliarda Sapienza pubblicata e verificata (2026-10-20).**
  Biografia locale da 56 a 86 parole trasferita selettivamente; titolo
  Il filo di mezzogiorno corretto sulla scheda dell'editore La nave di Teseo
  (la precedente bozza seguiva il refuso del DBI). Ritratto illustrato
  File:G.sapienza.jpg di HerB104, CC BY-SA 4.0, approvato dall'utente:
  raccolto da Commons con gli strumenti del progetto, restrizioni vuote,
  originale 506x600/48.510 byte verificato SHA-256, copia 380x450/17.266 byte
  ridimensionata senza ritagli; autore, fonte, licenza e modifica dichiarati.
  Nome nuovo goliarda-sapienza-ritratto-herb104.jpg, vecchio asset conservato.
  Opzioni didascalia/nota nei soli ritratti interessati e tre test aggiunti;
  suite pubblica 89/89, link/JSON-LD/sitemap senza errori. Build completa
  su copia isolata: 1.314 HTML/1.312 URL/2.023 immagini, immutati i conteggi.
  Solo HTML Sapienza (+283 byte) e URL della sua immagine nella sitemap
  cambiano; dati delle altre entita', metadati, URL, date e Amazon invariati.
  Quattro casi browser 390x844/1280x900 chiaro/scuro: ritratto e credito
  caricati, nessun overflow/errore; clic autore-citazione e ritorno riusciti.
  Nessun merge del ramo locale con 29 testi/profili sospesi. Pubblicato commit
  7f68603fdf0b9e1b260f12e3a9be4c0d255e10a5 su main, deploy
  dpl_62emtsEQjKt6m63x2eWqg86Zm1MM Ready, build 22 s, alias canonico confermato.
  Dopo Ready 29 risorse HTTPS byte-identiche, ritratto compreso; quattro
  redirect www/Vercel 308 con percorso/query. Quattro casi browser live
  superati, foto/credito/JSON-LD caricati, nessun overflow/errore console;
  home 883 e ricerca Sapienza 5 risultati, clic alla citazione riuscito.
  Log errore letti nei cinque minuti del rilascio: zero record restituiti,
  drains non esaminati. Registri finali locali, nessun secondo deploy.
- **Controlli SEO autorizzati e verificati prima del rilascio (2026-10-20).**
  Trasferito soltanto il validatore strutturale/sitemap con i suoi test dal ramo
  locale, adattato a un solo landmark principale (tag main o role="main"),
  senza migrazione dei template. Contratto in VALIDAZIONE.md. Suite 57 -> 86
  test, inclusi otto scenari image:loc e due casi main/role misti; fixture
  immagine mancante accettata prima e rifiutata dopo. Controllati 1.314 HTML,
  sette sitemap/1.312 URL/2.023 immagini: zero errori strutturali e JSON-LD;
  38 avvisi traduttori e 12 loci condivisi storici invariati. Build completa
  su copia temporanea, nessun output trasferito: solo la home della copia
  ricalcola la finestra giornaliera. Browser anteprima otto pagine, 32 casi
  a 390x844/1280x900 nei due temi, zero overflow/errori console; home 883,
  ricerca Merini 4, stato vuoto e reset. HTML, dati, immagini, sitemap,
  URL, date, redirect e Amazon pubblici intatti. Pubblicato commit 88526807:
  deploy dpl_H6VGwThKmVdSigqNBkowPCmZ7pns Ready, build 20 s, SHA/main e alias
  sottolineature.it confermati. Dopo Ready: 32 casi browser negli stessi
  formati/temi, zero overflow/errori; home 883; 23 risorse HTTPS byte-identiche
  al checkout e quattro redirect www/Vercel 308 con percorso/query preservati.
  Log errore negli ultimi cinque minuti: zero record restituiti; drains non
  esaminati. Registri finali locali soltanto, nessun secondo deploy.
  Sapienza esclusa: trovato un ritratto illustrato
  Commons, nessuna immagine sostituita o scheda autore pubblicata.
- **Lotto Alda Merini pubblicato e verificato (2026-10-19).**
  Riportata solo la biografia del commit locale 346e1cee: da 59 a 103 parole,
  dato sorgente e unico HTML autore (+274 byte), mantenendo il template pubblico.
  Ramo pubblico pulito e identico a origin/main 420dcee0 prima dell'intervento;
  pagina live byte-identica alla baseline prima della modifica. Nessun merge
  del ramo locale: Sapienza, lavori SEO e 29 citazioni/profili sospesi esclusi.
  Confronto normalizzato e dati JSON confermano ogni altra informazione,
  URL, metadato, data, sitemap, immagine e affiliazione invariata. Build su
  copia temporanea: 1.314 HTML/1.312 URL, zero problemi link/JSON-LD, 57 test;
  quattro casi browser a 390x844/1280x900 chiaro/scuro, nessun overflow/errore.
  Pubblicato il solo commit 6130d52f, deploy produzione
  dpl_6RT9LUo5BVC9Sh6dDGKLWpTh4UhL Ready (17 s di build), alias canonico;
  metadati Vercel confermano progetto e SHA esatti. Pagina e 22 contenuti
  protetti campione live byte-identici al commit: sette sitemap piu' indice,
  home, quattro citazioni Merini, Sapienza, pagine di servizio, script e foto.
  Altri quattro casi browser live nei due temi alle stesse dimensioni: zero
  overflow/errori console, canonical/H1/landmark/JSON-LD corretti. Collegamento
  autore-citazione funzionante, ricerca Merini 4, stato vuoto e reset 883;
  www e Vercel 308 con percorso/query preservati. Screenshot mobile live
  salvato; nessun Amazon attivato o modificato, nessun contenuto sospeso
  incluso. Registrazione finale locale senza secondo push/deploy.
  Lettura errori runtime 17:45:41–17:50:41 UTC: zero record restituiti;
  finestra 1h non disponibile sul piano, drains non esaminati.
- **Terzo lotto: altre 20 citazioni affiliate pubblicate (2026-10-12).**
  Sei edizioni italiane cartacee Prime oggi: Marco Aurelio/Colloqui (4),
  Agostino/Confessioni (4), Boccaccio/Decameron (3), Seneca/Lettere (3),
  Baudelaire/Fiori del male (3), Miller/Circe (3). URL confermati dal
  Controllo Link ufficiale Amazon; testi completi, niente adattamenti.
  Crediti commerciali e fonti delle citazioni restano separati; 128 edizioni
  precedenti e Tracking ID invariati. Ora 134 edizioni, 336 citazioni
  affiliate, 56 opere e 895 pulsanti. Solo 33 HTML rigenerati, contenuti,
  metadati, link editoriali, immagini, script, redirect e sitemap invariati.
  57 test, doppia build idempotente, zero errori link/JSON-LD; 132 casi
  browser a 390x844/1280x900 chiaro/scuro, zero overflow/errori console.
  Commit 92a8ce6b pubblicato, deploy dpl_A6X6FCXCXcxLmGEN3m3FpDjiVFi9
  Ready (24 s), alias canonico assegnato. 33 HTML live byte-identici e altri
  132 casi browser live superati; home conserva 883 schede anche al resize,
  sette sitemap/quattro pagine di servizio intatte e www 308 conserva query.
  Screenshot mobile salvato. Log runtime/drains non esaminati; 29 testi e
  profili sospesi esclusi. Prime verificato oggi, non garantito per il futuro.
- **Secondo lotto: altre 20 citazioni affiliate (2026-10-12).** Cinque nuove
  edizioni italiane cartacee Prime verificate oggi su Amazon e con il
  Controllo Link ufficiale: Orlando furioso (6 citazioni, ASIN 8817070513),
  Il Profeta (5, 8807882701), Il vecchio e il mare (3, 8804734450), Il giovane
  Holden (3, 8806218182), L'insostenibile leggerezza dell'essere (3, 8845906868).
  Scelti testi completi, non selezioni, riassunti o adattamenti; per Ariosto
  scartate due offerte non Prime. Prime e' una disponibilita' datata, non
  una promessa futura. Crediti commerciali separati dalle fonti originali:
  Brambilla, Pareschi e Colombo non sostituiscono i traduttori delle citazioni.
  Per Kundera seguito il credito Giuseppe Dierna dell'editore Adelphi, senza
  duplicare i nomi della byline Amazon. ISBN Ariosto/Gibran/Kundera riscontrati
  sui cataloghi degli editori; omessi i conteggi pagine Ariosto/Kundera per
  discordanza fra le schede. Prime 123 edizioni e Tracking ID invariati;
  totali 128 edizioni, 316 citazioni affiliate (prima 296), 50 opere affiliate
  e 842 pulsanti (prima 793). Rigenerati soltanto 30 HTML: 20 citazioni, tre
  opere, cinque autori e schede acquisto raccolte Fiori/Pace determinate dal
  selettore preesistente. Confronto integrale normalizzato: contenuti,
  fonti, link editoriali, metadati, canonical/OG/JSON-LD e immagini invariati;
  sitemap, script e redirect intatti. 55 test superati, due build complete
  identiche (1.314 HTML/1.312 URL, zero errori strutturali/JSON-LD); nessuna
  risorsa Amazon incorporata, prezzo, widget o nuovo script. Tutte le 30
  pagine in anteprima a 390x844/1280x900 chiaro/scuro: 120 casi superati,
  zero overflow/errori console, pulsanti almeno 44 px e footer invariato.
  Pubblicato selettivamente `bee5b4d9` su main, deploy produzione
  `dpl_FQPZKk97Jm5wKTyooUxENSkMXoWf` Ready (69 secondi di build), alias
  sottolineature.it assegnato. Tutti i 30 HTML live byte-identici; altre
  120 aperture nei due temi a 390x844/1280x900 senza overflow/errori console.
  Home 883 schede, anche dopo desktop-mobile senza reload. Sette sitemap,
  home e quattro pagine di servizio byte-identiche, 1.312 URL e 1.766 immagini
  social delle citazioni. www home/percorso interno 308 con query conservata.
  Screenshot mobile live salvato; log Vercel e drains non esaminati, verifiche
  HTTPS/browser dirette completate. Primo audit HTTPS bloccato dal DNS del
  sandbox: ripetuto con accesso rete autorizzato e TLS intatto, tutto superato.
  Ramo locale con 29 citazioni/profili sospesi preservato e fuori dal deploy.
- **Affiliazioni su altre 20 citazioni (2026-10-12).** Verificate quattro
  edizioni italiane cartacee con Prime e relativi URL tramite Controllo Link
  ufficiale Amazon: Jane Eyre (6 citazioni, ASIN 8807900777), Il fu Mattia
  Pascal (6, 8807900386), Diario di Anne Frank (4, 8806219286), Foglie d'erba
  (4, 880623000X). La disponibilita' Prime e' una verifica datata, non una
  promessa permanente. Per Whitman scartate la selezione Mondadori e la
  versione Newton 1856: non garantiscono i quattro componimenti, incluso
  O Capitano! Mio Capitano!; scelta Einaudi nella versione 1892. Fonti delle
  citazioni separate dalle edizioni commerciali e conservate integralmente.
  Prime 119 edizioni e Tracking ID invariati; ora 123 opere, 296 pagine
  citazione affiliate (prima 276) e 793 pulsanti (prima 745). Rigenerati solo
  30 HTML: 20 citazioni, quattro opere, quattro autori e le due schede di
  acquisto raccolte Morte/Natura determinate dal selettore gia' esistente.
  Nessun testo, fonte, metadato, canonical, JSON-LD, link editoriale, immagine,
  script o sitemap cambiato, confermato dal confronto normalizzato integrale.
  53 test superati e due build idempotenti: 1.314 HTML/1.312 URL, zero errori
  strutturali/JSON-LD e nessuna risorsa Amazon incorporata. Browser anteprima:
  tutte le 30 pagine a 390x844/1280x900 chiaro/scuro (120 casi), zero overflow
  ed errori console, pulsanti da almeno 44 px e dichiarazione nel footer.
  Pubblicato selettivamente `9f63eb38` su main, deploy produzione
  `dpl_6JkX7ZwTsVDPJ3sSUzQvXNLsWgYJ` Ready in 44 secondi, alias
  sottolineature.it assegnato. Tutti i 30 HTML live byte-identici al checkout;
  altre 120 aperture browser live nei due temi a 390x844/1280x900 superate,
  zero overflow/errori console. Home conserva 883 schede e larghezza corretta
  anche dopo desktop-mobile senza reload. Sette sitemap e quattro pagine
  di servizio byte-identiche, 1.312 URL/883 citazioni/1.766 immagini social
  delle citazioni. www home/percorso interno 308 conserva query. Screenshot
  mobile live salvato; log runtime Vercel non esaminati, verifica diretta
  completata. Ramo locale con 29 citazioni/profili sospesi escluso, nessun
  nuovo contenuto editoriale o richiesta di indicizzazione.
- **Griglia home mobile al ridimensionamento (2026-10-12).** Autorizzata la
  pubblicazione selettiva della regola `.grid .grid-col { width: 100%; }`
  soltanto sotto i 700 px. Impedisce che la colonna mantenga i 492 px desktop
  quando la finestra passa a 390 px senza ricaricare la pagina: ora misura
  334 px e il documento resta largo 390 px anziche' 520. Nuovo test mirato;
  51 test superati, build completa con 1.314 HTML/1.312 URL, zero problemi
  link/JSON-LD. Anteprima nei due temi: 16 ridimensionamenti senza reload,
  tutte le 883 schede, ricerca Leopardi (5 risultati), stato vuoto e reset
  verificati, nessun overflow o errore console. Diff generato: solo 37 byte
  aggiunti alla home; sitemap, contenuti, immagini, script e affiliazioni
  invariati. Conservati i due commit dei redirect gia' pubblicati tramite
  avanzamento lineare a `baded73b`; nessun merge del ramo locale sospeso.
  Pubblicato `606ab33d` su main: deploy `dpl_C1dyokr2Qx2Bvx25xQaxnbLroFZw`
  Ready (49 secondi di build dopo l'attesa iniziale), alias canonico assegnato.
  Browser live: tutti i 16 ridimensionamenti senza reload e ricerca/reset
  superati, 883 schede e nessun overflow/errori console. Affiliazioni, Privacy,
  Note legali e una citazione provate a 390x844/1280x900 nei due temi: altri
  16 casi corretti, H1/landmark/canonical/JSON-LD validi. Clic reali sui tre
  collegamenti del footer superati. Home, quattro pagine, script e sette
  sitemap byte-identici al checkout; home 153.055 byte (prima 153.018).
  www e dominio Vercel mantengono 308, percorso e query. Screenshot mobile
  salvato; dettagli log Vercel non accessibili, verifica diretta completata.
- **Redirect Pessoa e guardie generali pubblicati e verificati
  (2026-10-12).** La sorgente storica
  `/citazioni/fernando-pessoa-il-libro-dell-inquietudine/` punta ora direttamente
  a `/autori/fernando-pessoa/`; il redirect intermedio da Tabacaria all'autore
  resta, ma la catena a due salti e' eliminata. Prima di scrivere `vercel.json`,
  il build controlla ora tutti i tipi di pagina pubblica, non soltanto gli slug
  delle citazioni: fallisce se una sorgente di redirect coincide con un HTML
  servito, se una sorgente e' duplicata o se la destinazione apre un'altra
  catena, mostrando il percorso completo. Quattro nuovi test coprono URL puliti,
  collisione, catena e caso valido; 50 test complessivi superati. Due build
  complete consecutive hanno prodotto lo stesso diff e gli stessi artefatti:
  1.314 HTML/1.312 URL, zero problemi link e JSON-LD. Il lotto e' circoscritto
  a `tools/redirects.json`, `tools/build.py`, il nuovo validatore/test e il
  `vercel.json` generato. Nessun contenuto, affiliazione, sitemap o immagine e'
  cambiato. Pubblicato il commit `11013f5e` su `main`: deploy Vercel
  `dpl_3qGBddexY88VsuLrgjeDRPcpCwgq` Ready in 55 secondi, alias canonico
  `sottolineature.it`. In produzione entrambi i vecchi URL Pessoa rispondono
  con un solo 308 diretto a `/autori/fernando-pessoa/`, che risponde 200.
  Nessuna richiesta di indicizzazione inviata.
- **Accabadora e immagini Storia (2026-10-12).** Autorizzata la correzione:
  l'incipit Fillus de anima ha URL /citazioni/michela-murgia-accabadora-fillus-de-anima/;
  conservato il redirect storico /citazioni/michela-murgia-accabadora/ a Chiru'.
  Fonte/testo/contesto/attribuzione immutati, tutti i rimandi e la sitemap
  rigenerati. Gli slug sorgenti di redirect sono ora riservati: nuove citazioni
  usano l'incipit, una collisione congelata ferma la build senza rinomina silente.
  Alias centralizzato riallinea sottolineature e copia le note al nuovo slug su
  home, citazioni e Le mie, senza cancellare originali o sovrascrivere note nuove;
  verificati idempotenza, storage indisponibile/corrotto e assenza di duplicati.
  Immagini nelle 883 pagine pubbliche portate a Storia 1080x1920: 1.766 PNG,
  273.044.981 byte totali (prima 232.718.149), 61.288–232.767 ciascuno. Una
  variante visibile secondo il tema del sito, dimensioni HTML e sitemap coerenti;
  stesso renderer share.js, margini Storia originali, testo/titolo completi e
  dentro la cornice per tutte le varianti. Nessuna immagine social su home/hub,
  caricamento lazy e cache versionata invariati; scelta Reels predefinita nel
  pannello Condividi non cambiata. I quattro file generati obsoleti Accabadora
  conservati nell'archivio locale ignorato da Git e nel commit precedente.
  Build pubblica idempotente 1.314 HTML/1.312 URL, zero errori link/JSON-LD;
  46 test superati. Browser locale su 18 pagine, 390x844/1280x900 chiaro/scuro
  (72 casi), zero overflow/errori console, home 883, immagini 1080x1920 caricate.
  Confronto integrale: solo grafica, migrazione note, URL Accabadora e finestra
  correlate della nuova pagina; dati editoriali, 745 pulsanti/119 edizioni Amazon,
  Tracking ID, CSS/nav/share.js e tutti i redirect byte-invariati. Pubblicato
  il commit 2d87c066: deploy dpl_BDdG5YqTkRT74bT3Qa8yNrzUaGmx Ready (58s).
  Verifica HTTPS di 1.068 pagine, 745 pulsanti e tutti i 1.766 PNG: corrispondenza
  completa con il checkout, canonical/OG/JSON-LD e sitemap validi; nuovo URL
  Accabadora raggiungibile dalla pagina autore, vecchio URL 308 a Chiru',
  www 308 con percorso/query preservati. Browser live 72 casi sulle stesse
  18 pagine e nei due temi: zero overflow/errori console, home con 883 citazioni;
  nessun errore restituito dalla lettura limitata dei log Vercel.
  Correzione riportata anche nel ramo locale,
  con build 1.363 HTML/1.361 URL e 18 test: pilota Dante in Storia soltanto,
  29 citazioni e profili Allende/D'Annunzio sospesi preservati e non pubblicati.
- **Immagini social su tutte le citazioni pubblicate (2026-10-12).** Esteso il
  pilota Dante approvato alle 883 citazioni della baseline pubblica: 1.766 PNG
  Post 1080x1350, una sola variante visibile secondo il tema del sito, dopo
  i comandi di condivisione. Riutilizzato assets/share.js senza modificarlo;
  pannello Condividi/Reels, testi e fonti, URL/canonical/OG/JSON-LD invariati.
  Nomi descrittivi, alt completo, dimensioni, lazy loading, collegamento al
  file reale e impronta cache; due image:loc in ogni voce di sitemap-citazioni.
  Configurazione scope all seleziona soltanto l'archivio effettivo, anche nelle
  future generazioni; renderer nativo, dipendenza/lock e manifest tracciati.
  Verificati automaticamente testo e titolo integrali e limiti della cornice
  per ogni variante. Totale PNG 232.718.149 byte, 44.848–216.679 byte ciascuno;
  CSS dedicato solo alle citazioni e nessuna immagine social sulla home/hub.
  Build idempotente: 1.314 HTML/1.312 URL, zero problemi link/JSON-LD, 36 test
  superati. Confronto HTML: solo 883 pagine, identiche dopo rimozione della
  nuova sezione e stylesheet. Tutti i link preesistenti, 745 pulsanti/119
  edizioni Amazon, Tracking ID, metadati e altre sitemap byte-invariati.
  Browser su 14 pagine a 390x844 e 1280x900, chiaro/scuro (56 casi), zero
  overflow/errori console; immagini reali caricate, una sola variante visibile.
  Warning storici invariati: 38 traduttori, 12 loci condivisi, raccolte 73%.
  Pubblicato 9127b2a7, deploy dpl_AyG3Gss5EiyE3vBeahHLAoQ7zSoe Ready (16 s).
  Browser live: stessi 56 casi superati, home con 883 schede. Nel controllo
  HTTP emersa una collisione preesistente: /citazioni/michela-murgia-accabadora/
  e' ancora un redirect 308 storico a Chiru', ma lo slug e' stato riutilizzato
  per il nuovo incipit Fillus de anima. Immagini effettivamente visibili su
  882 citazioni; i due PNG Accabadora esistono ma non sulla pagina corretta.
  Non tolto il redirect della vecchia correzione: occorre una decisione per
  assegnare un URL distinto all'incipit, e una guardia contro futuri riusi.
  Verifica HTTPS conclusa: 1.067 pagine (882 citazioni e tutte le affiliate),
  745 pulsanti identici, 1.766 PNG confrontati byte per byte (232.718.149 byte),
  CSS/sitemap identiche agli artefatti; www home e percorso interno 308 con
  query conservata. Timeout transitorio risolto con retry limitati, TLS mai
  disabilitato. Collisione Accabadora registrata, non confusa con test superato.
  Query Vercel limitata a un'ora: nessun log errore restituito; drains non
  esaminati. Screenshot mobile live salvato; nessuna promessa di indicizzazione.
  Checkout produzione separato:
  29 citazioni e profili D'Annunzio/Allende locali esclusi. Nessuna promessa di
  indicizzazione Google e nessuna richiesta di accesso/invio Search Console.
- **Ripristino della sola CTA Amazon, 2026-10-12.** Su richiesta esplicita,
  tolti sottotitolo link affiliato, wrapper su due righe e aria-label aggiuntivo
  dal componente condiviso; nome accessibile nativo Acquista su Amazon.
  Rimossi i due stili dedicati. Tutti i 745 pulsanti su 457 pagine tornano
  alla CTA originale, con carrello locale, target 48 px e focus visibile.
  Dichiarazione centralizzata una sola volta nel footer di ognuno dei 1.314
  HTML; eliminata la ripetizione nel corpo della pagina Affiliazioni, conservate
  spiegazioni e collegamenti. URL/tag/Tracking ID/target/rel byte-invariati;
  canonical, Open Graph, JSON-LD, configurazione e sitemap identici al confronto
  prima/dopo. Rigenerato soltanto il normale calendario della citazione del giorno.
  Build completo 1.314 HTML/1.312 URL, zero problemi link/JSON-LD; 27 test
  superati, incluse tutte le 119 edizioni e tutti i footer/pulsanti generati.
  14 pagine a 390x844 e 1280x900 in chiaro/scuro (56 casi), nessun overflow
  o errore console, home 883. Warning storici invariati: 38 traduttori,
  12 loci condivisi, raccolte 73%. Pubblicato `81bb87b1`, deploy
  `dpl_6Nb3b8vts2MbgE9FNk2UJyGCB8c2` Ready (8 s). Confrontate tutte le
  457 pagine affiliate piu' home e tre pagine legali: 461 pagine HTTPS,
  745 pulsanti con la sola CTA, URL/attributi e metadati identici agli artefatti,
  dichiarazione una volta in ogni footer e zero asset Amazon incorporati.
  56 casi browser live senza overflow/errori console, nome accessibile uguale
  alla CTA, target 48 px e home 883. Affiliazioni in sitemap; www home e
  percorso interno HTTP 308 con query conservata. Nessun log di errore
  restituito dalla query Vercel limitata a un'ora; verifiche HTTP/browser
  dirette completate, drains non esaminati.
  Ramo di sicurezza, schede D'Annunzio/Allende e 29 citazioni locali esclusi.
- **Dicitura interna su tutti i pulsanti affiliati, 2026-10-08.** Il componente
  condiviso rende Acquista su Amazon e, subito sotto nello stesso pulsante,
  link affiliato; aggiunto aria-label esplicito. CSS condiviso: etichetta 0,75rem
  con minimo 11 px (12 px misurati), due righe, colore scuro su fondo dorato,
  contrasto minimo 11,71:1 normale e 10,52:1 hover, target circa 60 px.
  Applicata ai 745 pulsanti su 457 pagine citazione/opera/autore/raccolta; vale
  anche per future edizioni attraverso il medesimo generatore. Nessuna etichetta
  su link esterni normali. Footer Amazon generale preservato in 1.314 HTML.
  Configurazione, URL, Tracking ID, tag, target e rel invariati. Confronto di tutti
  gli HTML: stessi link, canonical e JSON-LD; sitemap byte-identiche. Il diff HTML
  contiene soltanto markup/aria-label del pulsante e impronta CSS per evitare cache
  obsolete; dati editoriali e altri asset intatti. Build 1.314 HTML/1.312 URL,
  zero problemi link/JSON-LD; 27 test superati, inclusi tutti i pulsanti generati
  e tutte le 119 edizioni selezionate. 14 pagine a 390x844 e 1280x900 in chiaro e
  scuro (56 casi), nessun overflow/errori console, home 883; incluse citazioni
  singole e multiple della stessa opera, autore con piu' pulsanti e raccolte.
  Warning storici invariati: 38 traduttori, 12 loci condivisi, raccolte 73%.
  Pubblicato `2f8ee376`, deploy `dpl_Dh3Eetpbb9WdNMaFystTpoJa2wYu` Ready (11 s).
  Confrontate 461 pagine HTTPS, tutte le 457 affiliate incluse: 745 diciture e
  aria-label corretti, link e footer identici agli artefatti verificati, zero
  risorse Amazon incorporate. 56 casi browser live in chiaro/scuro senza overflow
  o errori console; home 883. Affiliazioni in sitemap; www home e percorso interno
  HTTP 308 con query conservata. Nessun log runtime disponibile sul sito statico,
  verifiche HTTP/browser dirette completate; drains non esaminati in questo lotto.
  Ramo di sicurezza, approfondimento D'Annunzio e 29 citazioni sospese intatti.
- **Dodici titoli Roy–Sciascia, 2026-10-08.** Sei gia' attivi (Roy, Bulgakov,
  Oz, Una stanza tutta per se', Lispector, Sciascia), senza duplicazioni.
  Aggiunti Rilke, 2666, Pavese, La Terra Santa, Montedidio e I fratelli Cuordileone:
  tutti cartacei italiani, cinque con simbolo Prime. Lindgren Salani 2020 nuovo
  senza simbolo Prime e' l'eccezione autorizzata: non trovata altra edizione
  italiana cartacea Prime nelle ricerche con autore/titolo e solo titolo.
  Sei URL con sottolineature-21 confermati dal Controllo link ufficiale Amazon.
  2666 e' completo delle cinque parti; La Terra Santa e' nel volume Testamento
  seguito da La Terra Santa, mostrato con il titolo commerciale completo.
  Crediti e formati verificati; fonti e traduzioni delle citazioni non alterate.
  Totale 119 opere selettive, 276 pagine citazione, 43 opere, 119 link autore,
  107 autori con pulsanti, 31 raccolte, 745 pulsanti (prima 721). Nessuna nuova
  pagina o link duplicato; questa aggiunta non cambia le scelte delle raccolte.
  Build completo: 1.314 HTML, 1.312 URL in sitemap, zero problemi link/JSON-LD;
  25 test superati, incluse regressioni Bolaño e Merini. 27 pagine a 390x844 e
  1280x900 (54 casi), zero overflow/errori console; home 883 schede, tema scuro
  e target dei pulsanti 48 px verificati. Warning storici invariati (38 traduttori,
  12 loci condivisi, raccolte 73%). Pulsante, disclosure, CSS/JS e dati editoriali
  preservati. Pubblicato `9dbac851`, deploy `dpl_4HNGzTeiv9b25d9mdt7hrtmGgwdw`
  Ready (11 s). Confrontate 461 pagine HTTPS, tutte le 457 affiliate incluse:
  745 pulsanti identici agli artefatti, canonical/Open Graph/main/H1/footer/
  JSON-LD corretti e zero risorse Amazon incorporate. 54 casi browser live
  senza overflow/errori console, home 883. Affiliazioni in sitemap; www home
  e percorso interno HTTP 308 con query conservata. Nessun log runtime
  disponibile sul sito statico; completate verifiche dirette HTTP/browser.
  Tutti i dodici titoli richiesti coperti, nessuno escluso da questo lotto;
  ramo di sicurezza, approfondimento D'Annunzio e 29 citazioni sospese intatti.
- **Undici edizioni della lista di dodici opere, 2026-10-08.** Aggiunti La montagna
  incantata, Manuale del guerriero della luce, Alice nel paese delle meraviglie,
  Uno psicologo nei lager, I tre moschettieri, Novecento, Dio di illusioni,
  Don Chisciotte della Mancia, A porte chiuse, Attraverso lo specchio e Il libro
  dell'inquietudine. Tutte cartacee italiane Prime; undici URL confermati dal
  Controllo link ufficiale Amazon. Carroll: distinti i due romanzi. Sartre:
  il dramma richiesto e' presente come Porta chiusa nel volume Le mosche. Porta
  chiusa; scartate le offerte vecchie non Prime. Credito Frankl Avanti omesso
  per ambiguita', senza inventare il ruolo. Herbert non collegato: nessuna
  edizione italiana Amazon verificabile trovata, nessun link generico o fittizio.
  Totale 113 opere selettive, 267 pagine citazione, 43 pagine opera, 113 link
  autore, 31 raccolte e 721 pulsanti (prima 660). Build completo: 1.314 HTML,
  1.312 URL in sitemap, zero problemi link/JSON-LD; 23 test superati, comprese
  regressioni Carroll, Sartre e assenza di link Herbert. 42 pagine a 390x844 e
  1280x900 (84 casi), nessun overflow o errore console; home 883 schede, tema
  scuro e pulsanti 48 px verificati. Un percorso di raccolta inesistente usato
  inizialmente nel test e' stato corretto, nessuna modifica al sito necessaria.
  Pulsante, disclosure, fonti, CSS/JS e ramo di sicurezza preservati.
  Pubblicato `c0d31298`, deploy `dpl_8PRCsjJmKRpYo7rXshnCGq4M2Ytv` Ready (10 s).
  Confrontate 446 pagine HTTPS, tutte le 442 affiliate incluse: 721 pulsanti
  identici agli artefatti, canonical/Open Graph/main/H1/footer/JSON-LD validi,
  nessuna risorsa Amazon incorporata. 84 casi browser live senza overflow o
  errori console; home 883. Affiliazioni in sitemap; www home e percorso interno
  HTTP 308 con query preservata. Nessun log runtime del sito statico disponibile,
  verifiche dirette HTTP/browser completate. Herbert rimane fuori dal deploy.
- **Diciotto edizioni della nuova lista di venti opere, 2026-10-08.** La coscienza di
  Zeno e Cuore di tenebra gia' attive, senza duplicazioni. Aggiunti Herbert, Asimov,
  Adams, Harry Potter 1, Il pendolo di Foucault, Cronaca di una morte annunciata,
  Morrison, Buzzati, Vonnegut, Il piacere, Le intermittenze della morte, McCarthy,
  Ondaatje, Barnes, Ernaux, La ragazza di fuoco, Atwood e Tabucchi. Tutte le diciotto
  edizioni cartacee italiane Prime; diciotto URL confermati dal Controllo link Amazon.
  Fondazione nel ciclo completo, Adams nel singolo romanzo, Collins nel secondo libro
  cartaceo; esclusi adattamenti e libri di analisi. Harry Potter anniversario verificato
  sul catalogo Salani: Bartezzaghi e' revisore della traduzione secondo la biografia
  editoriale GeMS, non un traduttore come nella byline generica Amazon. Fonti delle
  citazioni preservate. Crediti Morrison limitati ai ruoli espliciti, senza deduzioni.
  Totale 102 opere selettive, 243 pagine citazione, 41 opere, 102 link autore,
  31 raccolte, 660 pulsanti (prima 563), nessuna risorsa Amazon incorporata.
  Build completo: 1.314 HTML/1.312 URL; link/SEO/JSON-LD corretti e 20 test superati,
  comprese due nuove regressioni Asimov/Rowling. 66 pagine a 390x844 e 1280x900
  (132 casi) senza overflow o errori console; home 883, tema scuro e pulsanti 48 px.
  Ricollegato Chrome dopo il cambio della connessione e sostituita una scheda di
  prodotto temporanea chiusa, senza modificare le schede dell'utente. Pulsante,
  footer, stili, fonti editoriali e ramo di sicurezza intatti. Pubblicato `d3db2f9f`,
  deploy `dpl_4h9YwaWr1oisHuyQCwJen2gSuDC4` Ready (10 s). Confrontate 411 pagine
  HTTPS, tutte le 407 affiliate incluse: 660 pulsanti identici agli artefatti,
  canonical/Open Graph/main/H1/footer/JSON-LD validi e zero risorse Amazon incorporate.
  132 casi browser live senza overflow o errori console; home 883. Affiliazioni in
  sitemap; www home e percorso interno HTTP 308 con query preservata. Nessun log
  runtime disponibile sul sito statico, verifiche HTTP/browser dirette completate.
  Tutti i venti titoli coperti, nessuna opera richiesta esclusa dal deploy.
- **Dieci edizioni della lista di quindici opere, 2026-10-08.** Cinque gia' attive
  (Pirandello, Aleramo, Sapienza, Wilde e Garcia Marquez), senza duplicazioni.
  Aggiunte Allende, Ende, Rushdie, Silone, Martin, Ginzburg, Huxley, Conan Doyle,
  Fitzgerald e Golding: nove cartacee italiane Prime; Rushdie Mondadori usato senza
  Prime come eccezione motivata, anche la variante rigida italiana non e' Prime.
  Dieci URL confermati dal Controllo link ufficiale Amazon. Allende nuova edizione
  Prime invece della precedente usata; Ende TEA italiano invece del primo risultato
  dichiarato spagnolo; Martin primo romanzo completo Un gioco di troni (Libro 1).
  Totale 84 opere selettive, 206 pagine citazione, 36 pagine opera, 84 link autore,
  31 raccolte, 563 pulsanti (prima 505), nessuna risorsa Amazon incorporata.
  Build completo, 18 test con due nuove regressioni bibliografiche, link/SEO/JSON-LD
  superati. 42 pagine a 390x844 e 1280x900 (84 casi) senza overflow o errori console;
  home 883, tema scuro e pulsanti 48 px verificati. Il controllo del tema usa il ruolo
  DOM button: l'albero nativo lo descrive come checkbox per aria-pressed, nessun
  difetto del sito. Pulsante, footer, stili, fonti editoriali e ramo di sicurezza intatti.
  Pubblicato `888e4bd9`, deploy `dpl_9VswE1wqDYsJoJmJmfZMkPMDh5kd` Ready (10 s).
  Confrontate 353 pagine HTTPS, tutte le 349 affiliate incluse: 563 pulsanti identici
  agli artefatti, canonical/Open Graph/footer/JSON-LD corretti, zero risorse Amazon
  incorporate. 84 casi browser live senza overflow o errori console, home 883.
  Affiliazioni in sitemap; www home e percorso interno HTTP 308 con query preservata.
  Nessun log runtime disponibile per il sito statico; verifiche HTTP/browser dirette
  completate. Tutti i quindici titoli coperti; nessun titolo richiesto escluso.
- **Venti ulteriori edizioni Amazon, 2026-10-08.** Tutti nuovi i titoli richiesti da
  La Storia a Romeo e Giulietta: 19 cartacei italiani Prime e un'eccezione motivata
  per Il manoscritto di Samarcanda (Longanesi usato, senza Prime; offerte Prime in
  altre lingue scartate). Venti URL confermati dal Controllo link ufficiale Amazon.
  Proust completo di sette romanzi verificato sul catalogo Einaudi; Alcott con entrambe
  le parti, Pratchett nell'omnibus Ciclo di Morte Prime. Le Guin come La mano sinistra
  del buio e Dickens come Le due citta', senza alterare titoli/fonti delle citazioni.
  Distinti Ellison/Wells e i due testi di Poe. Totale: 74 opere, 184 pagine citazione,
  32 pagine opera, 74 link autore, 31 raccolte, 505 pulsanti (prima 385), nessuna risorsa
  Amazon incorporata. Build completo e 16 test superati; 53 pagine a 390x844 e
  1280x900 senza overflow o errori console; home 883, tema scuro e target 48 px verificati.
  Stili, footer, pulsante, fonti editoriali e ramo di sicurezza preservati. Pubblicato
  `20afce07`, deploy `dpl_EmdhyfAYM6FMxyp2EMyMo7ZyiNfs` Ready (13 s). Confrontate
  317 pagine HTTPS, tutte le 313 affiliate incluse: 505 pulsanti identici agli artefatti,
  canonical/Open Graph/footer/JSON-LD validi e zero risorse Amazon incorporate.
  106 casi browser live senza overflow o errori console; home 883. Affiliazioni in
  sitemap, www HTTP 308 con query preservata. Nessun log runtime disponibile per
  il sito statico, controlli HTTP/browser diretti completati. Nessun titolo escluso.
- **Dodici edizioni della successiva lista di venti opere, 2026-10-08.** Otto titoli
  erano gia' attivi; aggiunte opere di Roy, Saramago, Bulgakov, Lispector, Oz, Pasolini,
  Arendt, Mishima, Hardy, Malaparte, Sinclair Lewis e Rigoni Stern. Tutte cartacee in
  italiano con Prime; dodici URL passati nel Controllo link ufficiale Amazon. Scelta
  cartacea dalle schede Kindle per Oz, Mishima e Kaputt; crediti Lewis espansi e distinti.
  Nessuna citazione, fonte, immagine o pagina nuova: 54 opere selettive, 138 pagine
  citazione, 26 pagine opera, 54 link autore, 29 raccolte e 385 pulsanti (prima 336).
  Build completo, 12 test e controlli link/JSON-LD superati; 31 pagine a 390x844 e
  1280x900 senza overflow o errori console; home 883. Stili, tracking, pulsante e footer
  preservati. Chrome inizialmente chiuso, riaperto e controlli completati. Pubblicato
  `9db00201`, deploy `dpl_EYnACoweH64DRWS8MSe9GFtqZyDC` Ready in 14 s: 245 pagine
  HTTPS confrontate, tutte le 241 affiliate incluse e 385 pulsanti corretti. 62 casi
  browser live senza overflow o errori console; home 883 e tema persistente verificati.
  Canonical/Open Graph/footer/JSON-LD validi, zero risorse Amazon incorporate,
  Affiliazioni in sitemap, www HTTP 308 con query conservata. Nessun log runtime
  disponibile per il sito statico; verifiche HTTP e browser dirette completate.
  Nessun titolo richiesto escluso dal lotto; ramo di sicurezza intatto.
- **Undici edizioni della lista di venti opere, 2026-10-08.** Nove titoli erano gia'
  collegati; aggiunti Conrad, Remarque, Pamuk, Sapienza, Sciascia, Cognetti, Hornby,
  Murakami, Gita al faro di Woolf, Morte a Venezia di Mann e Il richiamo della foresta
  di London. Prime verificato su tutte le undici edizioni cartacee in italiano; undici
  URL con `sottolineature-21` passati nel Controllo link ufficiale Amazon. Per 1Q84
  scelti tutti e tre i libri in due volumi indivisibili, non il primo risultato parziale.
  Distinti i crediti di Remarque, che Amazon unisceva in un unico nome, con riscontro nel
  catalogo IBS dello stesso ISBN. Non dedotti traduttori assenti dalla byline di Mann/London.
  Nessuna citazione, fonte, pagina o immagine nuova: 42 opere selettive, 121 pagine citazione,
  25 pagine opera, 42 link nelle pagine autore, 27 raccolte, 336 pulsanti (prima 280).
  Build, 12 test e controlli SEO/link/JSON-LD superati; 31 pagine provate a 390x844 e
  1280x900 senza overflow o errori console. Pulsante, footer, icona tema e metadati SEO
  preservati; zero risorse Amazon incorporate. Pubblicato `e1dda80a`, deploy
  `dpl_9mAe1emeaGFzrgs9Lr5Upg8EZqS6` Ready (10 s). Confrontate 213 pagine HTTPS,
  comprese tutte le 209 affiliate: 336 pulsanti identici al commit, canonical/footer e
  JSON-LD corretti. 62 casi browser live a 390x844 e 1280x900 senza overflow o errori
  console; home 883 schede e cambio tema funzionante. Affiliazioni in sitemap, redirect
  www HTTP 308 con query conservata. Nessun log runtime disponibile per il sito statico;
  controlli HTTP e console effettuati direttamente. Nessun titolo richiesto escluso.
- **Sei ulteriori edizioni e icona tema mobile, 2026-10-08.** Dei dieci titoli richiesti,
  Le citta' invisibili, Il piccolo principe, Orgoglio e pregiudizio e Delitto e castigo erano
  gia' collegati: nessuna duplicazione. Aggiunti Gerusalemme liberata, I Malavoglia,
  Uno, nessuno e centomila, Se questo e' un uomo, Il Principe e L'infinito. Cinque edizioni
  cartacee italiane con badge Prime; per Levi eccezione motivata senza Prime, dopo aver
  scartato l'offerta Prime in francese/in preordine. L'infinito rimanda ai Canti, volume 1
  curato da Blasucci (Guanda 2019), che contiene il componimento, non a un libro autonomo.
  Tutti i sei URL superano il Controllo link ufficiale Amazon. Configurazione a 31 opere:
  100 pagine citazione, 22 pagine opera, 31 link autore, 27 raccolte, 280 pulsanti complessivi.
  Luna/sole ora vettoriali locali da 20 px, tasto 44x44 px e stato accessibile aggiornato;
  corretto anche il margine mobile che sovrapponeva il tasto a Temi sui telefoni stretti.
  Build completo, 10 test, link e JSON-LD superati; 30 casi browser (10 template a
  320/375/390 px) senza overflow o sovrapposizioni, 10 template desktop a 1280x900 e sei
  nuove pagine citazione a 390x844 verificati. Tema scuro persistente dopo ricarica.
  Citazioni/fonti, pulsante Amazon e disclosure nel footer invariati; nessun prezzo o
  risorsa Amazon incorporata. Pubblicato `fa8cb081`, deploy
  `dpl_FeE6wn6pZC8kgRmRYdSycJHjsUni` Ready. Confrontate 179 pagine HTTPS (tutte le 175
  affiliate): 280 pulsanti identici al commit, canonical/footer/JSON-LD corretti e CSS/JS
  live identici. 36 casi live a 320/390 px e desktop senza overflow, overlap o errori
  console; tema persistente, home 883, stato ricerca vuoto e ripristino a 883 verificati.
  Affiliazioni in sitemap; www home e percorso interno HTTP 308 con query preservata.
- **Estensione Amazon a venti opere approvate, 2026-10-08.** Aggiunti tutti i venti titoli
  indicati dall'utente, senza nuove pagine o modifiche editoriali alle citazioni. Ogni edizione
  cartacea e' stata controllata sulla propria scheda Amazon: lingua italiana, autore,
  formato, ISBN/ASIN e badge Prime; tutti i venti URL puliti sono passati nel Controllo link
  ufficiale Amazon con Tracking ID `sottolineature-21`. Crediti incompleti di Bronte/Kafka
  integrati con il catalogo dell'editore. Le edizioni acquistabili e le fonti delle frasi
  restano distinte; la pagina Affiliazioni lo esplicita. Il limite approvato sale da 5 a 25:
  73 pagine citazione (due pulsanti ciascuna), 16 pagine opera, 25 link accanto ai titoli
  nelle pagine autore e una scheda in 24 delle 33 raccolte; 211 pulsanti complessivi,
  contro i 38 iniziali. Nessun prezzo, risorsa remota, banner o script Amazon; aspetto del
  tasto invariato e dichiarazione nei 1.314 footer. Build completo e 10 test superati,
  zero errori link/JSON-LD; 28 pagine controllate a 390x844 e 1280x900 senza overflow
  o errori console. Home con 883 schede; ricerca su Manzoni 7 risultati, stato vuoto e reset
  a 883 verificati. Restano invariati i warning editoriali storici (38 traduttori mancanti,
  12 loci condivisi, copertura raccolte 73%). Pubblicato `26a58175`, deploy
  `dpl_DpnE13B855bid37HcjVuq4qRJCyh` Ready: 137 URL confrontati via HTTPS, comprese
  tutte le 133 pagine affiliate; 211 pulsanti identici al commit, canonical e footer corretti,
  zero risorse Amazon incorporate. Le stesse 28 pagine sono state provate anche live a entrambe
  le dimensioni senza overflow o errori console; home 883, Affiliazioni presente in sitemap,
  www con HTTP 308 su home e percorso interno (query preservata). Nessun log runtime disponibile
  per il sito statico; verifica console e HTTP effettuata direttamente.
- **Aspetto finale del pulsante Amazon, 2026-10-08.** Su successiva istruzione esplicita
  dell'utente, verificato anche l'esempio di dietroiltesto.it, il tasto torna al solo carrello e
  «Acquista su Amazon», senza la seconda riga «link affiliato». La dichiarazione completa resta
  nel footer di ogni pagina. Si conservano le schede bibliografiche e tutte le posizioni richieste.
  Pubblicato `0cbed817`, deploy `dpl_9xHV94ZCQFG9WSyHuVzWTTNSbDvD`: tutte le 27 pagine con
  link confrontate via HTTP con il commit, 38 pulsanti e 5 ASIN corretti. Home confermata con
  883 schede; citazione, autore e raccolta verificate live a 390x844 e 1280x900 senza overflow.
- **Pulsanti Amazon su citazioni, autori e raccolte, 2026-10-08.** Dopo la pubblicazione del
  pilota (`c4727c1e`, deploy `dpl_BxYP5QCzXoJurMmSBWpyvbd6DpwP`), su richiesta dell'utente
  la frase lunga presso il link e' sostituita da «(link affiliato)» nel pulsante stesso.
  La dichiarazione obbligatoria e' centralizzata nel footer di tutte le 1.314 pagine dal build,
  senza aggiungerla a mano agli artefatti. Le schede edizione riportano titolo come sulla scheda
  Amazon, autore, traduttore/curatore e formato verificati. Il pulsante compare anche sotto
  l'attribuzione nelle 11 pagine citazione e accanto al libro nelle 5 pagine autore.
  Una sola opera realmente presente e verificata e' proposta in 8 delle 33 raccolte: bellezza,
  casa, donne, famiglia, figli, frasi brevi, ricordo e memoria, sogni. Le altre 25 restano senza
  link finche' non si verifica un'edizione pertinente. Totale: 38 pulsanti sulle stesse 5 opere.
- **Pilota affiliazioni Amazon attivato, 2026-10-08.** Tracking ID centrale
  `sottolineature-21`; cinque opere e cinque edizioni italiane verificate, tutte disponibili con
  Prime al momento del controllo. L'associazione e' per opera: il medesimo ASIN compare sulle 11
  pagine citazione pertinenti e sulle 3 pagine opera esistenti, per 14 pulsanti totali. Il build
  impedisce piu' di cinque opere, ASIN/URL discordanti, parametri estranei, edizioni non verificate,
  assenza di Prime senza eccezione motivata e risorse Amazon incorporate. Nessun prezzo, copertina,
  marchio, widget o script Amazon. Harper Lee / *Il buio oltre la siepe* resta escluso: non e' stata
  confermata la corrispondenza della traduzione dell'edizione disponibile con la fonte editoriale.
- **Messa in sicurezza Git e produzione, 2026-10-05.** Lo stato locale trovato con 17 commit non
  sincronizzati e 1.387 file modificati/non tracciati e' stato preservato integralmente nel ramo
  remoto `codex/sicurezza-lavoro-locale-2026-10-05` (commit di consolidamento `6907fde8` e
  artefatti riproducibili `b1cd4461`). `origin/main` ha ricevuto separatamente il solo lotto
  pubblicabile basato sulle 883 citazioni gia' online (`fcb98560`), senza anticipare le 29
  citazioni successive conservate nel ramo di sicurezza.
- **Fase 1 affiliazioni pronta e pubblicata, 2026-10-05.** Aggiunte `/affiliazioni/`, Note legali,
  aggiornamento Privacy, link nel footer, configurazione centrale e componente riutilizzabile.
  `amazon_it_tracking_id` e' vuoto: il build impone zero schede affiliate e nessun link, prezzo,
  immagine, widget o script Amazon e blocchera' l'attivazione senza la dichiarazione obbligatoria.
  La Fase 2 resta sospesa fino alla comunicazione del Partner/Tracking ID e alla verifica puntuale
  delle singole edizioni.
- **Host canonico risolto, 2026-10-05.** I domini Vercel `www.sottolineature.it` e
  `sottolineature.vercel.app` reindirizzano con HTTP 308 a `https://sottolineature.it`, conservando
  percorso e parametri. Verificati in produzione home e percorsi interni: nessuno dei due serve
  piu' una seconda copia.
- Citazioni in crescita continua, non un traguardo fisso — il conteggio esatto è sempre in `data/citazioni.json`/`LOG.md`, non tenerlo aggiornato qui a ogni lotto. 245 copertine recuperate + tile placeholder per le mancanti, **contesto su 254/256 citazioni al momento della chiusura del cantiere contesto** — cifra storica, non aggiornata a ogni lotto successivo. Nota: il numero di copertine era rimasto non aggiornato per diversi lotti passati (indicava ancora "34", risalente a uno stato molto più piccolo del sito) — corretto qui al valore reale contato dal file
- **216 contesti aggiunti in una sola giornata (2026-08-28), in autonomia**, su richiesta esplicita dell'utente ("puoi procedere senza i miei ok? l'importante è che segui la costituzione") — dettagli completi in LOG.md, in più lotti, ripresi anche dopo un'interruzione per limite settimanale di ricerca web esaurito e poi ripristinato. Restano solo 2 citazioni senza contesto, entrambe scartate per la stessa ragione — nessuna fonte (incluso Wikiquote) attribuisce un parlante o capitolo preciso: Dostoevskij (Delitto e castigo), Sciascia (Il giorno della civetta). Lezione operativa: quando lo stesso autore/titolo compare più volte sul sito, un contesto scritto per una citazione può finire applicato per errore anche alle altre con lo stesso titolo se lo script di inserimento non controlla i duplicati — sempre bene un controllo automatico post-inserimento (nessun contesto identico su citazioni diverse) prima di pubblicare
- **Corretta un'attribuzione errata già pubblicata**: la citazione di Naguib Mahfouz sulla "parola d'amore pronunciata freddamente" era attribuita a "Il palazzo del desiderio" (1957), ma appartiene in realtà a "Vicolo del mortaio" (Midaq Alley, 1947) — confermato da una fonte con dettagli narrativi specifici (Hamida, Abbas, l'arruolamento nell'esercito inglese) che nessuna fonte collegava invece a Il palazzo del desiderio. Corretti titolo, anno, copertina e aggiunto il contesto
- 35 citazioni taggate per genere (Fantasy 12, Fantascienza 9, Distopia 7, Saggistica 6, Horror/Gotico 4 — alcune ne hanno più d'uno), tag multipli supportati
- Prime 3 autrici/autori fantasy contemporanei: Rick Riordan (Percy Jackson), Neil Gaiman (Coraline), Terry Pratchett (Il tristo mietitore) — verificati su Wikiquote + una seconda fonte concordante ciascuno; Sarah J. Maas e Leigh Bardugo scartati per assenza di una fonte italiana tracciabile al testo pubblicato (solo blog/trame), da ritentare con accesso a un'anteprima editoriale
- Logo SVG (niente più sfocatura), favicon con la "S" del logo
- Citazione in evidenza: senza box, Sottolinea sincronizzato con la griglia, Copia citazione, Condividi (Web Share API con fallback a download)
- Immagine condivisa **1080×1350** (4:5), composizione centrata: virgolette dorate, citazione con corpo che si adatta alla lunghezza (scala 72→22px), attribuzione su due livelli (autore in maiuscolo spaziato e inchiostro pieno, opera e anno in corsivo serif), firma in basso con logo (92px) e URL sotto (22px, spaziatura 5px, più largo del logo così la firma appare centrata a occhio). Citazione e attribuzione sono un blocco unico centrato, così l'attribuzione resta legata al testo e non sembra parte della firma. I colori sono letti dai token CSS del tema attivo, quindi l'immagine segue chiaro/scuro e future modifiche alla palette
- Nota personale su "Sottolinea" (anche in stampa)
- Vista stampabile + pulsante "Stampa o esporta questa selezione"
- Fix allineamento griglia con risultati dispari, stato vuoto per ricerche senza risultati
- Pagina di metodo/trasparenza (`metodo.html`)
- Dominio personalizzato sottolineature.it collegato (record A su Hostinger, HTTPS automatico), incluso il www
- Pulizia repo (rimosso residuo Netlify, `.gitignore` aggiornato)
- Rimosso il gate con password: il sito è pubblico
- Immagine profilo Instagram: monogramma "S + piuma" estratto dal logo vettoriale (S e piuma ricomposte vicine, piuma leggermente più alta), sfondo `--paper`, margine per il ritaglio circolare — salvata in `archivio/instagram-avatar.png` (gitignored, asset locale)
- Pulsante chiaro/scuro ingrandito a 44px (target di tocco) su mobile, riposizionato leggermente più vicino al bordo
- Filtri "tema" e "genere" resi esclusivi: selezionarne uno azzera l'altro, così non capita di restare bloccati su una combinazione (es. Coraggio + Fantasy) senza risultati. *(Il riquadro a pillole del blocco Genere su mobile è stato tolto il 2026-09-01: da quando i due filtri stanno affiancati sotto la barra di ricerca devono somigliarsi, non distinguersi.)*
- Più respiro su mobile tra barra di ricerca, filtri e contenuto delle card (citazione/citazione bibliografica/contesto)
- Barra di ricerca con suggerimenti anticipatori: mentre si scrive, mostra fino a 7 corrispondenze tra autori e opere (etichettate), navigabili con le frecce e selezionabili con Invio/clic — chiude alla selezione o su Esc/blur
- Pulsante "×" per cancellare la ricerca: sostituisce l'icona nativa del browser (incoerente tra Safari/Chrome/Firefox) con un pulsante custom, sempre presente e ben visibile anche su mobile
- Logo e barra di ricerca restano visibili durante lo scroll: `.search-bar` è `position: sticky` con sfondo pieno, con un mini-logo che compare solo una volta "attaccata" in alto, rilevato via `IntersectionObserver` su un sentinel invisibile appena sopra la barra (classe `.is-stuck`, aggiunta/rimossa via JS). Lo z-index della barra sticky è tenuto sotto quello del pulsante tema (15 contro 20) apposta: su schermi stretti il pulsante tema si trova all'interno della fascia orizzontale della barra sticky, e con uno z-index più alto la barra lo avrebbe coperto — verificato misurando i bounding rect, non solo a occhio. Il mini-logo è `mark-quill.png` (256×256, S + piuma ritagliate strette dallo stesso monogramma usato per l'avatar Instagram), non la "S" sola del favicon — sostituito su richiesta esplicita perché giudicato più iconico
- Barra di ricerca spostata subito sotto il logo, sopra la citazione in evidenza — richiesto esplicitamente per vedere "tutto a primo colpo". Ha richiesto di eliminare il layout a due colonne `.top-row` (logo a sinistra, citazione a destra): un elemento `position: sticky` non può restare agganciato oltre i confini del proprio contenitore diretto, e `.top-row` finiva subito dopo la citazione — tenendoci la barra dentro, lo sticky si sarebbe "staccato" scendendo nella griglia sottostante. Ora logo, barra e citazione sono impilati verticalmente su tutte le larghezze, non solo su mobile
- Pagina dedicata per ogni citazione (`citazioni/<slug>.html`, 256 pagine), generate da `tools/generate_quote_pages.py` a partire da `index.html` — ognuna con URL proprio, meta description, canonical, Open Graph/Twitter card. Ogni card sull'index ha un link "Link" verso la sua pagina. Aggiunto atterraggio via hash (`index.html#slug`) che azzera i filtri e scorre/evidenzia la citazione. **Bug trovato e corretto**: usava `requestAnimationFrame`, che i browser sospendono sui tab in background — se un link viene aperto in una scheda non subito in primo piano (tasto centrale, nuova scheda), lo scroll non partiva mai. Sostituito con chiamata diretta a `scrollIntoView`, più un fallback che aspetta l'evento `visibilitychange` se la pagina risulta `document.hidden` al caricamento, così l'atterraggio funziona comunque appena l'utente apre la scheda. Non verificabile visivamente in questa sessione perché lo strumento di test del browser riporta sempre `document.hidden: true` sulle proprie schede — verificato invece a livello di codice (calcolo slug corretto, card trovata correttamente, `scrollIntoView` funziona quando chiamato fuori dal blocco condizionale)
- **Audit SEO del 2026-08-27 chiuso quasi per intero, in autonomia** (dettagli tecnici per chi riprende il lavoro):
  - `robots.txt` con riferimento a `sitemap.xml`
  - `og-banner.png` (1200×630, logo + tagline su sfondo `--paper`) sostituisce il placeholder quadrato ovunque come immagine OG/Twitter condivisa
  - Meta description, canonical, Open Graph/Twitter card aggiunti a `index.html` e `metodo.html` (prima assenti); `theme-color` aggiunto ovunque
  - Alt text reale (`Copertina di "titolo" di autore`) su tutte le 213 copertine, sia in `index.html` che nelle pagine citazione
  - **Pagine hub per tema/genere/autore** — il pezzo più grande: `temi/<categoria>.html` (7), `generi/<genere>.html` (5), `autori/<autore>.html` (193), generate da `tools/generate_hub_pages.py`. Ogni citazione linka le sue hub di tema/genere/autore (`.tags` in fondo alla pagina); i pulsanti filtro umore/genere sull'index sono ora `<a>` reali verso le hub corrispondenti (non solo `<button>` JS), con `e.preventDefault()` nel click handler per mantenere il filtro SPA lato client — i crawler li seguono, gli utenti restano nella SPA
  - Dati strutturati JSON-LD (`Quotation` + `BreadcrumbList`) su ogni pagina citazione
  - Citazioni correlate dello stesso autore in fondo a ogni pagina citazione (fino a 5)
  - `404.html` personalizzato, in stile col resto del sito, con `<meta name="robots" content="noindex">`
  - **`tools/build.py` è ora l'unico entry point da lanciare dopo aver modificato `index.html`**: orchestra `generate_quote_pages.py` + `generate_hub_pages.py` e scrive la sitemap unificata (463 URL). Le etichette di categoria/genere condivise vivono in `tools/labels.py`
  - Non fatto/rimandato: sottomissione della sitemap a Google Search Console (serve l'account dell'utente)
- **Fase 3 chiusa (2026-08-28): fonte verificabile su 232/256 citazioni (90%)** — edizione, locus
  (capitolo/parte/atto/verso), traduttore e link a Wikisource dove esiste, in 34 lotti lavorati in
  autonomia (dettagli per lotto in `LOG.md`). Tre attribuzioni sbagliate già pubblicate trovate e
  corrette durante la verifica, non solo segnalate (Ishiguro, Munro, Murgia), ognuna con redirect
  301 dal vecchio slug. Chiusa su istruzione esplicita dell'utente lasciando aperti, senza
  bloccare: quattro dubbi di attribuzione con evidenza più debole (Weil, Barrie, Maalouf, Collins)
  e 24 citazioni senza un riferimento strutturale verificabile con certezza — limite onesto della
  ricerca web per quei casi specifici, non lavoro interrotto a metà.
- **Fase 4 chiusa (2026-08-28): 40 pagine opera in `/opere/`** — 9 con ≥2 citazioni oggettive in
  archivio (incluso Il Signore degli Anelli, unificato dai 3 titoli-volume già presenti) + 31 del
  canone scolastico italiano con 1 sola citazione, elenco approvato dall'utente prima della
  generazione. Genere fantasy incluso su richiesta esplicita: degli altri titoli fantasy taggati
  solo Tolkien supera la soglia oggettiva, gli altri (inclusi i 3 libri di Harry Potter, opere
  realmente distinte) restano senza pagina dedicata per la regola "1 citazione = pagina citazione
  già pagina opera". Schede editoriali su fatti bibliografici incontrovertibili, senza
  edizione/traduttore forzati dove non verificabili con certezza. `Book` JSON-LD con `@id`
  condiviso tra le citazioni della stessa opera.
- **Fase 5 chiusa (2026-08-28): introduzioni editoriali + 5 raccolte curate.** Testi scritti a mano
  per i 7 temi (234-324 parole) e i 5 generi (104-178 parole), ognuno ancorato a citazioni reali
  dell'archivio (`data/hub_intros.json`); corretto anche un difetto grammaticale preesistente
  sull'H1 dei temi ("Citazioni su vita" → "Citazioni sulla vita"). 5 raccolte pubblicate in
  `/raccolte/` (Libri e scrittura, Il mare, La morte, Frasi brevi, Incipit memorabili), non le 6-8
  indicate in origine: due candidate (amicizia, frasi sul tempo che passa) scartate in curatela per
  non trovare ≥8 citazioni genuinamente pertinenti senza forzare il fit — stesso principio "meglio
  nessuna raccolta che una forzata" della Fase 3. Aggiunti anche gli indici `/opere/` e `/raccolte/`
  mancanti (il primo era stato dimenticato in Fase 4) e completato il gate di indicizzazione della
  Fase 2 (un hub sotto soglia ora entra comunque in sitemap se ha un'introduzione scritta a mano).
- **Schede autore completate per tutti i 193 autori (2026-08-28), Fase 6 in due lotti.** Lotto 1
  (43 autori con ≥2 citazioni, 72-97 parole) e lotto 2 (150 autori con 1 sola citazione, 55-104
  parole — più corte del target 80-120: per gli autori meno documentati non c'erano abbastanza
  fatti verificabili con certezza da aggiungere senza scivolare nel riempitivo, e la precisione ha
  avuto la priorità sulla lunghezza esatta). Effetto: **tutti i 522 URL del sito sono ora
  indicizzabili**, 0 pagine sotto soglia — il gate di indicizzazione della Fase 2/5 ha chiuso il
  cerchio. Gli altri tre punti di Fase 6 (Search Console, Bing/IndexNow, analytics) restano
  bloccati in attesa di azioni dirette dell'utente (account Google/Bing, privacy policy mai
  pubblicata) — non automatizzabili da qui.
- **Home rifatta nella prima schermata (2026-08-30).** Prima si vedevano solo il logo e una riga
  di presentazione: la citazione in evidenza stava sotto la ricerca, fuori schermo su quasi tutti
  i monitor, e la home non offriva nessuna via d'ingresso al catalogo se non scorrere 621 card.
  Ora: **marchio e citazione affiancati** (`.masthead-row`, due colonne da 900px in su; su telefono
  l'ordine è logo → citazione → presentazione, così la citazione arriva subito); la citazione è
  **deterministica sulla data** (`applyOfTheDay()`, hash di `YYYYMMDD` sull'indice delle card) —
  la stessa per tutti nello stesso giorno, quindi condivisibile, mentre "un'altra citazione"
  continua a pescare a caso e cambia l'etichetta in "In evidenza"; **"Esplora l'archivio" risalita**
  da fondo pagina a subito sotto la ricerca; due fasce nuove, **"Ultime aggiunte"** (le 8 più
  recenti per `added`) e **"Dalle raccolte"** (le 3 raccolte con più citazioni, da
  `data/raccolte.json`), generate da `generate_home.py` nei placeholder `{{ULTIME}}` e
  `{{RACCOLTE}}`. Corretta anche l'**intestazione su telefono**: cinque voci più il marchio non
  stanno su una riga e "Citazioni" finiva tagliata fuori dallo schermo senza modo di raggiungerla
  (la barra scorreva con `justify-content: flex-end`, che in LTR nasconde l'inizio) — ora il menu
  prende una riga sua sotto il marchio, che torna visibile. Verificato in browser 1280 e 390,
  chiaro e scuro, zero errori JS.
- **Condividi e "Le mie" (2026-08-30).** Il pannello *Sfondo dell'immagine* sulla pagina citazione
  era sempre visibile: `.share-choice` ha `display: flex`, che batte l'attributo `hidden`, quindi
  premere "Condividi" apriva un pannello già aperto e sembrava non fare nulla. Aggiunta la regola
  `.share-choice[hidden] { display: none }` e portato lo stesso comportamento in due passi anche
  sulla citazione in evidenza della home (prima scaricava subito, senza far scegliere lo sfondo);
  la scelta si richiude quando si cambia citazione. **`/le-mie-sottolineature/` era di sola
  lettura:** ora ogni voce ha *Condividi* (stessa scelta chiaro/scuro) e *Togli la sottolineatura*,
  con *Annulla* perché è l'unica azione distruttiva della pagina. All'apertura le chiavi vecchie
  `autore|titolo` vengono convertite in slug e riscritte nel `localStorage`: senza quella
  conversione togliere una sottolineatura ne avrebbe tolta anche un'altra della stessa opera.
- **Testata della home più alta (2026-08-30).** `padding-top` della pagina da 4.5rem a 2rem (1.25
  su telefono) — la barra fissa in alto è già un margine —, logo da 15rem a 12rem al massimo, fascia
  *Esplora* su di 1.6rem. Segnalato dall'utente: "la parte del logo lascia troppo spazio".
- **Bug dei generatori (2026-08-30):** `generate_quote_pages`, `generate_opera_pages` e
  `generate_raccolte_pages` cancellavano a ogni build l'`index.html` della propria cartella
  (`/citazioni/`, `/opere/`, `/raccolte/`) considerandolo una pagina orfana — lo riscriveva subito
  dopo `generate_index_pages`, quindi il difetto era invisibile in locale ma faceva fallire il
  build in qualunque ambiente senza permesso di cancellazione. Ora l'indice è escluso dalla lista
  degli orfani e un errore di rimozione avvisa invece di interrompere il build.

### Da fare — SEO

**Riferimento:** `SEO.md` contiene l'audit completo del 2026-08-28 — perché si fa ognuna di
queste cose, i numeri su cui si basa, l'architettura target e i comandi pronti per l'agente.
`SEO-KEYWORDS.md` e `data/keywords.json` contengono la mappatura della domanda di ricerca
(Fase 7). `CATALOGO.md` contiene le regole di ampliamento del catalogo — perimetro, requisiti
d'ingresso di una citazione, attribuzione, diritti, equilibrio, piano dei lotti.
Qui sotto c'è il **lavoro operativo**: cosa toccare, in che ordine, e come si verifica
che sia fatto. Se le fonti divergono, `CLAUDE.md` ha la precedenza.

**Come si segna il progresso** (obbligatorio, vale la costituzione): si spunta `[x]` la voce
appena il suo controllo passa, si aggiorna la riga **Stato** qui sotto, e a fase chiusa si sposta
il riassunto della fase nella sezione "Fatto". I lotti di contenuto (fonti, schede, raccolte)
vanno anche in `LOG.md` con il formato in uso. Non spuntare mai una voce "quasi fatta".

**Stato: Fase 7 aperta il 2026-08-28 (mappatura keyword fatta; il secondo export con i semi
"frasi"/"aforismi" richiede l'utente). **Aggiornamento del 2026-08-30 (§7 di SEO-KEYWORDS.md):
pubblicate tutte e sedici le raccolte diventate pubblicabili con la crescita dell'archivio a 621
citazioni — non solo le 6 originariamente elencate in questo file. Dettagli nel punto dedicato più
sotto in questa stessa Fase 7 e in `LOG.md`.** `CATALOGO.md` — Lotti 1 e 2 (amicizia, autori ad alta
domanda) fatti; **Lotto 3 (classici e filosofi per opera, 11 citazioni) e Lotto 4 (canone
scolastico poco coperto, 10 citazioni) fatti il 2026-08-28**, candidati del Lotto 3 mostrati e
approvati dall'utente, Lotto 4 e successivi in autonomia senza chiedere conferma a ogni
passaggio. **Lotto 5 (raccolte quasi pronte) parzialmente fatto il 2026-08-28**: pubblicate le
raccolte "Il cambiamento" (da citazioni già in archivio, nessuna nuova), "I sogni" e "La
tristezza" e "bellezza" (con nuove citazioni verificate). **Lotto 5 completo**: quattro raccolte
pubblicate (cambiamento, sogni, tristezza, bellezza). **Lotto 7 (contemporanei sotto copyright)
fatto il 2026-08-28**: Bukowski e Camilleri, 4 citazioni ciascuno, candidati mostrati e approvati
dall'utente; Sarah J. Maas e Leigh Bardugo scartati di nuovo, nessuna fonte con capitolo/pagina
verificabile. **Lotto 6 fatto il 2026-08-28** (8 citazioni): guerra (Remarque, Hemingway), animali
(Jack London), musica (Nietzsche), natura (Emerson), pace (Kant), lavoro (Primo Levi),
infanzia (Proust). Restano aperti solo montagna e figli, nessun candidato solido trovato con
lo stesso rigore — da riprendere in un lotto futuro. **Aggiornamento del 2026-09-01**: musica
portata da 1 a 8 citazioni pertinenti (Baricco, Süskind, Hornby, Verlaine, Hoffmann — tre autori
nuovi in archivio) e raccolta "Musica" pubblicata (27/27); figli coperto a parte dalla raccolta SEO
omonima del 2026-08-30; **montagna chiuso lo stesso giorno**: Buzzati e Cognetti portati a 4
citazioni, Mario Rigoni Stern e John Muir aggiunti ex novo (7 citazioni). **Il Lotto 6 originale è
ora coperto per intero** su tutti i temi segnalati. **Lotto 3 chiuso del tutto il 2026-09-01**:
Epitteto e Boezio, ultimi due rimasti a 2 citazioni, portati a 4 ciascuno — filosofia e classici non
narrativi restano al 5% dell'archivio, ben sotto il tetto del 15%. Dettagli in `LOG.md`.
**Approfondimento avviato il 2026-08-28**
(punto 5 di CATALOGO.md, portare autori da 1 a 3 citazioni): 24 autori finora portati da 1 a 2
citazioni (Cervantes, Machiavelli, Austen, Boccaccio, Charlotte Brontë, Balzac, Voltaire,
Stevenson, Collodi, Omero, Pascoli, Sant'Agostino, Cicerone, Conrad, Stoker, George Eliot,
Allende, Buzzati, Fenoglio, Vittorini, Carlo Levi, Ammaniti, Blixen, Veronesi, Hurston, Canetti,
Szymborska, Heaney, Ondaatje, Zadie Smith, Coates, Atwood, Marilynne Robinson, Günter Grass,
Frank Herbert, Ray Bradbury, Tabucchi, Erri De Luca, Moravia, Silone, McEwan, Hosseini, Amado,
Aldous Huxley, Naguib Mahfouz, Arthur Conan Doyle, Emily Brontë, Charles Baudelaire, Francesco
Petrarca, Boezio, Gustave Flaubert, Mark Twain, Jules Verne, Thomas Hardy, Stendhal, Rainer
Maria Rilke, Arthur Schopenhauer, Epitteto, Jack London, Kurt Vonnegut, Pier Paolo Pasolini,
F. Scott Fitzgerald, Sylvia Plath, Virgilio, Fernando Pessoa, Boris Pasternak, Stefan Zweig,
Vittorio Alfieri, Marguerite Yourcenar, Giuseppe Tomasi di Lampedusa, Nikolaj Gogol', J.D.
Salinger, Carlo Goldoni, Anton Čechov, Ippolito Nievo, Umberto Saba, Daphne du Maurier,
Giorgio Bassani, Anna Maria Ortese, Salvatore Quasimodo, Erich Maria Remarque, Louisa May
Alcott, Lucy Maud Montgomery, Harper Lee, Sibilla Aleramo, Simone Weil, Goliarda Sapienza,
Michael Ende, Neil Gaiman, Paulo Coelho, Dacia Maraini, Mary Shelley, C.S. Lewis, Federico
García Lorca, Terry Pratchett, Philip Roth, Don DeLillo, Joan Didion, Alba de Céspedes,
Arundhati Roy, Suzanne Collins, Ursula K. Le Guin, Anne Frank, Doris Lessing, Curzio Malaparte,
Paolo Cognetti, Immanuel Kant, Michela Murgia, Leonardo Sciascia, Mario Vargas Llosa, H.G.
Wells, Truman Capote, Saul Bellow, William Golding, J.M. Coetzee);
ne restano 35 con una sola. **Bacino di candidati facilmente reperibili esaurito il
2026-08-29**: la maggior parte degli autori rimasti con una sola citazione non ha alcuna
sezione Citazioni utilizzabile su Wikiquote (solo incipit, o nessun numero di pagina/locus
verificabile). **Pivot a nuovi autori il 2026-08-29** (istruzione permanente già data:
"una volta completata anche quella, aggiungine di nuove"): archivio passato da 220 a 232
autori con l'aggiunta di E.M. Forster, T.S. Eliot, Agatha Christie, Rabindranath Tagore,
Bertolt Brecht, Iris Murdoch, Knut Hamsun, Anaïs Nin, Edith Wharton, Guy de Maupassant,
Nathaniel Hawthorne, Henry James, D.H. Lawrence, George Bernard Shaw, Henrik Ibsen, Alfred
Tennyson (ciascuno con una citazione, quindi sotto soglia di indicizzazione). Archivio a
236 autori, 463 citazioni. **Alternanza nuovi autori/approfondimento avviata**
(CATALOGO.md: "approfondire vale più che allargare"): E.M. Forster, Viktor E. Frankl, Guy
de Maupassant, Nathaniel Hawthorne portati da 1 a 2 citazioni; poi due nuovi autori,
Pearl S. Buck e Sinclair Lewis. Poi approfondimento: Agatha Christie (Dieci piccoli
indiani → +La sagra del delitto) e Bertolt Brecht (Madre Courage e i suoi figli →
+L'opera da tre soldi) portati da 1 a 2 citazioni. Poi due nuovi autori: Émile
Zola e Hans Christian Andersen. Poi approfondimento: Isaac Asimov e James Baldwin
portati da 1 a 2 citazioni. Poi due nuovi autori: Roald Dahl e Clarice Lispector. Poi un lotto misto: Douglas Adams (approfondimento,
1 a 2 citazioni) e Astrid Lindgren (nuovo autore). Poi approfondimento: Salman
Rushdie e Chimamanda Ngozi Adichie portati da 1 a 2 citazioni. Poi due nuovi
autori: Hannah Arendt e Anna Achmatova. Poi approfondimento: Roberto Bolaño e
Olga Tokarczuk portati da 1 a 2 citazioni. Poi due nuovi autori: Susan Sontag e
Wole Soyinka. Poi approfondimento: Amos Oz e Herta Müller portati da 1 a 2
citazioni. Poi due nuovi autori: Michel Houellebecq e Zbigniew Herbert. Poi
approfondimento: Chinua Achebe e Marguerite Duras portati da 1 a 2 citazioni.
Poi due nuovi autori: Maya Angelou e Audre Lorde. Poi approfondimento: Iris
Murdoch e Knut Hamsun portati da 1 a 2 citazioni. **Correzione di rotta del
2026-08-30 (CATALOGO.md §7, decisa da una sessione concorrente): stop agli
autori nuovi, si portano a 4 citazioni gli autori già in archivio con più
domanda di ricerca (`data/keywords.json`), precedenza alle opere anteriori al
Novecento.** Primo lotto sotto la nuova regola: Dante Alighieri, Victor Hugo,
Voltaire, Niccolò Machiavelli, Mark Twain, Jane Austen portati a **4 citazioni
ciascuno**. Corretto anche l'errore aperto sul Piccolo Principe (due citazioni
con lo stesso locus "capitolo XXI", ora distinte con la pagina). Secondo lotto:
Gabriele D'Annunzio, Cesare Pavese, Luigi Pirandello, Alda Merini, Primo Levi,
Pier Paolo Pasolini portati anch'essi a **4 citazioni ciascuno**. Terzo lotto:
Marco Aurelio, Virginia Woolf, Hermann Hesse, Pablo Neruda, Toni Morrison,
Michela Murgia, Paulo Coelho portati anch'essi a **4 citazioni ciascuno**.
Quarto lotto: Ernest Hemingway, Charles Baudelaire, Fernando Pessoa, Anne
Frank, Umberto Eco, Lev Tolstoj portati anch'essi a **4 citazioni ciascuno**.
Quinto lotto: Haruki Murakami, George Orwell, Emily Dickinson, Khalil Gibran,
Jean-Paul Sartre, Jorge Luis Borges portati anch'essi a **4 citazioni
ciascuno**. Sesto lotto: Giuseppe Ungaretti, Edgar Allan Poe, Marcel Proust,
David Foster Wallace, Ugo Foscolo, Francesco Petrarca portati anch'essi a
**4 citazioni ciascuno**. Settimo lotto: Douglas Adams, Erri De Luca, José
Saramago, Italo Svevo, Simone de Beauvoir portati anch'essi a **4 citazioni
ciascuno**. Ottavo lotto: Zadie Smith, Walt Whitman, Giovanni Verga, Isabel
Allende, Gustave Flaubert portati anch'essi a **4 citazioni ciascuno**.
Nono lotto: Alessandro Manzoni, Antoine de Saint-Exupéry, Giovanni Pascoli,
Virgilio, Rainer Maria Rilke, Leonardo Sciascia portati anch'essi a **4
citazioni ciascuno**. Decimo lotto: Jack Kerouac (da 1 a 4), Isaac Asimov,
Elsa Morante, Grazia Deledda, Philip Roth portati a **4 citazioni ciascuno**.
Undicesimo lotto: Milan Kundera, Alberto Moravia, Sibilla Aleramo, Sylvia
Plath, Simone Weil portati anch'essi a **4 citazioni ciascuno**. Dodicesimo
lotto: Goliarda Sapienza, Wisława Szymborska, Antonio Tabucchi, Natalia
Ginzburg, Charles Dickens portati anch'essi a **4 citazioni ciascuno**.
Archivio a 251 autori, 621 citazioni, 46 con una sola citazione, 83 con tre o
più. Lavoro da proseguire senza chiedere conferma, seguendo la nuova regola:
nessun autore nuovo, si chiude a 4 chi ha più domanda di ricerca
citazioni una volta esaurito, **anche per ore senza il controllo dell'utente** (istruzione del
2026-08-28). Script di inserimento aggiornato: rifiuta citazioni con `source_locus` vuoto o
"non indicato" — **ma "incipit" (o una descrizione equivalente della posizione, es. "inciso
nell'armadio della protagonista") è un locus valido di per sé**, non serve un numero di pagina
per l'apertura di un libro: non scartare candidati-incipit solo per mancanza di pagina. **Bug
corretto il 2026-08-29 in `tools/build.py`** (non introdotto da questa sessione, probabile
sessione concorrente): `gh.main()` girava prima che gli slug delle citazioni nuove fossero
salvati su `slugs.json`, quindi la build falliva sempre dopo ogni lotto — vedi LOG.md. Archivio
a 467 citazioni, 238
autori. **Deploy sospeso su richiesta
dell'utente**:
lavoro salvato in commit locali, nessun push fino a nuova indicazione — verificare `git log
origin/main..HEAD` prima di assumere che il sito pubblicato rifletta lo stato del repo.
Fase 0, Fase 1, Fase 2, Fase 3, Fase 4 e Fase 5 completate e live su sottolineature.it
(deploy Vercel confermato il 2026-08-28). Fase 6: schede autore fatte per tutti gli autori in
archivio, tutti gli URL del sito indicizzabili (0 sotto soglia — il numero esatto cresce con
l'archivio, verificarlo nel rapporto di `build.py`); il resto della fase (Search Console,
Bing/IndexNow, analytics) è bloccato in attesa di azioni dell'utente — non automatizzabile da qui,
vedi sezione Fase 6. Terminato il lavoro di piattaforma, **la Fase 1 (aggiungere citazioni) resta
aperta senza un traguardo fisso**: lotti post-roadmap dal 2026-08-28, uno via l'altro senza
fermarsi a chiedere conferma (istruzione permanente, vedi memoria), dettagli e conteggio aggiornato
in `LOG.md`. Fase 3 chiusa: 232/256
citazioni con fonte (90%, locus e/o
edizione/traduttore verificati, 34 lotti committati e pushati il 2026-08-28, dettagli per lotto in
`LOG.md`). Le 24 rimaste sono state cercate almeno una volta (molte due) senza trovare un
riferimento strutturale verificabile con certezza — non un lavoro interrotto a metà, ma il limite
onesto di quanto è verificabile via ricerca web per queste citazioni specifiche; chiusa così su
istruzione esplicita dell'utente, si può riprendere in un lotto dedicato solo se richiesto
esplicitamente in futuro.

Fase 4 completata il 2026-08-28: 40 pagine opera in `/opere/`, elenco approvato dall'utente prima
della generazione (canone scolastico + genere fantasy su richiesta esplicita). Dettagli nella
sezione Fase 4 qui sotto.

Fase 5 completata il 2026-08-28, su istruzione "Vai": introduzioni editoriali per i 7 temi e i 5
generi, 5 raccolte curate pubblicate (`/raccolte/`, non 6-8 come da indicazione iniziale — due
candidate scartate per mancanza di ≥8 citazioni genuinamente pertinenti, stesso principio di
rigore della Fase 3). Dettagli nella sezione Fase 5 qui sotto.

Fase 6, schede autore completate il 2026-08-28 in due lotti su istruzione "vai": lotto 1 (43
autori con ≥2 citazioni) e lotto 2 (i restanti 150 con 1 sola citazione), che hanno portato gli
autori indicizzabili da 13 a 193/193 — l'intero sito, 522 URL, è ora indicizzabile senza eccezioni.
Gli altri tre punti della fase (Search Console, Bing/IndexNow, analytics) restano bloccati: servono
rispettivamente l'account Google dell'utente, l'account Bing dell'utente, e la privacy policy del
sito (mai pubblicata, servono i dati del titolare) — nessuno dei tre è qualcosa che si possa fare
in autonomia da qui. Dettagli nella sezione Fase 6 qui sotto.

Nuovi lotti di citazioni post-roadmap, iniziati il 2026-08-28 su richiesta esplicita "aggiungi
nuove citazioni... dando priorità alla correttezza" e proseguiti in autonomia, un lotto via
l'altro, su istruzione "Continua ogni volta che finisci un lotto" (**vedi anche la memoria
permanente** `feedback_sottolineature_lotti_autonomi.md`: non fermarsi a chiedere il via libera tra
un lotto e l'altro, restando comunque fermo tutto il resto del rigore di verifica). Ogni lotto:
autori mai presenti in archivio, fonti verificate nell'ordine Wikisource > Wikiquote con
riferimento esplicito a capitolo/edizione > due fonti indipendenti concordanti, scheda autore
scritta per ogni nuovo nome così tutto l'archivio resta indicizzabile, scarti sempre motivati.
**Dettagli di ogni lotto — chi è stato aggiunto, chi scartato e perché, quali covertine sostituite
per mismatch di lingua o edizione — sono in `LOG.md`, una voce per lotto**: qui in CLAUDE.md non si
tiene più il dettaglio lotto per lotto, solo lo stato aggregato. Lotto 1: Omero, Virgilio, Marco
Aurelio, William Golding, Ralph Waldo Emerson, Olga Tokarczuk. Lotto 2: Nikolaj Gogol', Dacia
Maraini, Niccolò Ammaniti, George Eliot, Ralph Ellison — in quest'ultimo corretto anche un difetto
di `generate_quote_pages.py` (il link alla fonte diceva sempre "Testo su Wikisource" anche quando
la fonte era Wikiquote).

Tre correzioni di attribuzione fatte durante la verifica (non solo trovate, anche corrette e
pubblicate): Kazuo Ishiguro ("Quando eravamo orfani" → "Non lasciarmi"), Alice Munro ("La vista da
Castle Rock" → "Nemico, amico, amante..."), Michela Murgia ("Accabadora" → "Chirù") — ognuna con
redirect 301 dal vecchio URL, verificata su due ricerche indipendenti prima di correggere.

Quattro dubbi ancora aperti, segnalati in `LOG.md` con la ragione ma **non corretti** (evidenza
più debole delle tre correzioni sopra, serve una verifica diretta sul testo prima di agire):
Simone Weil ("L'ombra e la grazia" — potrebbe essere una lettera del 1942, non il libro), J.M.
Barrie ("Solo chi sogna può volare" — potrebbe essere del film Disney, non del romanzo), Amin
Maalouf ("In fondo all'Atlantico c'è un libro" — potrebbe appartenere a "Il periplo di
Baldassarre"), Suzanne Collins ("Che i giochi abbiano inizio" — la fonte trovata è del film, non
confermata nel romanzo).

Prossimo passo: il lavoro automatizzabile della roadmap SEO è esaurito, quindi la Fase 1
(aggiungere citazioni, senza un traguardo fisso) resta il lavoro di fondo di default — si continua
lotto dopo lotto in autonomia (istruzione permanente dell'utente, 2026-08-28), senza fermarsi a
chiedere il via libera tra un lotto e l'altro. Se richiesto esplicitamente: risolvere i quattro
dubbi aperti di Fase 3, ritentare le 24
citazioni storiche rimaste con fonti diverse da quelle già cercate, ampliare le raccolte quando
l'archivio crescerà abbastanza da sostenere le candidate scartate (amicizia, tempo che passa) o
nuove, oppure — quando l'utente vorrà occuparsene di persona — Search Console, Bing Webmaster Tools
e privacy policy, i tre punti di Fase 6 bloccati in attesa sua.**

Fase 0 chiusa il 2026-08-28: `vercel.json` (cleanUrls, trailingSlash, redirect host www/vercel.app,
cache su `/assets/`), `tools/slugs.json` congela i 256 slug citazione + 193 slug autore esistenti
(i generatori ora li leggono, non li ricalcolano), `tools/redirects.json` pronto per i 301 futuri,
`assets/site.css` estrae il CSS comune dai 463 file generati, link interni puliti ovunque
(generatori + index.html/metodo.html/404.html scritti a mano), navigazione di sito in testa a ogni
pagina generata (solo Citazioni · Metodo per ora: niente link a /temi/ /generi/ /autori/, quelle
pagine indice sono della Fase 2 e linkarle prima avrebbe creato link morti), preconnect +
width/height sulle copertine delle pagine citazione. Verificato con un crawl locale su 6330 link
interni (zero rotti) e controllo visivo chiaro/scuro/mobile su 5 pagine campione. Dettagli completi
del comando eseguito in `SEO.md` §9.1.

Fase 1 chiusa il 2026-08-28 (dettagli e scostamenti dal testo originale nella sezione qui sotto):
H1 = testo della citazione su tutte le 256 pagine, struttura `<figure><blockquote><figcaption>`,
`<title>` distintivo con incipit (0 duplicati, verificato da `build.py`), briciola di pane visibile
a 3 livelli (non 4: le pagine `/autori/` e `/opere/` non esistono ancora), JSON-LD `@graph` con
`@id` collegati (senza `sameAs`, mai verificato manualmente), `fetchpriority="high"` sulla copertina
LCP, 256 immagini OG 1200×630 generate con Pillow (non Playwright) via il nuovo
`tools/generate_og_images.py` integrato in `build.py`, correlate arricchite con sezione "stesso
tema" oltre a "stesso autore". `build.py` ora fallisce il build se manca un H1, un title è duplicato
o un'immagine OG non è stata generata. Non ancora fatto: test dei risultati strutturati di Google e
misura reale di LCP (nessun ambiente di misura disponibile in locale).

**Decisioni già prese con l'utente il 2026-08-28, da non rimettere in discussione:**
teaser in home con il contesto esclusivo della pagina citazione; migrazione a URL puliti con 301;
investimento editoriale su tutti e quattro i fronti (fonte verificabile, pagine opera, raccolte,
schede autore). Le tre alternative scartate sono elencate in `SEO.md`.

**Diagnosi in tre righe:** 463 URL per 256 citazioni, con ogni frase e il suo contesto replicati su
4-5 pagine; la home da 313 KB contiene l'intero archivio ed è quindi un superset di ogni pagina
figlia; le 256 pagine citazione non hanno `<h1>`. 150 autori su 193 hanno una sola citazione,
242 opere su 249 idem, solo 13 autori arrivano a 3 citazioni.

---

#### Fase 0 — Fondamenta tecniche (nessun contenuto nuovo, tutto automatizzabile)

- [ ] **`vercel.json`** alla radice con `"cleanUrls": true`, `"trailingSlash": true`, array
      `redirects` (vuoto all'inizio, lo riempie `build.py`) e header `Cache-Control:
      public, max-age=31536000, immutable` su `/assets/(.*)`.
      Nota: `cleanUrls` + `trailingSlash` servono `citazioni/foo.html` su `/citazioni/foo/` e
      rimandano i vecchi indirizzi con un 308 permanente **senza rinominare nessun file** — la
      migrazione tocca solo i link interni, non la struttura del repo.
- [x] **Host canonico `www`, completato il 2026-10-05:** redirect permanente 308 da `www`
      all'apice configurato sul dominio Vercel, con percorso e query preservati.
- [x] **Alias di progetto `sottolineature.vercel.app`, completato il 2026-10-05:** era pubblico
      con HTTP 200; ora reindirizza con 308 all'apice conservando percorso e query. I deployment
      URL specifici restano protetti e non vanno confusi con questo alias stabile.
- [ ] **Link interni** — da correggere **nei generatori in `tools/`, mai a mano sui file generati**:
      `../index.html` → `/` (sono 512 occorrenze), `index.html#slug` → `/#slug`,
      `metodo.html` → `/metodo/`, `../autori/x.html` → `/autori/x/`, e così per temi e generi.
- [ ] **`tools/slugs.json`** — generarlo **una volta sola** dallo stato attuale, congelando gli
      slug esistenti così come sono, **inclusi i 7 con suffisso `-2`**. Chiave:
      `autore|titolo|prime 6 parole della frase`. Da qui in avanti gli slug si **leggono**, non si
      ricalcolano: oggi il suffisso numerico dipende dall'ordine delle card in `index.html`, quindi
      togliendo una citazione la successiva cambierebbe URL in silenzio.
      Per le citazioni nuove su un'opera già presente lo schema è
      `<autore>-<titolo>-<3 parole significative dell'incipit>`, mai un numero.
      **Non rinominare gli slug esistenti**: il beneficio è estetico, il rischio è reale.
- [ ] **`tools/redirects.json`** — ogni cambio di slug ci scrive dentro un 301 e `build.py` lo
      riversa in `vercel.json`. Uno slug non si cancella mai.
- [ ] **`/assets/site.css`** — estrarre il blocco `:root`/card/tema oggi ripetuto inline in 463
      file (~7 KB ciascuno). `index.html` può tenere il suo inline, è l'unica pagina che ci guadagna.
- [ ] **Navigazione di sito** in testa a ogni pagina generata: *Citazioni · Temi · Generi ·
      Autori · Metodo*. Oggi le pagine interne sono cul-de-sac con un solo link di ritorno.
- [ ] **Copertine:** `<link rel="preconnect" href="https://covers.openlibrary.org">` su tutte le
      pagine con copertine, e `width`/`height` espliciti su ogni `<img class="card-cover">`
      (oggi mancano: spostamento del layout garantito).

**Controllo di accettazione:** `/citazioni/george-orwell-1984/` risponde 200 e
`/citazioni/george-orwell-1984.html` risponde 308 verso di essa; `grep -r "index.html"` sui file
generati torna a zero; la sitemap contiene solo URL puliti; un crawl locale
(`python3 -m http.server` + script che segue tutti gli href) non trova nessun link rotto.

#### Fase 1 — Da frammento a documento: le 256 pagine citazione

Tutto dentro `tools/generate_quote_pages.py`.

- [x] **`<h1>` = il testo della citazione.** È il difetto tecnico più grave del sito, ripetuto 256
      volte: oggi la frase sta in un `<p class="card-quote">` e la pagina non ha nessun H1.
      Se la frase supera i 200 caratteri: H1 = incipit troncato a parola intera + `…`, testo
      integrale sotto.
- [x] **Semantica della citazione:**
      `<figure><blockquote><p>…</p></blockquote><figcaption>— <a>Autore</a>, <cite>Titolo</cite>
      · anno</figcaption></figure>`.
- [x] **`<title>` distintivo:** `«{incipit ~45 caratteri}…» — {Autore}, {Opera}`.
      Oggi le due citazioni dalla stessa opera hanno title identici
      (`George Orwell — 1984 | Sottolineature` per entrambe).
- [x] **`<meta description>`** senza duplicati: frase completa se breve, altrimenti frase troncata
      + prima riga di contesto.
- [x] **Briciola di pane visibile** — implementata come `Sottolineature › {Autore} ›
      {incipit troncato}`, **senza** i livelli "Autori" e "Opera" previsti dalla spec originale:
      `/autori/` (hub) è Fase 2 e `/opere/<slug>/` è Fase 4, nessuna delle due esiste ancora oggi.
      Linkarle prima avrebbe creato link morti — stessa regola già applicata al site-nav in Fase 0.
      Da estendere a 4 livelli quando quelle pagine esisteranno.
- [x] **JSON-LD in `@graph`** con `@id` collegati, al posto dei due oggetti scollegati attuali:
      `WebPage` → `Quotation` (`isPartOf` verso il `Book`, `creator` verso la `Person`) → `Book`
      (`name`, `author`, `datePublished`) → `Person` → `BreadcrumbList`.
      `sameAs` verso Wikipedia/Wikidata **non aggiunto**: nessun link è stato aperto e verificato
      persona-per-persona per i 193 autori, quindi si è preferito ometterlo piuttosto che rischiare
      un `sameAs` sbagliato. Da fare come lotto separato, con verifica manuale.
- [x] **Immagine LCP:** sulla pagina citazione la copertina è l'elemento LCP e oggi ha
      `loading="lazy"`. Tolto il lazy, aggiunto `fetchpriority="high"` e le dimensioni.
- [x] **Immagine social per citazione:** 256 PNG 1200×630 generati in `/assets/og/<slug>.png`,
      puntati da `og:image`/`twitter:image`. Riusa la stessa composizione (virgolette dorate,
      citazione in corsivo, autore, opera, url) del canvas di condivisione in `index.html`, ma
      **con Pillow invece di Playwright**: `tools/generate_og_images.py`, integrato in `build.py`
      (rigenera solo le immagini più vecchie di `data/citazioni.json`, fallisce il build se ne manca una).
      Scelta deliberata — stesso strumento già usato per `og-banner.png` in questo repo, zero
      dipendenze nuove da scaricare, stesso risultato visivo. Verificato a occhio sulla citazione
      più lunga del sito (485 caratteri) e su un caso breve, nessun overflow del frame.
- [x] **Correlate più ricche:** stesso autore e stesso tema, con sezioni separate ed etichettate
      (`Altre citazioni di {Autore}`, `Altre citazioni su {Tema}`). "Stessa opera" come terza
      categoria distinta non è stata aggiunta: 242 opere su 249 hanno una sola citazione in
      archivio, quindi in pratica coinciderebbe quasi sempre con "stesso autore" — nessun valore
      aggiunto per l'utente in questo dataset.

**Controllo di accettazione:** H1 presente su tutte e 256 (verificato via `build.py`, che ora fallisce
il build se manca); `build.py` non segnala title o description duplicati (0/0) né immagini OG mancanti;
verificato in browser su una pagina campione (Dante) in chiaro/scuro/mobile, console pulita, JSON-LD
valido (`JSON.parse` sul blocco `ld+json`). Non ancora fatto: validazione con il test dei risultati
strutturati di Google su 5 pagine campione e misura di LCP reale sotto i 2,5 s (richiede un ambiente
di misura che non ho qui in locale).

#### Fase 2 — De-duplicazione e gate di indicizzazione

- [x] **Togliere `card-context` dall'HTML pubblicato** di home, hub tema/genere/autore e correlate.
      Il contesto resta esclusivo di `/citazioni/<slug>/`. Gli hub e le correlate non l'hanno mai
      pubblicato (verificato via grep su `generate_hub_pages.py`/`generate_quote_pages.py` prima di
      partire); l'unico punto reale era la home, che mostrava tutti i 256 contesti in linea.
      **Nodo architetturale, risolto il 2026-08-28 con ok esplicito dell'utente:** `index.html` era
      sia la fonte scritta a mano sia il file servito su `/`, quindi non si poteva escludere il
      contesto dall'output senza toccare la fonte. Scelta fatta: **refactor dati completo**. Le 256
      citazioni sono ora in `data/citazioni.json` (fonte di verità, un oggetto per citazione,
      ordine di visualizzazione preservato), `templates/home_template.html` porta la parte fissa
      (header/filtri/script/footer) e `tools/generate_home.py` genera `index.html` a ogni build —
      esattamente come già succedeva per `citazioni/`, `temi/`, `generi/`, `autori/`. Nuovo flusso
      di lavoro per le citazioni: si edita `data/citazioni.json`, non più `index.html` a mano.
      Verificato: diff byte-per-byte prima/dopo su tutte le pagine generate (citazioni, hub, OG) —
      zero differenze, il refactor è a costo zero per tutto ciò che non è la home; su `index.html`
      il diff mostra solo la rimozione del contesto e l'encoding delle virgolette (`'` → `&#x27;`,
      innocuo, già lo standard usato da `generate_quote_pages.py`). Corretti anche due contatori
      statici disallineati trovati per errore durante il refactor (footer "253" e paragrafo
      introduttivo "Duecentocinquantatré", entrambi fermi a un conteggio vecchio): ora calcolati
      dinamicamente da `len(quotes)`, incluso un numero-in-lettere italiano generato da
      `italian_number_words()` in `generate_home.py`. Verificato in browser chiaro/scuro/mobile,
      ricerca e filtri funzionanti (dipendono solo da quote/autore/titolo, mai dal contesto).
- [x] **Gate di indicizzazione in `build.py`:** un hub (tema/genere/autore) è indicizzabile solo se
      ha **≥ 3 citazioni** (soglia scelta, in `MIN_INDEXABLE_QUOTES` in `generate_hub_pages.py`;
      la seconda condizione — ≥ 80 parole di testo editoriale — non si applica ancora a nessun hub,
      nessuno ha ancora un'introduzione scritta a mano, è un aggancio per la Fase 5/6). Sotto soglia:
      `<meta name="robots" content="noindex,follow">` in testa e fuori da `sitemap.xml`, ma il file
      resta generato e linkato (percorso di scansione). Risultato reale dopo il build: **13/193
      pagine autore indicizzabili, 180 in noindex** — esattamente l'effetto previsto in questo
      documento prima di partire. Temi (7/7) e generi (5/5) restano tutti indicizzabili, hanno
      sempre più di 3 citazioni.
- [x] **`<lastmod>` in sitemap** — campo `added` (`YYYY-MM-DD` o `null`) in `data/citazioni.json`,
      ricostruito da `LOG.md` con un matching a doppia chiave (autore **e** titolo devono comparire
      insieme, non uno dei due) contro le righe `— added N quotes (total now T) — aggiunte citazioni
      di ...`; le righe "aggiunto contesto retroattivo" o "recupero copertine" non contano come
      aggiunta. Risultato: **155/256 citazioni datate con certezza**, le altre 101 restano senza
      data (nessuna inventata) — sono per lo più il nucleo iniziale del sito, aggiunto prima che
      `LOG.md` tracciasse ogni lotto in modo identificabile riga per riga. Un conflitto vero trovato
      e risolto durante lo sviluppo: uno script di prima versione assegnava a Toni Morrison (Sula)
      la data 2026-08-18 (recupero copertine) invece di 2026-08-17 (aggiunta reale) perché il
      troncamento del testo del lotto si fermava alla parola sbagliata — corretto troncando sempre
      al primo punto e virgola della riga, che separa in modo affidabile "aggiunte" da tutto il
      resto in ogni riga di `LOG.md`.
- [x] **`/feed.xml`** — `tools/generate_feed.py`, le 20 citazioni con `added` più recente (fra le
      155 datate), linkato dalla home con `<link rel="alternate" type="application/rss+xml">`.
- [x] **JSON-LD `WebSite` + `SearchAction`** sulla home con `/?q={search_term_string}` (statico in
      `templates/home_template.html`, non cambia a ogni build), e il JS della home legge `?q=` al
      caricamento, precompila `searchInput` e chiama `applyFilters()` — verificato in browser su
      `/?q=Camus`: filtra correttamente alle 4 citazioni di Albert Camus.
- [x] **`ItemList`/`CollectionPage`** su ogni hub tema/genere/autore (`generate_hub_pages.py`) e su
      ognuna delle nuove pagine indice (sotto), con gli elementi in ordine e `@id` verso il
      `WebSite` della home. Validato: `JSON.parse` su tutti i blocchi `ld+json` generati.
- [x] **Pagine indice mancanti**, prima vicoli ciechi — `tools/generate_index_pages.py`:
      `/citazioni/` paginato 30 per pagina (9 pagine per 256 citazioni), ognuna self-canonical con
      `rel="prev"`/`rel="next"`; `/autori/` A-Z con conteggio per autore (elenca anche i 180 autori
      la cui pagina singola è in noindex — resta il percorso per raggiungerli); `/temi/`, `/generi/`
      con conteggio per hub. Tutte e quattro sempre indicizzabili (sono indici di navigazione, non
      soggetti al gate sopra). Verificato con un crawl locale su 734 link interni unici (zero rotti)
      e controllo visivo su `/citazioni/`, `/autori/`.
- [x] **Rapporto di fine build** in `build.py`: URL totali generati vs URL indicizzabili (con la
      differenza spiegata: hub sotto soglia), title duplicati, description duplicate, pagine senza
      H1, citazioni con data nota, citazioni con blocco fonte (0/256, Fase 3 non iniziata), immagini
      OG. **Il build fallisce** (`SystemExit(1)`) su title duplicato, H1 mancante o immagine OG
      mancante — invariato da Fase 1, esteso ma non indebolito.
      *Non implementato:* il conteggio "slug nuovi" e "301 aggiunti" del testo originale — il
      secondo è già coperto da "Redirect in vercel.json" nel rapporto esistente, il primo non
      sembrava aggiungere informazione utile oltre a quello che `slugs.json aggiornato` già stampa
      quando succede.

**Controllo di accettazione:** verificato — `grep -rl 'card-context'` sui file HTML pubblicati
restituisce solo i file in `citazioni/` (un risultato per citazione, mai su home/hub/correlate); il
rapporto di `build.py` mostra URL indicizzabili (295) < URL totali (475) con la differenza spiegata
(180 hub sotto soglia); la sitemap contiene solo i 295 URL indicizzabili.

#### Fase 3 — Fonte verificabile su ogni citazione *(il lavoro che vale di più)*

È l'unico contenuto che nessun aggregatore italiano ha, è quello che `metodo.html` già promette,
ed è la ragione per cui un motore di ricerca e un insegnante dovrebbero preferire questa pagina.

- [x] Blocco `<p class="card-source">` su ogni citazione: **edizione di riferimento,
      capitolo/parte/atto/verso, traduttore quando il testo è tradotto, collegamento a Wikisource
      o alla fonte primaria dove esiste.** Nel JSON-LD: `Quotation.citation`/`Quotation.sameAs`
      (verso il link esterno) e `Book.translator` (solo se noto) arricchiti. Implementato in
      `generate_quote_pages.py`, campi `source_edition`/`source_locus`/`source_translator`/
      `source_url` in `data/citazioni.json` (vuoti di default, mai un placeholder inventato).
- [x] Si lavora a **lotti di 15** (variabile secondo coerenza del lotto, come già per i contesti in
      `LOG.md`), con le regole di verifica già scritte più sopra in questo documento. **Se il
      riferimento non è stabilibile con certezza il campo resta vuoto** e lo scarto si annota con
      la ragione: su un sito che si presenta come verificato a mano, una fonte sbagliata è molto
      peggio di una fonte assente. **Chiusa il 2026-08-28 — 232/256 citazioni con fonte (90%), 34
      lotti chiusi e pushati** (dettagli per lotto in `LOG.md`). Lotto 1 (19
      citazioni): tutti i classici italiani di pubblico dominio con testo su Wikisource, trovate e
      corrette anche due discrepanze di wording rispetto alla fonte primaria (Boccaccio,
      Machiavelli) — la correttezza del testo viene prima della fonte che lo accompagna. Lotti 2-3:
      locus dedotto da contesto già verificato in lotti precedenti. Lotti 4-34: ricerca nuova via
      web, locus e/o edizione/traduttore solo quando verificabili con certezza. Durante la verifica
      sono emerse **tre attribuzioni sbagliate già pubblicate**, trovate e corrette (non solo
      segnalate): Ishiguro, Munro, Murgia — ognuna con redirect 301 dal vecchio slug, verificata su
      due ricerche indipendenti prima di correggere. **Quattro dubbi restano aperti**, segnalati in
      `LOG.md` ma non corretti perché l'evidenza è più debole (serve verifica diretta sul testo):
      Weil, Barrie, Maalouf, Collins (Hunger Games). Le **24 citazioni rimaste senza fonte** sono
      state cercate due o tre volte ciascuna, con angoli diversi, senza trovare un riferimento
      verificabile con certezza — limite onesto della ricerca web per questi casi specifici (spesso
      opere senza capitoli numerati, o citazioni troppo brevi/diffuse per essere ricondotte a un
      punto preciso del testo), non lavoro interrotto a metà. **Chiusa così su istruzione esplicita
      dell'utente** ("Chiudi la fase 3. Se ci sono dubbi procedi oltre", 2026-08-28): i quattro dubbi
      e le 24 citazioni senza fonte restano permanentemente aperti/segnalati, non bloccano la
      chiusura della fase, e non vanno ripresi se non su richiesta esplicita futura.
- [x] Ordine dei lotti: prima le opere di pubblico dominio con testo integrale su Wikisource
      (Dante, Manzoni, Leopardi, Verga, Pirandello, Shakespeare in traduzione), dove la verifica è
      rapida e il collegamento esterno è di qualità — fatto nel lotto 1.
- [x] Il blocco fonte va in `data/citazioni.json` (fonte di verità dalla Fase 2) e propagato dai
      generatori **solo** alla pagina citazione, mai agli hub. Dopo ogni lotto: `python3
      tools/build.py`, controllo che nessuna fonte sia finita per errore su due citazioni diverse
      (stessa trappola già vista con i contesti duplicati), riga in `LOG.md`, commit. Meccanismo
      implementato e verificato su 34 lotti, incluso il controllo duplicati (avviso non bloccante,
      vedi sopra) e la procedura di rinomina slug quando una correzione cambia titolo/testo.

#### Fase 4 — Livello opera (`/opere/<autore>-<titolo>/`)

È dove sta la domanda italiana reale: si cerca *"frasi 1984"*, *"citazioni promessi sposi"*, non
"citazioni sulla libertà di Orwell". Oggi quella domanda non ha una pagina su cui atterrare.

- [x] Costruite **40 pagine opera** (2026-08-28): 9 con ≥2 citazioni oggettive in archivio (incluso
      *Il Signore degli Anelli*, unificato in una sola opera dai 3 titoli-volume 33/237/238 già
      presenti — soddisfa da solo la soglia ≥2) + 31 titoli del canone scolastico italiano con
      1 sola citazione ciascuno (da Dante e Manzoni ai classici stranieri di liceo: Kafka, Orwell,
      Dostoevskij, Austen...). La clausola "canone scolastico" della regola è esplicitamente
      un'eccezione alla soglia ≥2, non ridondante con essa — coerente con l'esempio "frasi 1984"
      nel testo stesso di questa fase (*1984* ha 1 sola citazione).
      **Genere fantasy incluso su richiesta esplicita** ("aggiungi anche fantasy"): degli 12 titoli
      fantasy taggati in archivio, solo Il Signore degli Anelli supera la soglia ≥2 (unificato);
      gli altri (Narnia, Trono di Spade, i 3 libri di Harry Potter, Peter Pan, Coraline, Percy
      Jackson, Discworld) hanno 1 sola citazione ciascuno e **non** sono nel canone scolastico in
      senso stretto, quindi restano citazione=pagina opera senza pagina dedicata (vedi sotto) — non
      unificati forzatamente solo per raggiungere la soglia (es. i 3 libri di Harry Potter sono
      davvero 3 opere diverse, non varianti editoriali dello stesso libro come i volumi del
      Signore degli Anelli).
      Mai generate le altre ~210 opere rimanenti: solo l'elenco approvato, mai tutto l'archivio.
      Schema: `data/opere.json` (slug, autore, titolo, anno, `titles` per l'unione multi-volume,
      scheda editoriale di 3-5 righe). Scheda basata su fatti bibliografici pubblici e
      incontrovertibili (anno, genere, trama); **edizione/traduttore italiano lasciati vuoti per
      tutti i 40** — per classici tradotti più volte in italiano non esiste un'unica edizione
      "di riferimento" verificabile con certezza, e forzarne una sarebbe lo stesso errore che la
      Fase 3 ha imparato a evitare sulle fonti delle citazioni.
      Generatore: `tools/generate_opera_pages.py`, richiamato da `tools/build.py` **prima** di
      `generate_hub_pages.py`; `build_opera_map()` calcola la mappa (autore,titolo)→opera usata da
      `generate_quote_pages.py` per riusare lo stesso `Book` `@id` e aggiungere il link "Tutte le
      citazioni da «Opera» →" sulle pagine citazione corrispondenti.
- [x] Regola strutturale: **quando un'opera ha una sola citazione e non è nel canone scolastico
      approvato, la pagina citazione è già la pagina dell'opera** — non se ne crea una seconda.
- [x] H1: *"Frasi e citazioni da {Opera} di {Autore}"*. `Book` in JSON-LD con `@id` stabile
      (`/opere/<slug>/#book`), riusato da tutte le pagine citazione di quell'opera — verificato sui
      3 volumi del Signore degli Anelli, tutti puntano allo stesso `@id`.
- [x] Elenco delle 40 opere candidate mostrato e approvato dall'utente prima della generazione
      ("Procediamo" sul canone scolastico, poi "Aggiungi anche fantasy e procedi").

#### Fase 5 — Hub editoriali e raccolte

- [x] **Temi (7):** introduzione editoriale scritta a mano per ciascuno (234-324 parole, vicino ai
      300-600 target — niente riempitivo per arrivarci, meglio un testo denso e più corto che uno
      allungato senza contenuto), ogni essay ancorato a 4-6 citazioni realmente presenti nell'archivio
      (autore + opera citati per nome). Testi in `data/hub_intros.json`, iniettati da
      `generate_hub_pages.py` sopra le card. **Corretto anche un difetto grammaticale preesistente**
      nell'H1/title dei temi ("Citazioni su vita" → "Citazioni sulla vita", "Citazioni su libertà" →
      "Citazioni sulla libertà"): la preposizione articolata era generica ("su" per tutti tranne
      amore), ora è corretta per genere/numero di ciascun tema.
- [x] **Generi (5):** stessa cosa, testi più corti (104-178 parole), stesso file `data/hub_intros.json`.
- [x] **`/raccolte/<slug>/`** — **5 raccolte pubblicate** (non 6-8 come indicato in origine: due
      candidate previste qui sotto, *amicizia* e *frasi sul tempo che passa*, sono state scartate in
      fase di curatela per lo stesso principio di rigore della Fase 3 — "meglio nessuna raccolta che
      una forzata" — perché non si trovavano ≥8 citazioni genuinamente pertinenti in archivio senza
      stiracchiare il fit; *tempo che passa* inoltre avrebbe duplicato troppo da vicino il tema
      "Tempo" già esistente). Le 5 pubblicate, con criterio di selezione oggettivo (parola chiave sul
      testo, poi verifica manuale una per una, scartando i falsi positivi): *Libri e scrittura* (10),
      *Il mare* (8), *La morte* (9), *Frasi brevi* (12), *Incipit memorabili* (13). Dati in
      `data/raccolte.json` (slug, h1, introduzione, `quote_keys` — stessa chiave `autore|opera|prime
      6 parole` usata da `slugs.json`, una citazione può comparire in più raccolte, es. l'incipit di
      Huckleberry Finn è sia in *Libri e scrittura* sia in *Incipit memorabili*). Generatore:
      `tools/generate_raccolte_pages.py`; link di ritorno "In questa raccolta: {Titolo} →" aggiunto
      alle pagine citazione corrispondenti (stesso meccanismo del link opera di Fase 4). Indici
      `/opere/` e `/raccolte/` aggiunti a `generate_index_pages.py` (mancava anche `/opere/`, non
      generato durante la Fase 4).
      *Perché separate dai temi:* i 7 umori sono una scelta di prodotto — "un'atmosfera, non una
      classificazione", da tenere pochi e larghi — mentre la domanda di ricerca è fatta di intenti
      stretti. Le raccolte danno accesso a quel traffico senza snaturare i filtri.
- [x] Nei titoli e negli H1 degli hub usare in modo naturale sia "frasi" (dove sta il volume di
      ricerca in Italia) sia "citazioni" (il registro del sito): *"Frasi e citazioni sulla libertà"*.
      Una volta nel title, una nell'H1, mai infarcire il corpo. Applicato alle 5 raccolte (es. H1
      "Frasi brevi: le citazioni più corte", "Incipit memorabili: le più belle prime frasi").
- [x] Gate di indicizzazione (Fase 2) completato come previsto: un hub sotto le 3 citazioni ora entra
      comunque in sitemap se ha un'introduzione scritta a mano (`indexable = count >= 3 or
      bool(intro_paragraphs)` in `generate_hub_pages.py`) — non cambia nulla oggi (tutti i 7 temi e i
      5 generi sono già sopra soglia), ma chiude la regola lasciata a metà in Fase 2.

#### Fase 6 — Schede autore e misura

- [x] **Schede autore per tutti i 193 autori dell'archivio** (2026-08-28, due lotti). Lotto 1: i 43
      autori con ≥2 citazioni, 72-97 parole ciascuna. Lotto 2: i 150 autori con 1 sola citazione —
      lunghezza media più bassa (55-104 parole, media 70 sui 193 totali) perché per molti autori meno
      documentati non c'erano altrettanti fatti verificabili con certezza da aggiungere senza
      scivolare nel riempitivo o nella congettura; **la scelta è stata privilegiare la precisione
      sulla lunghezza esatta del target 80-120**, coerente con la stessa priorità data alla
      veridicità in Fase 3. Diciannove schede del lotto 2 risultate troppo corte (<55 parole) sono
      state riviste e ampliate con un fatto in più a testa prima della pubblicazione. Dati
      biografici sempre verificabili e incontrovertibili (nascita/morte, nazionalità, opere
      principali, un fatto distintivo). Testi in `data/hub_intros.json` sotto la chiave `autori`
      (keyed per nome esatto come compare in `data/citazioni.json`), iniettati da
      `generate_hub_pages.py` nel ramo autore di `main()`. Effetto sul gate di indicizzazione
      (Fase 2/5): **tutti i 193 autori sono ora indicizzabili** (prima erano 13, poi 43 dopo il
      lotto 1) — verificato nel rapporto di `build.py` (0 hub sotto soglia su 522 URL totali) e a
      campione in browser (Jane Austen, 1 sola citazione: nessun `noindex`, prima lo aveva).
- [x] **Google Search Console — fatto il 2026-08-30 dall'utente.** Proprietà di tipo *Dominio*
      su `sottolineature.it`, verificata con record TXT nel DNS (i nameserver sono di Hostinger,
      `*.dns-parking.com`). Sitemap inviata come URL completo: nelle proprietà Dominio il percorso
      relativo `sitemap.xml` viene rifiutato con "Indirizzo Sitemap non valido", serve
      `https://sottolineature.it/sitemap.xml`. **Da controllare ogni mese:** Indicizzazione →
      Pagine. La metrica non è la posizione media, è **quante pagine citazione risultano
      indicizzate sul totale inviato**
- [x] **Bing Webmaster Tools — fatto il 2026-08-30 dall'utente**, importando la proprietà da
      Search Console. Sitemap accettata lo stesso giorno: 780 URL individuati, 0 errori, 0 avvisi
- [x] **IndexNow — attivo dal 2026-08-30** (chiave `471381759dae4f3fbe0a6d769882507a` alla radice
      del sito, workflow `.github/workflows/indexnow.yml`). **Non rigenerare la chiave dalla pagina
      di Bing:** quella proposta lì servirebbe solo a chi parte da zero, e adottarla richiederebbe
      di cambiare sia il file alla radice sia il workflow
- [ ] **Analytics — bloccato**, non per motivi tecnici ma perché la privacy policy del sito è
      **ancora in sospeso** (serve i dati del titolare: nome, indirizzo, base giuridica). Nessun
      analytics con cookie va aggiunto prima che la policy sia pubblicata, e comunque solo con una
      soluzione senza cookie quando richiesto.

#### Fase 7 — Domanda di ricerca: mappatura keyword e lotti mirati

Riferimento completo: **`SEO-KEYWORDS.md`** (metodo, tabelle, motivi degli scarti) e
**`data/keywords.json`** (versione dati). Foglio di lavoro umano, non versionato:
`archivio/sottolineature-keyword-map.xlsx`.

Base: export di 6.000 keyword fornito dall'utente il 2026-08-28. **Il risultato che orienta tutta
la fase:** solo l'8,7% del volume mappa su pagine che il sito già ha, il 54,9% sta su query
tematiche che l'archivio da 262 citazioni non può ancora soddisfare, il 32,6% va scartato.
Il collo di bottiglia non è più l'architettura: è la dimensione dell'archivio. Questa lista serve
quindi prima come **elenco di ciò che conviene raccogliere**, poi come piano editoriale.

- [ ] **Secondo export keyword** con i semi `frasi`, `aforismi`, `massime`, `pensieri` e con i semi
      di entità (`frasi + <titolo>`, `frasi + <autore>`). La lista attuale è generata solo su
      *citazion-*: in Italia il volume su *frasi* è più alto e oggi è invisibile.
      **Richiede l'utente e il suo strumento — non automatizzabile.**
- [ ] **Title e H1 di opere e autori allineati alla domanda**, con "frasi" e "citazioni" usati
      entrambi in modo naturale (*"Frasi e citazioni da 1984 di George Orwell"*). Solo title,
      description e H1; dai generatori in `tools/`; nessun title duplicato; nessuna pagina nuova.
- [ ] **Lotto citazioni "amicizia"** (10-12 verificate). È il buco più grande del sito: 3.940 di
      volume contro 3 citazioni in archivio (la raccolta "Amicizia" esiste già ma con sole 8
      citazioni: il buco è nella copertura autore/opera del tema, non nella raccolta).
- [x] **Le 16 raccolte con copertura sufficiente, pubblicate tutte il 2026-08-30** — non 6 come
      indicato inizialmente in questo punto: la sezione 7 di `SEO-KEYWORDS.md`, ricalcolata lo
      stesso giorno sui 621 citazioni allora in archivio, ne aveva trovate sedici sopra soglia, non
      sei. Pubblicate una alla volta nell'ordine di domanda di ricerca, con selezione fatta
      *leggendo* i candidati (non contandoli) e introduzione scritta a mano per ciascuna: viaggio e
      cammino (14 citazioni), donne (11), guerra (10), natura (10), animali (11), figli (9),
      felicità (9), infanzia (9), lavoro (10), ricordo e memoria (10), famiglia (10), arte (9),
      occhi e sguardo (9), notte (9), stelle e cielo (9), silenzio (9) — 158 citazioni totali,
      nessuna sotto la soglia minima di 8. Prima raccolta (viaggio e cammino) mostrata e approvata
      dall'utente, le successive 15 pubblicate in autonomia. Archivio raccolte: da 10 a 26. Dettagli
      per lotto, candidati letti e scartati in `LOG.md`; tabella riassuntiva in `SEO-KEYWORDS.md`
      §7; `data/keywords.json` aggiornato con verdetto "pubblicata" su tutti e sedici i cluster.
- [x] **Lotti citazioni sugli autori a più alta domanda**, portati tutti a 4 citazioni: Wilde,
      Shakespeare, Dante, D'Annunzio, Pavese, Leopardi, Pirandello, Seneca, Merini (lavoro della
      sessione concorrente, verificato completo il 2026-09-01). A seguire, **CATALOGO.md Lotto 4
      (canone scolastico italiano) fatto il 2026-09-01**: Ariosto, Tasso, Goldoni, Alfieri, Saba,
      Montale, Quasimodo portati da 2 a 4 citazioni ciascuno, 14 citazioni verificate su
      Wikisource/Wikiquote. Corrette anche due copertine sbagliate scoperte nel lavoro (Saba,
      Quasimodo). Dettagli in `LOG.md`.
- [ ] **Pagine opera** per i titoli con domanda che nel frattempo arrivano a 2+ citazioni:
      Alice nel paese delle meraviglie (770), Il grande Gatsby (290), Cime tempestose (280),
      L'amore ai tempi del colera (220), Cent'anni di solitudine (170), Oceano mare (170),
      Piccole donne (160). **Non crearle adesso**: hanno una citazione a testa, e con una sola
      citazione la pagina citazione è già la pagina dell'opera.
- [x] **Raccolte quasi pronte, tutte e quattro già pubblicate in Fase 5** (bellezza, sogni,
      cambiamento, tristezza) — voce rimasta erroneamente non spuntata, corretto qui.
- [x] **Decisione dell'utente sul perimetro, presa il 2026-08-28:** il catalogo **può crescere,
      purché restino citazioni da libri**. Tradotto nella regola operativa scritta in `CATALOGO.md`:
      entra solo ciò che è tracciabile a un'opera scritta e pubblicata, con il punto preciso del
      testo. Quindi **sì a filosofi, classici greci e latini, saggi e poesia citati per opera**
      (Agostino *Confessioni*, Marco Aurelio *Colloqui*, Nietzsche *Zarathustra*), **no a massime
      senza opera di riferimento**, alle "citazioni latine" come genere, e a Socrate come autore
      (si cita Platone con il dialogo). Tetto: non più del 15% del catalogo da filosofia e classici
      non narrativi. Autori sotto copyright ammessi con citazione breve (max ~40 parole) e fonte
      completa
- [x] **Acquisizioni sbloccate dalla decisione qui sopra, fatte il 2026-08-31**: Sant'Agostino,
      Nietzsche e Platone portati da 2 a 4 citazioni; Schopenhauer da 2 a 4; **Aristotele aggiunto
      ex novo** (prima assente), 3 citazioni su tre opere (Politica, Etica Nicomachea, Metafisica)
      con scheda autore. Dettagli e fonti in `LOG.md`. Bukowski (1.870 di volume) e Camilleri (540)
      già a 4 citazioni ciascuno dal Lotto 7 (2026-08-28). Restano esclusi *Ready Player One* e
      *Chiamami col tuo nome* finché non si trova una fonte italiana tracciabile al testo
      pubblicato. Il piano completo dei lotti è in `CATALOGO.md`, punto 7
- [ ] **Aggiornare `data/keywords.json` dopo ogni lotto**: le raccolte in lista d'attesa che
      superano la soglia si spostano da sole in "pronta".
- [x] **Chiusura sessione del 2026-09-01**: 7 lotti in autonomia — canone scolastico italiano
      (chiude CATALOGO.md Lotto 4), Epitteto/Boezio (chiude Lotto 3), filone musica con raccolta
      pubblicata (chiude il tema musica del Lotto 6 originale), tema montagna con Buzzati/Cognetti/
      Rigoni Stern/Muir (chiude il Lotto 6 originale per intero), tre lotti di seconda citazione per
      18 autori rimasti a una sola voce. Archivio da 662 a 720 citazioni, da 252 a 257 autori, da 26
      a 27 raccolte. Cinque autori nuovi ex novo: Nick Hornby, Paul Verlaine, E.T.A. Hoffmann, Mario
      Rigoni Stern, John Muir. Restano solo 6 autori con una sola citazione (Munro, Kertész, Muir,
      Buck, Tagore, Hoffmann), tutti già ritentati senza fonte sufficiente. Dettagli per lotto in
      `LOG.md`.

**Cosa è già stato scartato e non va riproposto** (32,6% del volume, dettaglio in
`SEO-KEYWORDS.md`): film e serie TV (14.540), ricorrenze e auguri (9.700), altre lingue e dialetti
(8.570, comprese le *citazioni latine* — massime senza opera di riferimento), personaggi non
letterari (7.140), canzoni (6.140), social e meme (3.890), motivazionale e business (2.740),
riassunti/trame/pdf (1.470), religiose non letterarie (1.280), sport (1.020), bibliografia e
ambito giuridico (540). Le keyword di testa (*citazioni*, *citazioni famose*, *citazioni belle*:
51.950) sono la home e l'indice `/citazioni/`: non farne mai pagine dedicate.

**Controllo di accettazione:** ogni pagina pubblicata in questa fase ha ≥8 citazioni (raccolta) o
una scheda verificata (opera); nessun title duplicato dopo il build; nessuna pagina creata a
partire da una keyword senza il contenuto che la giustifica.

#### Da non fare, mai (anti-pattern per questo sito)

- Generare le 249 pagine opera in automatico.
- Generare pagine da combinazioni di filtri (tema × genere, autore × tema): è il modo più veloce
  per prendere un declassamento per contenuto di scarsa qualità.
- Aggiungere temi o generi per intercettare ricerche — la regola dei 4+ titoli resta.
- Riscrivere gli slug esistenti per farli più belli.
- Mettere `sameAs`, ISBN, traduttori, date o edizioni non verificati per arricchire i dati strutturati.
- Modificare il testo di una citazione, un nome, un titolo o un anno per ragioni SEO.
- Comprare o scambiare link. La strada naturale per i collegamenti in entrata di questo sito sono
  insegnanti, biblioteche e blog letterari.

#### Vecchie voci SEO ancora valide

- Contenuto "sottile" sulle pagine citazione senza contesto: **risolto**, solo 2/256 ne sono prive
- Pagine autore per Sarah J. Maas / Leigh Bardugo: da considerare una volta aggiunte le loro citazioni

### Da fare
- **Affiliazione Herbert, 2026-10-08:** Un barbaro nel giardino resta senza link.
  La ricerca Amazon per autore/titolo e per solo titolo non ha restituito
  l'opera italiana; il risultato Barbari nel giardino e' un altro libro.
  Serve una scheda Amazon dell'edizione italiana identificata con certezza;
  non sostituire con altri titoli di Herbert o un link di ricerca.

**Prossimo lavoro, in quest'ordine (concordato con l'utente il 2026-08-30).**

1. ~~**"Sottolinea" e nota sulla pagina citazione."**~~ **Fatto il 2026-08-31.** Il toggle è nelle
   azioni della pagina, e quando è attivo compare il campo nota; stesso archivio della home
   (`localStorage`, chiave = slug), quindi una citazione segnata sulla sua pagina risulta segnata
   anche sulla card e compare fra Le mie. Le chiavi vecchie `autore|titolo` vengono sostituite con
   gli slug di **tutte** le citazioni di quell'opera, altrimenti togliere questa toglieva anche
   l'altra dello stesso libro. `nav.js` espone ora `Sottolineature.refreshNavCount()`, così il
   contatore sulla voce "Le mie" si aggiorna subito invece di restare fermo al caricamento. Testo
   originale della voce, per memoria: **il buco più serio rimasto.** `/citazioni/<slug>/`
   non ha né il toggle né il campo nota: si può sottolineare solo dalla card in home. È la pagina
   su cui atterra chi arriva da una ricerca, cioè l'unico punto dove il visitatore nuovo incontra
   il sito, ed è l'unica dove non può salvare la frase. Serve il toggle equivalente a quello della
   card (stessa chiave slug, stesso `localStorage`: `sottolineature-underlined` e
   `sottolineature-notes`) più il campo nota. **Fatto il 2026-08-30 su `/le-mie-sottolineature/`**,
   dove ogni voce ha ora *Togli la sottolineatura* con *Annulla*: resta da fare sulla pagina
   citazione. Da lì la vecchia voce "togliere Sottolineata dalla pagina citazione" è chiusa a metà.
2. **Divisione dell'archivio in home (prestazioni) — misurata il 2026-08-31, rimandata.** Le 621
   card restano tutte nel documento: 598 KB di HTML, 97 KB compressi, 7.023 nodi. Misura su
   telefono di fascia media (4G a 1,6 Mbps, CPU rallentata 4×): **LCP 396 ms, CLS 0,032, 392 ms di
   long task su 4** — i Core Web Vitals sono già tutti dentro le soglie di Google con margine
   ampio. Quello che resta alto è il `DOMContentLoaded`, 3,5 s, quasi tutto trasferimento dell'HTML.
   Il guadagno vero della divisione (servire 30 card e caricare il resto da `data/citazioni.json`)
   sarebbe sui dati consumati e sul tempo di interattività, non sulle metriche che Google guarda;
   in cambio tocca ricerca, filtri, sottolineature e ancore `#slug`, cioè quattro cose che oggi
   funzionano. **Decisione: non farla adesso.** Va rimessa in cima se l'archivio supera le ~900
   citazioni o se le misure peggiorano — rifare la misura, non fidarsi di questa.
   *Rimisurata il 2026-09-01 a 676 citazioni (649 KB, 107 KB compressi, 7.631 nodi), stesso
   telefono e stessa strozzatura: **LCP 456-616 ms, CLS 0,021, 300-460 ms di long task,
   `DOMContentLoaded` 3,77 s**. In due giorni l'archivio è cresciuto del 9% e i Core Web
   Vitals non si sono mossi fuori dal rumore. Decisione confermata: si rimanda. Prossima
   misura alle ~900 citazioni, che di questo passo arrivano in fretta.*
   *Rimisurata il 2026-09-03 a 731 citazioni (701 KB, 114 KB compressi, 8.236 nodi), stesso
   telefono e stessa strozzatura, tre giri: **LCP 404-748 ms, CLS 0,039, long task 55-295 ms,
   `DOMContentLoaded` 3,92-4,12 s**. Aggiunta una misura che mancava e che conta più delle
   altre: **la ricerca risponde in 33-41 ms** con tutte le 731 card nel documento, cioè filtrare
   costa nulla anche a CPU rallentata quattro volte. Il timore che l'archivio intero rendesse
   la home lenta da usare è smentito dai numeri: il costo è tutto nel primo caricamento, e cresce
   di circa 0,1 s ogni 50 citazioni (a 900 si prevedono ~4,4 s di `DOMContentLoaded`).
   Decisione confermata per la terza volta: si rimanda.*

   *Trovata anche la causa unica del CLS, cercandola con `PerformanceObserver` sulle sorgenti dei
   singoli spostamenti: **non sono le immagini né i segnaposto delle copertine** (verificato
   bloccandone l'inserimento: il CLS resta identico), ma la **citazione del giorno**. La home
   nasce con una frase fissa di Dante nel riquadro in evidenza; a fine caricamento
   `applyOfTheDay()` la sostituisce con quella del giorno, che è quasi sempre di un'altra
   lunghezza — il riquadro passa da 224 a 250 px e tutto ciò che sta sotto scivola. È un solo
   spostamento, a 3,9 s. Si toglierebbe riservando al riquadro un'altezza minima: sui 731 testi
   misurati servirebbero 4 righe (103 px su telefono) per coprirne il 69%, e le citazioni di una
   o due righe si ritroverebbero fino a 77 px di vuoto sotto. **Non fatto di proposito**: 0,039
   sta a un quarto della soglia di Google (0,1), e il prezzo sarebbe un buco visibile nella parte
   più curata della pagina. Da rifare solo se il CLS supera 0,07 o se il riquadro cambia forma.*
3. ~~**Citazioni senza blocco fonte.**~~ **Chiuso il 2026-08-31, referto in `VERIFICHE-FONTI.md`.**
   Le 23 segnalate dal build sono state controllate una per una sul testo pubblicato o sull'originale
   in lingua: **13 compilate, 3 corrette, 5 tolte**. L'archivio passa da 621 a 616 citazioni e
   **tutte e 616 hanno ora il punto del testo** (il build lo stampa: `616 / 616`). Le tre correzioni:
   Weil non è in *L'ombra e la grazia* ma in una lettera a Joë Bousquet del 13 aprile 1942; Canetti
   non è in *Auto da fé* ma nella *Provincia dell'uomo* del 1944 (la traduzione di Furio Jesi
   coincide parola per parola con quella che il sito pubblicava: veniva da lì); Collins aveva un
   modo di dire al posto della battuta, che è di Templesmith a fine capitolo 10. Le cinque uscite:
   Barrie (la frase non è nel romanzo, e il titolo era quello del cartone Disney), Aleramo (testo
   integrale su Gutenberg, la frase non c'è), Oz, de Céspedes (è un richiamo di copertina
   dell'Oscar 1978), Mahfouz. **Ogni URL sparito ha il suo 301** in `tools/redirects.json`, comprese
   la pagina autore di Barrie e tre 404 vecchi rimasti da rimozioni precedenti (Nothomb, Bernhard,
   Gogol'). Togliendo Barrie la raccolta «I sogni» scendeva a 7 sotto la soglia di 8: rimpiazzato
   con Erri De Luca, *Montedidio*, e riscritta la chiusa dell'introduzione che citava proprio lui.
   Nel referto resta aperto un elenco di **riserve sulla formulazione italiana** di dieci citazioni
   compilate — il punto del testo è certo, la frase pubblicata no, e la più seria è Ferrante, dove i
   puntini cuciono insieme due frasi lontane e ne fabbricano una che nel libro non esiste. Si chiude
   solo con i volumi in mano.

**Audit del 2026-08-31 — cosa era rotto e cosa resta.** Controllate tutte le 986 pagine (title,
description, h1, alt, link interni, pagine orfane, contenuto sottile) più una passata in browser su
telefono per ogni tipo di pagina. Struttura sana: zero title o description duplicati, un solo `<h1>`
ovunque, nessuna immagine senza `alt`, nessuno scorrimento orizzontale, nessun errore JS, una sola
pagina orfana (la 404, giusto così). **Corretto:**

- **I link degli indici erano `<a>` nudi**, quindi blu sottolineato di sistema in serif su
  `/autori/`, `/temi/`, `/generi/`, `/opere/`, `/raccolte/` — le pagine da cui si entra in tutto il
  resto. 40 link così su `/opere/`, 26 su `/raccolte/`, 251 su `/autori/`. Ora hanno classe
  `.index-list` e lo stile del sito.
- **`<title>` fuori misura: 609 su 986.** Media 80 caratteri, punte di 127, contro i ~64 che si
  leggono nei risultati; a sparire era la coda, cioè autore e opera. Il conto ora parte da lì
  (`TITLE_MAX`/`TITLE_MIN_INCIPIT` in `generate_quote_pages.py`): restano 2 fuori misura, due nomi
  lunghissimi.
- **Meta description tagliate a 200 quando Google si ferma a ~155**: 353 pagine con una coda che non
  leggeva nessuno. Ora zero fuori misura, zero duplicate.
- **`/temi/` e `/generi/` erano due elenchi muti** (55 e 51 parole): ora hanno un'introduzione che
  dice la regola dietro le etichette.

**Passaggio dagli occhi di chi arriva — 2026-09-03.** Sito guardato su un telefono vero fingendo
di essere una professoressa, uno studente e una ragazzina. Tre cose corrette subito:

1. **Le raccolte erano invisibili.** Ventisette selezioni fatte a mano con i nomi che la gente
   cerca davvero (*Il mare, Amicizia, La tristezza, Frasi brevi, Incipit memorabili*) stavano solo
   in una fascia in fondo alla home. Ora sono in navigazione su tutte le pagine.
2. **Meta' dei filtri era fuori dallo schermo.** Misurato su 375 px: la riga dei temi era larga
   717 px in una finestra da 319, quella dei generi 672. Scorrevano in orizzontale, ma con la barra
   nascosta e senza sfumatura nessuno poteva saperlo: restavano invisibili *Liberta', Tempo,
   Solitudine, Verita'*, il filtro **Sottolineate** (cioe' la propria raccolta), *Saggistica* e
   *Poesia*. Ora vanno a capo. Aggiunta l'etichetta **Tema**, che mancava mentre i generi ce
   l'avevano. Stessa cosa per il menu di testata, che con la voce nuova sarebbe uscito dallo
   schermo sulle pagine interne.
3. **La ricerca non perdonava un errore di battitura**: "kafca" dava zero risultati e la pagina si
   svuotava. Ora, solo quando non trova nulla, cerca la parola piu' vicina fra autori e titoli
   (Levenshtein con taglio, vocabolario costruito una volta sola) e mostra quei risultati
   dicendolo: *«Nessun risultato per "kafca". Ti mostro Kafka.»* Funziona anche sulle frasi,
   parola per parola: *"cent anni di solitudien"* -> *Cento anni di solitudine*. Costa 19 ms la
   prima volta e 3-8 ms dopo. Sotto le quattro lettere non corregge: a quella lunghezza una
   correzione e' quasi sempre un'altra parola.

**Link interni e pagine gemelle — misurato e corretto il 2026-09-03.** Cercando il rischio che
Search Console segnala come «Pagina duplicata senza URL canonico», la misura ha trovato un
problema diverso e piu' concreto. Le sezioni «Altre citazioni di X» e «Altre citazioni su TEMA»
prendevano sempre le prime della lista: **quattro pagine ricevevano 189 link interni ciascuna, la
mediana era 3, e una pagina non ne riceveva nessuno**. In un tema da cinquanta citazioni le altre
quarantasei non venivano linkate mai, e un motore che scopre le pagine seguendo i link vedeva
sempre le stesse quattro.

Sostituito il taglio fisso con una **finestra scorrevole**: ogni pagina parte da un punto diverso
della lista, scelto in modo deterministico dal proprio slug (stessa pagina, stesse correlate: la
build resta riproducibile). Risultato: **max 189 -> 13 link entranti, mediana 3 -> 6, pagine senza
link entranti 1 -> 0**, tutte e 749 raggiunte.

Nello stesso passaggio, la somiglianza fra pagine della stessa opera (Jaccard sul testo visibile):
**mediana 0,38 -> 0,36, massimo 0,75 -> 0,54, coppie sopra 0,60 da 21 a zero**. Il rischio
duplicati era comunque basso — Google collassa pagine quasi identiche, non pagine al 75% — ma ora
non c'e' nemmeno il caso peggiore. Nota utile per il futuro: la somiglianza **non** dipende dalla
lunghezza dei contesti (correlazione -0,15), dipendeva dalle correlate identiche.

**La striscia in alto del telefono restava chiara sul tema scuro — 2026-09-03.** Su telefono la
barra di stato (ora, batteria, segnale) prende il colore da `<meta name="theme-color">`, che su
tutte e otto le pagine era fisso a `#f2f0eb`. In tema scuro restava quindi una striscia color
carta sopra una pagina nera.

Un dettaglio importante nel decidere la correzione: **questo sito non segue il tema di sistema**.
I token scuri stanno solo sotto `:root[data-theme="dark"]`, e `data-theme` lo mette l'interruttore
del sito leggendo `localStorage`. La correzione ovvia — due meta legate a `prefers-color-scheme` —
sarebbe stata **peggiore del male**: su un telefono impostato in scuro avrebbe dipinto la striscia
di nero sopra una pagina chiara, cioe' lo stesso difetto rovesciato. Provata, misurata, buttata.

La meta segue quindi il tema **del sito**, e si aggiorna nello script che sta gia' in testa alla
pagina, prima del primo disegno: aggiornarla dopo avrebbe fatto lampeggiare la striscia bianca su
una pagina scura a ogni caricamento. `assets/nav.js` la riallinea quando si tocca l'interruttore.
Verificato su due tipi di pagina, con il telefono in chiaro e in scuro, all'apertura, dopo
l'interruttore e dopo un ricarico: dodici casi, tutti coerenti.

**I filtri su telefono, terza forma — 2026-09-03.** Prima erano una riga che scorreva in
orizzontale: stavano in poco spazio ma **meta' delle voci non si vedeva e niente diceva che ci
fossero** (misurato: 717 px di contenuto in una finestra da 319). Li ho fatti andare a capo, e
allora si vedeva tutto ma occupavano **223 px su 812, il 27% dello schermo** — su un telefono
corto un terzo — spingendo la citazione in evidenza sotto la piega. Ne' l'uno ne' l'altro.

Ora sono **filtri richiudibili**: chiusi sono una riga sola che dice cosa c'e' dentro e, quando un
filtro e' attivo, quale (*«Tema: Amore»*, in oro). Blocco filtri **223 px -> 36 px**. Aperti sono i
due elenchi interi, tutti visibili.

Poi una passata sugli spazi della prima schermata, che erano 118 px di aria fra cinque elementi:
respiro sopra il marchio, sotto il marchio, sotto la ricerca, sotto i filtri, sotto il menu.
**La citazione in evidenza risale da 575 a 337 px** (in due passate: 373, poi 337 con una seconda
limatura sul marchio, portato da 96 a 83 px, e sugli ultimi stacchi) — su un telefono corto da 667 px ora ci sta
tutta nella prima schermata, testo, attribuzione e pulsanti compresi. Trovata e tolta anche una
**riga separatrice doppia**: il bordo stava sia sul pulsante sia sul blocco, e da chiuso si
vedevano tutte e due; ora lo porta solo l'elemento visibile.

Un inciampo da ricordare, il secondo nella stessa giornata: la regola `.filter-block { margin: 0 0
2rem }` sta piu' in basso nel foglio e a parita' di specificita' **vinceva su quella del blocco
telefono**, che quindi non faceva niente. Si e' risolto alzando la specificita' (`.page
.filter-block`), non spostando la regola. In questo foglio l'ordine conta piu' di quanto sembri.

Due cose fatte apposta: il pannello **resta nell'HTML anche da chiuso** (`hidden`, non rimosso),
cosi' i tredici link ai temi e ai generi restano link per chi legge e per chi scansiona; e senza
JavaScript resta **aperto**, perche' il foglio di stile lo nasconde solo quando la pagina ha la
classe `.js`. Su desktop non cambia niente: pulsante nascosto, pannello sempre aperto.

**Misurate anche le pagine interne — 2026-09-03, e mancavano.** La home era stata misurata tre
volte, le pagine che riceveranno il traffico da Google mai. Stesso telefono simulato, stessa
strozzatura (4G a 1,6 Mbps, CPU rallentata 4x):

| pagina | LCP | CLS | DOMContentLoaded | nodi |
|---|---|---|---|---|
| citazione (Kafka, *La metamorfosi*) | 940 ms | **0** | 925 ms | 145 |
| autore (Franz Kafka) | 732 ms | **0** | 743 ms | 97 |
| raccolta (Natura) | 816 ms | **0** | 787 ms | 271 |

Tutte dentro le soglie con un margine enorme (LCP < 2,5 s, CLS < 0,1), e il CLS e' **zero**, non
0,039 come in home: qui non c'e' nessuna citazione del giorno che cambia altezza a caricamento
finito. Il long task piu' lungo e' 180 ms sulla pagina citazione, sotto la soglia dei 200.

La differenza con la home e' il dato che conta per le decisioni future: **925 ms contro 4.000 di
`DOMContentLoaded`**. Chi arriva da una ricerca atterra quasi sempre su una pagina citazione, su
un autore o su una raccolta — non in home. Il peso della home e' un problema per chi gia'
conosce il sito e ci torna, non per chi lo scopre. Un'altra ragione per cui la divisione
dell'archivio puo' aspettare.

**I comandi per Sonnet stanno in `CATALOGO.md` §9-bis**, con lo stato di ciascuno: in corso, il
prossimo, in coda, bloccato. Nascevano nella conversazione e sparivano con lei; ora sopravvivono
alla sessione. Si danno uno per volta, e mai mentre un lotto e' a meta'.

**Resta aperto, in ordine di valore:**

- **Il traduttore sulle opere tradotte.** Il punto piu' serio emerso dal passaggio: su 741
  citazioni solo 209 indicano il traduttore e 460 l'edizione; 345 hanno un "dove si trova" di una
  o due parole (*«incipit»*) senza dire di quale edizione. Su un testo tradotto la frase italiana
  e' del traduttore: senza il suo nome la citazione non e' attribuibile, ed e' esattamente cio' che
  `metodo.html` promette. Da fare per opera, partendo da quelle con piu' citazioni.
- **Le raccolte sono ferme alla taglia minima.** *(Diagnosi del 2026-09-03, strumento pronto,
  lavoro di contenuto da fare.)* Le ventisette raccolte contengono 234 citazioni distinte su 749:
  due terzi dell'archivio non sta in nessuna. Non e' una scelta di curatela. Le raccolte non sono
  interrogazioni ma elenchi scritti a mano (`quote_keys` in `data/raccolte.json`), ognuna e' stata
  pubblicata alla soglia minima di otto citazioni fra il 28 agosto e il 1 settembre — quando
  l'archivio ne aveva fra 321 e 687 — e nessuna e' piu' stata riaperta. Ventiquattro su ventisette
  stanno ancora fra 8 e 11. Le candidate gia' in archivio sono molte: *Frasi brevi* 158, *Incipit*
  140, *Natura* 62, *Libri e scrittura* 55, *Morte* 33, *Il mare* 27. La causa era nel processo,
  non nei dati: la procedura del CATALOGO per una citazione nuova non nominava le raccolte, e
  `check_links` non le guarda. Aggiunti il passo **6-bis** al CATALOGO e
  `tools/raccolte_da_ampliare.py`, che elenca le candidate con la chiave gia' pronta da incollare.
  Resta da fare la scelta, raccolta per raccolta: e' un lotto per Sonnet.

- **Temi e raccolte si sovrappongono senza spiegazione**: sette temi e ventisette raccolte, con
  *amore* fra i temi e *amicizia*/*felicita'* fra le raccolte. Chi arriva non puo' capire la
  differenza. O si uniscono, o una delle due prende un nome che dica cosa e'.
- **La ricerca non propone la pagina dell'autore**: cercando "Leopardi" escono cinque citazioni
  sciolte e mai la pagina di Leopardi, che esiste ed e' migliore.
- **Un blocco "come si cita questa pagina"** in fondo alla citazione, per rendere il sito usabile
  in una tesina.
- **Solo 40 pagine di opere su 559**: chi cerca "citazioni da 1984" pensa per libro, non per autore.
- **`metodo.html` non ha la navigazione del sito**, solo un link di ritorno: e' l'unica pagina
  rimasta fuori dallo schema.

- **Le riserve sulle formulazioni italiane** (`VERIFICHE-FONTI.md`): dieci citazioni con il punto del
  testo certo e la frase pubblicata no. La più seria è Ferrante, dove i puntini cuciono due frasi
  lontane e ne fabbricano una che nel libro non esiste. Si chiude solo con i volumi in mano.
- **Otto pagine autore sotto le 90 parole** (Anaïs Nin 67, Roald Dahl 69, Wole Soyinka 70, Susan
  Sontag 72, Hannah Arendt 74, Maya Angelou 82, Alfred Tennyson 83): il target di Fase 6 era 80-120.
- **56 description sotto i 70 caratteri**: sono le citazioni brevissime, dove la descrizione è la
  frase stessa. Non è un difetto da correggere allungando per finta.
- **Divisione dell'archivio in home**: misurata e rimandata, vedi sopra.

**Accessibilita' — chiuso il 2026-09-03.** Le sei violazioni di annidamento dei landmark che
restavano aperte erano in realta' una sola causa ripetuta su tutto il sito: il piede di pagina
(`contentinfo`) stava dentro `role="main"`, e sulla home anche il blocco del logo (`<header>`,
cioe' `banner`) faceva lo stesso. Un landmark dentro un altro landmark non e' un cavillo: a chi
naviga con un lettore di schermo dice il falso su dove finisce il contenuto della pagina.
Risolto senza toccare l'aspetto: nelle pagine generate `role="main"` e' passato a un
`div.page-main` interno e il piede e' rimasto suo fratello; sulla home il piede e' uscito da
`#page` (dove le regole `.page > *` governano l'ordine su telefono, quindi un contenitore in
piu' avrebbe rotto tutto) e il blocco del logo e' tornato a essere un `div`, visto che il vero
banner e' `.site-header`. Verificato con axe su nove tipi di pagina: **zero violazioni**.

*Trovato nello stesso passaggio un difetto piu' serio che nessuno aveva mai misurato: **in tema
scuro `--ink-faint` non raggiungeva il contrasto minimo su nessuno dei due fondi** (3,49 su
`--paper`, 3,16 su `--paper-raised`, contro il 4,5 richiesto). Non riguardava testo marginale ma
la navigazione principale, i pulsanti dei filtri, l'etichetta della citazione del giorno e il
tasto Sottolinea: il passaggio di accessibilita' precedente aveva corretto solo il tema chiaro.
Portato a `#918a7a` (5,15 e 4,66), stessa tinta calda. E `metodo.html`, scritta a mano, era
rimasta alla tavolozza vecchia in entrambi i temi: allineata. Zero violazioni di contrasto in
chiaro e in scuro.*

**Lasciato com'e' di proposito (2026-09-01):** in home tema e genere **si escludono a vicenda** —
scegliendo un genere il tema torna a «Tutte» e viceversa. Nasceva per non restare bloccati su
combinazioni vuote (Coraggio + Fantasy). Ora che i due filtri stanno uno sotto l'altro sotto la
barra di ricerca la cosa si nota di più e può sembrare un difetto invece che una scelta. Discusso
con l'utente, che ha deciso di lasciarla così. Da riaprire solo se qualcuno si lamenta di non poter
incrociare i due, e in quel caso va gestito il caso «nessun risultato» in modo esplicito, non
lasciando la griglia vuota.

**Tassonomia rimessa in ordine (2026-09-01).** Tema e genere si scrivono a mano in
`data/citazioni.json` e **nessuno li controllava**: erano finite 162 citazioni con un genere scritto
nel campo del tema («Narrativa», «Saggistica», «Poesia») o con temi inventati («arte», «morte»,
«Teatro»), e 164 con generi fuori elenco, comprese cinque «Fantascienza» con la maiuscola che il
filtro non riconosceva. Valori che non corrispondono a nessun filtro e a nessun hub: quelle
citazioni si raggiungevano solo dalla ricerca. Cosa è stato fatto:

- **`check_links.py` ora confronta tema e genere con `labels.py`** e li conta fra i problemi. È il
  controllo che mancava: un refuso di maiuscola faceva lo stesso danno di un valore inventato, in
  silenzio. **Da qui in avanti il build lo grida.**
- **Genere assegnato a tutte e 523 le opere.** Il genere è una proprietà dell'opera, non della
  singola citazione — due righe dallo stesso libro non possono avere generi diversi. Da 119
  citazioni con genere a 257; poesia da 31 a 80, saggistica da 42 a 124. **Poesia è il sesto
  genere**, deciso con l'utente. Dove un'opera non ha uno dei sei, il campo resta vuoto: è la norma,
  non una dimenticanza.
- **«Verità» da 214 citazioni a 84.** Era diventato il raccoglitore contro cui `CATALOGO.md` metteva
  in guardia. Rilette tutte e 214; 130 spostate dove stavano. Distribuzione da 32/23/12/11/8/7/7 a
  **28/13/13/13/13/11/9** — un tema largo, «vita», e sei specifici.

**Regola per chi aggiunge citazioni:** il tema è obbligatorio e sta fra i sette di `labels.py`; il
genere è facoltativo e sta fra i sei, si decide guardando l'opera e non la singola riga. In caso di
dubbio si lascia vuoto il genere e **non** si inventa un tema: lanciare `python3 tools/build.py` e
leggere quello che dice.

**La pagina citazione, misurata per la prima volta (2026-09-01).** È la pagina su cui atterra chi
arriva da una ricerca, e non era mai stata misurata: stesso telefono e stessa strozzatura usati per
la home (4G a 1,6 Mbps, CPU rallentata 4×), tre esecuzioni. **LCP 860-920 ms, CLS 0, ~150 ms di long
task, 132 nodi, `DOMContentLoaded` ~880 ms.** CLS a zero secco perché la copertina ha `width` e
`height` dichiarati e non fa saltare niente. Le copertine locali pesano in media 14 KB, la più
grande 72 KB, nessuna sopra i 200 KB. **Non c'è niente da ottimizzare qui**: se un giorno le misure
peggiorano, il confronto è questo.

**Accessibilità (2026-09-01).** Passata con **axe-core** sui sei tipi di pagina, telefono, WCAG 2.1
AA più buone pratiche: **da oltre 1.400 segnalazioni a sei.** Mancava il landmark `main` — nessuna
pagina ce l'aveva, quindi per un lettore di schermo tutto il contenuto stava fuori dalle regioni
note (1.143 elementi sulla sola home): risolto con `role="main"` sul contenitore `.page` in tutti e
sette i generatori. Contrasto insufficiente su 252 segnaposto di copertina: le iniziali erano
bianche al 92%, che sui fondi della palette scendeva a 3,86 contro il minimo di 4,5 — ora bianco
pieno e quattro tinte scurite, rapporto minimo 4,66. Aggiunte le etichette ai due nav dei filtri e
alle ricerche. **Le sei rimaste** sono tutte della stessa famiglia: `footer` e testata stanno dentro
il landmark principale invece che accanto. Sistemarle vorrebbe dire cambiare i tag in tutti i
generatori e i selettori corrispondenti nel CSS — più rumore che guadagno, nessun effetto pratico
per chi naviga con un lettore di schermo. **È un limite scelto, non una dimenticanza.**

**Bloccato sull'utente** (nessuno dei tre è aggirabile da qui):

- **Email di contatto** — senza non si possono pubblicare né il contatto nel footer né *Segnala un
  errore* sulle pagine citazione. Dettagli più sotto. **Non pubblicare l'email personale
  dell'utente senza che sia lui a indicarla.**
- **Dati per l'informativa privacy** — nome o ragione sociale ed email del titolare del
  trattamento: sono dati di un documento legale, non si inventano.
- **Link in entrata** — per questo sito la strada naturale sono insegnanti, biblioteche e blog
  letterari. Nessuna scorciatoia: comprare o scambiare link è nell'elenco delle cose da non fare.

- **Correzione di rotta sui lotti (2026-08-30), dettagli in `CATALOGO.md` §7:** stop agli autori
  nuovi, si porta a **4 citazioni** ciascuno gli autori gia' in archivio con piu' domanda di
  ricerca, con precedenza alle opere anteriori al Novecento. Motivo: 176 autori su 251 sono fermi
  a due citazioni e il Novecento resta il 58% dell'archivio
- ~~**Contatto e "Segnala un errore"**~~ **Chiuso il 2026-09-04.** L'utente ha creato
  `sottolineature@outlook.it` e indicato «Sottolineature» come titolare. Nel piede di ogni pagina
  ora ci sono *Scrivici* e *Privacy*; sulla pagina citazione un link **Segnala un errore in questa
  citazione** apre una mail con oggetto e URL gia' scritti — su un sito costruito sulla verifica
  delle fonti la segnalazione e' il controllo di qualita' piu' prezioso che ci sia, perche' chi
  scrive ha in mano il libro, e se deve spiegare da sola di quale citazione parla meta' delle
  segnalazioni non arriva
- ~~**Informativa privacy**~~ **Chiusa il 2026-09-04**, `/privacy/`, scritta sui fatti verificati
  nel codice e non su un modello: nessun cookie, nessuna statistica, nessun carattere tipografico
  da server esterni, nessun account; le quattro voci in `localStorage` (sottolineature, note, tema,
  contrassegno di riparazione) elencate una per una, col loro rovescio detto in chiaro — cancelli i
  dati del sito e non ci sono piu'. Dichiarati i registri di Vercel come responsabile del
  trattamento, la base giuridica per chi scrive, i diritti GDPR e il reclamo al Garante. Tolto nello
  stesso passaggio il `preconnect` a `covers.openlibrary.org`, rimasto in testa a ogni pagina
  citazione quando le copertine erano remote: da giorni sono tutte locali, e quella riga apriva una
  connessione a un terzo senza che ne arrivasse un'immagine — un contatto che l'informativa avrebbe
  dovuto dichiarare, tolto invece che dichiarato
- **Contesto per le ultime 2 citazioni** — Dostoevskij (Delitto e castigo), Sciascia (Il giorno della civetta): da ritentare solo se emerge una fonte primaria (es. testo del romanzo su Wikisource/Google Libri), non ha senso riprovare con le stesse ricerche generiche già fatte più volte
- **Sarah J. Maas e Leigh Bardugo** — restano da aggiungere (Rick Riordan fatto): nessuna citazione italiana verificabile trovata finora, serve una fonte tracciabile al testo pubblicato (anteprima Google Libri o editore), non solo blog/trame
- **Copertine per le 11 citazioni che ne sono ancora prive** — recuperate 32/43 in totale il 2026-08-28 (dettagli in LOG.md); delle 11 restanti, 2 sono poesie senza edizione autonoma (Leopardi, Pascoli — irrecuperabili), le altre 9 non hanno restituito su Open Library un'edizione con copertina disponibile nemmeno cercando per titolo originale (Kundera, Kafka "Il Castello", Simone Weil, Elif Shafak, Čechov, più Camus "L'estate" e Beauvoir "Il secondo sesso" scartati per copertine sbagliate/parziali) — probabilmente da lasciare alla tile placeholder
- **Stato della routine cloud automatica** — da riverificare con l'utente, non è implementabile in autonomia

- **Dati strutturati validati, 2026-09-04** — `tools/controlla_jsonld.py`, ora dentro `build.py`
  come `check_links.py`. Il JSON-LD e' l'unica parte del sito che non si vede guardandola: un
  valore invalido non rompe niente a schermo, sparisce solo il risultato arricchito. Ha trovato 42
  pagine con `datePublished` non ISO ("397-400 d.C. ca.", "IV secolo a.C.", "1349-1353" = mese
  tredici): ora `datePublished` esce solo per un anno pulito, il resto va in `temporalCoverage`.
  E ha fatto vedere che il `sameAs` verso Wikidata stava solo sui 257 hub autore, non sulle 749
  pagine che la gente trova davvero — Google non unisce i grafi fra pagine diverse, il
  collegamento va ripetuto dove serve. Aggiunto JSON-LD anche a /metodo/ (AboutPage) e /privacy/.
- **La stampa guardata per la prima volta, 2026-09-04** — le regole `@media print` c'erano da mesi
  ma nessuno aveva mai stampato il foglio. Uscivano il mailto "Segnala un errore" (una riga
  sottolineata che su carta non porta da nessuna parte) e, sulla raccolta personale, i pulsanti
  "Aggiungine altre" e "Stampa" — stampato. Il piede finiva con un trattino sospeso perche' quella
  pagina non aveva `data-url`. Sistemato, piu' una riga con la data della selezione: chi consegna
  un foglio di citazioni deve poter dire a quando risale.
- **Lezione: le regressioni si trovano solo guardando il risultato** — nello stesso passaggio sono
  usciti due difetti miei che nessun controllo automatico segnalava. La spiegazione di
  /le-mie-sottolineature/ restava sotto sei citazioni salvate (avevo tolto la riga che la
  nascondeva rendendola visibile senza JavaScript), e otto H1 dicevano "la frase di la volpe",
  "di il capitano Nemo" — nel titolo, nella descrizione e nel risultato di ricerca. Nessuno dei
  due rompeva il build.

- **Divisione della home (30 righe in HTML + il resto da JSON)** — misurata prima di scriverla,
  perche' tocca ricerca, filtri, sottolineature e ancore `#slug`, cioe' quattro cose che oggi
  funzionano. Misura su 390px con rete a 1,6 Mbps, 150ms di latenza e CPU rallentata 4x:

  | | home intera | home con 30 righe |
  |---|---|---|
  | LCP | 420 ms | 404 ms |
  | CLS | 0.013 | 0 |
  | load completo | 1,30 s | 0,67 s |
  | tempo bloccato (TBT) | 211 ms | 90 ms |
  | nodi | 8443 | 534 |
  | trasferito | 157 KB gz | 63 KB gz (+76 KB gz di JSON dopo) |

  Cioe': **LCP, che e' la metrica su cui Google giudica, non si muove** (la prima schermata e' il
  logo e la citazione del giorno, che stanno in testa al file in tutti e due i casi). Guadagni
  veri ma modesti: mezzo secondo sul load e 121 ms di TBT sotto un rallentamento 4x, che su un
  telefono vero sono ~30 ms. In cambio la ricerca smetterebbe di funzionare appena l'HTML e'
  letto e comincerebbe a funzionare quando arriva il JSON (piu' tardi di adesso), i byte totali
  scenderebbero solo del 15% (102 KB contro 120), e i 719 link alle citazioni sparirebbero dalla
  home, che smetterebbe di essere lo snodo da cui si raggiunge l'archivio (resta la paginazione
  di `/citazioni/`, quindi non e' fatale, ma e' una perdita).
  Il profilo della CPU dice che il tempo non se ne va nel nostro JS - il vocabolario della
  ricerca e' gia' costruito in ritardo, alla prima ricerca a vuoto, e nessuna nostra funzione
  supera i 20 ms - ma nel parsing e nel layout, che e' esattamente cio' che
  `content-visibility: auto` sulle card gia' contiene. **Non fatta.** Da riaprire solo se LCP
  supera 1,5 s o se l'archivio passa le ~1500 righe.

- **Copertine originali invece che italiane, 2026-09-04** — decisione dell'utente: «vanno bene anche
  le copertine originali, meglio di niente». Opere senza copertina da **169 a 111**, citazioni da 185
  a 121. Open Library non e' raggiungibile da nessuna delle due shell (l'egress consente solo i
  registri dei pacchetti e github): la ricerca e' passata dal browser dell'utente, come per Wikidata.
  Il titolo italiano da solo trova poco (45 su 169: Open Library indicizza *The Castle*, non *Il
  Castello*); il secondo passaggio traduce il titolo via Wikidata verificando che l'autore
  dell'elemento sia il nostro, e ne aggiunge 42. Delle 87 trovate ne sono rimaste **58**: 21
  puntavano a un altro libro dello stesso autore (*L'estate* dava *The Myth of Sisyphus*,
  *L'Assommoir* dava *Nana*) e 8 sono cadute guardando il provino — due erano il libro sbagliato,
  cinque erano rilegature mute (a 60px un rettangolo blu senza scritte non si distingue da
  un'immagine rotta, e la piastrella segnaposto e' piu' onesta), una aveva sopra il codice a barre
  di una biblioteca. Le immagini stanno in `assets/covers/` come le altre: l'informativa dichiara
  che il sito non contatta server esterni, e resta vero.
- **Convivenza fra due sessioni: il file risalvato dalla memoria** — episodio del 2026-09-04, il
  piu' costoso finora. Le 64 copertine appena committate sono tornate vuote perche' l'altra
  sessione aveva `data/citazioni.json` in memoria da prima e lo ha risalvato: nessun conflitto
  git, nessun errore, solo il lavoro sparito. **Regola: prima di risalvare un file condiviso,
  rileggerlo dal disco.** E per rimediare non si ripristina il file intero dal proprio commit —
  sarebbe lo stesso errore al contrario — ma si riporta il solo campo perduto dove adesso e'
  vuoto, dopo aver verificato che il diff tocchi quel campo e nient'altro
  (`tools/riapplica_copertine.py`).
- **Il lock di git non si cancella al buio** — le due sessioni condividono `.git`. Un
  `.git/index.lock` puo' essere un processo vivo dell'altra sessione: cancellarlo le rompe il
  commit sotto le mani. Da distinguere prima: un lock **a zero byte, fermo da minuti, con HEAD
  che non si muove e il branch allineato al remoto** e' un residuo; uno che cresce o accompagna un
  HEAD che avanza e' vivo, e allora si aspetta. Aspettare costa due minuti, sbagliare costa un
  commit altrui.

- **Sitemap mandata a Search Console il 2026-09-04** — `https://sottolineature.it/sitemap.xml`,
  1.119 URL, file unico (non un indice), dichiarata anche in `robots.txt`. Chiesta l'indicizzazione
  di `/privacy/`, l'unica pagina mai segnalata prima. **Da qui parte l'unica attesa che conta**: fra
  il 10 e il 12 settembre si guarda quante pagine sono entrate davvero, quali hub ricevono
  impressioni e con quali chiavi. Quel dato riordina tutta la coda dei contenuti, che finora e'
  stata ordinata a intuito. Finche' non c'e', ogni priorita' e' una scommessa: se le pagine
  indicizzate sono poche decine invece di mille, il problema non e' nessuno di quelli in coda.

- **Verifica dei 58 contesti riscritti, 2026-09-04** — misurati e letti, non solo contati.
  Lunghezza: tutti fra 60 e 90 parole (min 60, mediana 65, max 78). Zero aprono con la
  collocazione o una formula generica. Zero ripetono, nei primi 155 caratteri, le parole piene
  della citazione. Letti per esteso, dicono chi parla, dove siamo e cosa c'e' in gioco: il livello
  e' quello del modello di 6-ter. **Unica falla, tre casi su 58**: anticipavano come finisce il
  libro, e la regola non c'era — ora e' in 6-ter.
- **Sonnet committa solo `data/citazioni.json`, e non sempre** — verificato commit per commit: i
  cinque lotti "Descrizione" hanno toccato **un file ciascuno**, zero pagine rigenerate, mentre
  altri suoi commit (`21c82ad3`) ne includevano 750. Per mezza giornata cinque lotti di contenuto
  non sono mai arrivati in linea: il sito serviva l'HTML committato, e quello era vecchio. Se ne e'
  accorto per caso il commit delle storie, che li ha portati dentro. **Va messo nel comando ogni
  volta**: a fine lotto `python3 tools/build.py` e commit dell'HTML rigenerato, non solo del dato.

- **La sezione condividi rifatta, 2026-09-05** — tre cose insieme, chieste dall'utente. **Reels non
  e' la storia**: stessa tela 1080x1920, ma sotto didascalia, audio e pulsanti coprono ~310px
  contro i ~220 delle storie, e a destra la colonna di like/commenti ne mangia ~110, che con
  l'inserto della storia (72) passavano sopra la cornice. Formato suo: cornice a 132 per lato,
  piede a 336, colonna di testo stretta a 732px - il prezzo si paga volentieri per non avere il
  logo sotto un pulsante. Verificato sovrapponendo le zone rosse alle tre immagini, con una
  citazione breve e una lunga. **L'anteprima**: `downloadQuoteImage` disegnava e scaricava in un
  colpo, quindi non c'era modo di far vedere cosa sarebbe uscito; separata in `disegnaCitazione`
  che restituisce il canvas, e l'anteprima nel pannello usa lo stesso disegno - quello che si vede
  e' il file, non un'approssimazione. **Un gesto solo**: lo sfondo parte gia' sul tema con cui si
  legge e a scaricare e' un pulsante che lo dice, invece del pulsante dello sfondo che lo faceva
  di nascosto.
- **La trappola della specificita', terza volta** — `.share-choice button` (0-1-1) batteva
  `.share-go` (0-1-0): il pulsante restava grigio come gli altri e diventava oro solo al passaggio
  del mouse, perche' li' la specificita' saliva. Identico a `.site-nav` e a `.filter-block`. **In
  questo foglio una regola nuova su un elemento dentro `.share-choice`, `.site-header`,
  `.filter-block` va scritta con due classi**, non si sposta la regola piu' in basso. E il modo per
  accorgersene e' leggere il colore calcolato, non guardare lo scatto: al passaggio del mouse
  sembrava giusto.

- **Un totale che si riscrive a mano prima o poi mente — 2026-09-06.** Il rapporto di `build.py`
  stampava 1157 URL indicizzabili mentre `sitemap.xml` ne conteneva 1158: `total_pages` e
  `total_indexable` erano due somme con dentro costanti (`2 + ... + 3 + ... + 1 + ... + 1`) da
  aggiornare a mano, e quando `/privacy/` era entrata nella sitemap nessuno aveva toccato il `2`.
  Il file era giusto, il numero stampato era vecchio di una pagina. Ora la sitemap si costruisce
  come lista e il rapporto conta quella. **Regola generale: un numero di controllo si deriva
  dall'artefatto prodotto, non si ricalcola in parallelo** — due strade per lo stesso totale
  divergono sempre, e quella che diverge in silenzio e' il rapporto, cioe' proprio cio' che si
  guarda per accorgersene.

- **Verifica in produzione del 2026-09-06** — dopo il push: `/raccolte/viaggio/` serve 34 schede
  con canonical giusto, `/raccolte/viaggio-e-cammino/` e la citazione tolta ad Arendt redirigono
  entrambe, la sitemap in linea non contiene piu' i due URL rimossi, zero link morti fra le 30
  voci dell'indice raccolte, 404 corretto, `robots.txt` e `feed.xml` a posto. Nota sugli hub
  autore: la soglia `MIN_INDEXABLE_QUOTES = 3` **non morde**, perche' la condizione e'
  `count >= 3 or bool(intro_paragraphs)` e un'introduzione ce l'hanno tutti. Sono quindi indicizzati
  128 hub autore con una o due citazioni. Non e' un errore — l'introduzione e' testo originale — ma
  e' la misura piu' onesta della forma dell'archivio: 257 autori per 747 citazioni, largo e poco
  profondo, mentre la domanda misurata in `data/keywords.json` sta sulle poche opere famose.

- **Le copertine: il blocco era la query, non l'archivio — 2026-09-06.** Per due giri la coda ha
  detto che le opere rimaste «non hanno un'immagine su Open Library nemmeno col titolo originale».
  Misurato: **col titolo italiano 3 copertine su 60, col titolo originale 12 su 15.** Open Library
  indicizza le edizioni inglesi e originali, non le traduzioni italiane — cercare «Tess dei
  d'Urberville» non trova niente, «Tess of the d'Urbervilles» trova tutto. La lezione oltre le
  copertine: **quando una fonte esterna "non ha" quello che cerchiamo, prima di dichiararla vuota
  si controlla di averla interrogata nella sua lingua.**

- **Il trasporto dal Chrome dell'utente, ricetta che funziona — 2026-09-06.** Open Library, Google
  Books e Wikipedia sono irraggiungibili da **entrambe** le shell (riverificato). L'unico canale e'
  il browser dell'utente, e regge: `covers.openlibrary.org` manda gli header CORS, quindi dalla
  pagina si leggono i byte e si calcola lo SHA-256. Non passare le immagini in base64 nella
  conversazione (1,6 MB di archivio = migliaia di righe): si impacchetta **un solo TAR** costruito
  a mano in JavaScript, un unico `<a download>` — cosi' Chrome non blocca niente, che e' quello che
  aveva fermato il giro del 4 settembre — e il file arriva in `~/Downloads`, cartella collegata.
  Due dettagli che servono: Chrome lo lascia per un po' come file temporaneo nascosto
  (`.Qxxxx.com.anthropic.claudefordesktop.*`), che si puo' copiare subito senza aspettare; e
  **l'impronta va nel manifest e sull'archivio intero**, perche' e' l'unica cosa che avrebbe
  smascherato i due file troncati in silenzio del giro precedente (48 su 48 integri, questa volta).

- **Guardarle resta obbligatorio — 2026-09-06.** Su 48 candidati con titolo e autore
  corrispondenti, **11 erano da buttare**: «An Enemy of the People» era l'adattamento di **Arthur
  Miller**, non Ibsen; «Ed e subito sera» una pagina di note bibliografiche; «L'Assommoir» la
  fotografia di due volumi su uno scaffale; sei erano legature anonime senza titolo leggibile.
  Nessuno di questi errori e' visibile nei metadati: si vedono solo guardando. Il provino a
  contatto (PIL sul Mac, due PNG da 24 riquadri con titolo cercato e titolo trovato sotto ogni
  immagine) costa un minuto e li trova tutti.

- **I primi dati di Search Console, 2026-09-08.** 107 pagine indicizzate su 1.226 inviate; motivo
  su 1.012: «Rilevata, ma attualmente non indicizzata», sorgente «Sistemi di Google». Nessun
  guasto tecnico: le trova tutte e sceglie di non tenerle. 218 impressioni, 6 clic, posizione
  media 29,3, 73 query. **Le query dicono una cosa sola: la gente cerca la frase singola, e la
  ricorda male.** Sei varianti storpiate di «amor ch'a nullo amato amar perdona» fanno 23
  impressioni; ci sono «tutti per uno uno per tutti *significato*» e «*citazione* rosa
  shakespeare» — la parola in piu' dice cosa vogliono, non cosa c'e' scritto. **La sola query in
  prima pagina e' «frasi sullo sguardo», posizione 4,0: una raccolta tematica.** Le pagine
  citazione delle frasi celebri escono fra 32 e 64 — contro gli aggregatori quella guerra oggi
  non si vince; sulle tematiche la concorrenza e' sottile e una raccolta con un'introduzione
  scritta batte una lista automatica. **Attenzione al peso della prova: e' una query e due
  impressioni.** Da qui l'esperimento delle sei raccolte nuove, che serve a confermarla o a
  smentirla in una settimana.

- **La ricerca del sito non trovava il verso piu' cercato del sito — 2026-09-08.** Era
  `haystack.indexOf(term)`, sottostringa sul testo intero, e `normalize()` toglieva accenti e
  maiuscole ma non la punteggiatura. Nel testo c'e' «Amor, ch'a nullo...» con la virgola: cercare
  il verso **scritto giusto** dava zero. Corretto: punteggiatura a spazi, confronto per parole
  invece che per sottostringa, parole di tre lettere o meno non pretese (nel verso non c'e'
  «che», c'e' «ch'a»), vocabolario delle correzioni esteso al testo delle citazioni. **La lezione
  che vale oltre questo caso: le funzioni si provano con gli input veri degli utenti, non con
  quelli che ha in testa chi le ha scritte.** Nessuno aveva mai cercato una citazione copiandola.
  Costo del compromesso, da tenere d'occhio: «tutti per uno, uno per tutti» passa da 1 a 35
  risultati. Se dara' fastidio, la cura e' ordinare per numero di parole che combaciano, non
  tornare alla sottostringa.

- **Due difetti da telefono, stessa radice: il telefono non e' un desktop stretto — 2026-09-08.**
  (a) *Lo schermo tremava scorrendo*: la barra di ricerca agganciata restituiva lo spazio
  allungando la **sentinella**, cioe' l'elemento che l'IntersectionObserver osserva — un ciclo che
  si alimenta da solo, innescato su iPhone dalla barra degli indirizzi di Safari che si ritrae e
  cambia l'altezza della finestra. Ora lo spazio lo restituisce uno spaziatore **sotto** la barra.
  **Regola: non modificare mai l'elemento che un observer sta osservando.** (b) *iOS zoomava
  aprendo le note*: qualunque campo sotto i 16px fa ingrandire la pagina, e poi non si torna
  indietro. Erano a 13,6px le note e la ricerca dell'intestazione.

- **I pulsanti stavano dopo il contesto — 2026-09-08.** Su 812px di schermo la riga «Copia /
  Condividi / Sottolinea» cadeva a 1126px: una schermata e mezza sotto la citazione, oltre tutto
  il contesto e il blocco fonte. Contesto e fonte sono usciti dalla scheda e vanno dopo i
  pulsanti (556px). L'ordine adesso e' **la frase, cosa farne, cosa significa**. Bersagli per il
  pollice portati da 32 a 44px, che e' la soglia raccomandata da Apple.

- **Reels come formato di condivisione predefinito — 2026-09-08**, su richiesta esplicita
  dell'utente. Fino a oggi il pannello «Condividi» si apriva su «Post» (4:5), scelto in origine
  perche' il piu' tollerante — visibile senza ritagli sia in un post sia in una storia. Ora si
  apre gia' su «Reels» (9:16, i margini dedicati del 2026-09-05) su tutte e tre le superfici che
  condividono un'immagine: la citazione in evidenza in home, ogni pagina citazione, e
  «Le mie sottolineature» (che non ha un pannello di scelta e passava il formato direttamente:
  cambiato da `'post'` a `'reels'` nella chiamata). Cambiato `DEFAULT_SHARE_FORMAT` in
  `assets/share.js`, l'`aria-pressed` iniziale dei tre pulsanti e la variabile `formatoScelto` in
  `templates/home_template.html` e `tools/generate_quote_pages.py`. «Post» e «Storia» restano
  scelte a un tocco, non sono state tolte.
- **Il Reel non era centrato — 2026-09-08, segnalato dall'utente appena diventato il formato
  predefinito.** `marginTop` era 152 e `marginBottom` 336: tecnicamente corretto (la cornice
  restava comunque fuori dalla zona coperta da didascalia e pulsanti), ma guardato come immagine
  — non dentro il lettore Reels — sembrava spostato in alto. Cornice ora simmetrica,
  `marginTop = marginBottom = 336`: il margine sotto resta quello che serve a superare
  l'interfaccia di Instagram, quello sopra cresce fino a fargli eco invece di restare il minimo
  tecnico. Verificato **misurando i pixel**, non a occhio (regola del progetto): il centro
  verticale del riquadro coincide col centro della tela — offset 0 — su citazione corta e lunga,
  chiaro e scuro. Prezzo: cornice piu' bassa (1248px contro 1432), il testo piu' lungo del sito
  la riempie comunque restringendosi come su ogni altro formato.

- **Il CLS della home era 0,085, adesso e' 0 — 2026-09-09.** Tre cause, trovate misurando e non
  guardando: (a) il **menu** veniva traslocato nella pagina da `moveNav()`, che sta in fondo,
  dopo `assets/home-resto.js` — script sincrono da 790 KB che su un telefono lento tiene fermo il
  parser cinque secondi: il menu arrivava a pagina disegnata e spingeva giu' la citazione di
  49px. Ora un piccolo script sposta il nodo subito dopo l'apertura di `#page`, prima del primo
  disegno. (b) **Ricerca e filtri** sul telefono si mostrano *sopra* la citazione del giorno ma
  nell'HTML stanno *sotto* (li mette al loro posto `order`): finche' il parser non li leggeva, la
  citazione veniva disegnata 119px piu' in alto e poi scendeva. Lo spazio ora e' riservato da due
  regole `:has()` sul marchio, che **smettono di valere nella stessa passata di layout in cui
  l'elemento arriva** — nessun JavaScript deve azzeccare il momento giusto per togliere la
  riserva. (c) La **citazione del giorno** la sceglieva solo il browser leggendo le 836 card, che
  arrivano con `home-resto.js`: per cinque secondi si leggeva quella scritta nel modello e poi
  cambiava sotto gli occhi. Ora la sceglie la build e una tabella dei trenta giorni seguenti
  (9 KB nell'HTML) la tiene giusta anche senza ricostruire il sito.
  **Due lezioni che restano.** La prima: quando l'ordine visivo e l'ordine dell'HTML non
  coincidono, il browser disegna secondo l'HTML e poi corregge — e ogni correzione e' un salto;
  `:has()` e' il modo di riservare lo spazio senza affidarsi a un tempo. La seconda: misurare
  **una variante alla volta**. La tabella della citazione del giorno, da sola, ha *peggiorato* il
  CLS (0,062 fisso invece di 0,023-0,077 a caso), perche' lo script in piu' faceva fermare il
  parser proprio prima della ricerca; sembrava un peggioramento e invece era il salto (b) che
  finalmente si mostrava tutte le volte. Banco: Playwright 390x844, 1,6 Mbps / 150 ms / CPU 4x,
  cinque-sette giri per variante, mediana e caso peggiore — con un giro solo si conclude il
  contrario del vero.

- **Search Console, primo dato vero sull'indicizzazione — 2026-09-10.** 107 pagine indicizzate su
  1.120, e delle 1.013 escluse **1.012 per un solo motivo: «Rilevata, ma attualmente non
  indicizzata»**. Nessun blocco robots, nessun errore server, nessun `noindex` sbagliato, nessun
  404: la parte tecnica e' a posto. Le prime venti indicizzate sono 14 foglie, 5 hub e la home —
  **nessun tipo di pagina e' escluso**, quindi non e' un problema di architettura ne' di
  collegamenti interni. E' quota di scansione: un dominio di tre settimane che nessuno cita non
  se la merita ancora. **La lezione che vale per il futuro:** su un sito nuovo, «rilevata ma non
  indicizzata» in massa non e' un bug da cercare nel codice, e la tentazione giusta da resistere
  e' pubblicare altre pagine — con mille indirizzi gia' in coda, ogni URL nuovo divide la stessa
  quota. Si migliora quello che c'e', si aspetta, e i link li porta chi ha un nome, non il
  generatore. Primi 7 clic dalla ricerca nella stessa settimana: prima erano zero.

### Idee scartate (per memoria, non riproporre senza nuovo contenuto)
- Tag "Giallo/Poliziesco" e "Avventura": solo 1-2 titoli a testa sul sito, troppo pochi per un filtro utile
- Centrare il logo dell'immagine condivisa sul baricentro dell'inchiostro invece che sull'ingombro: provato e bocciato, spostava il logo troppo a sinistra. Su questo lockup l'occhio legge i bordi, non la massa. La soluzione giusta al "non sembra centrato" è stata invece allargare l'URL sotto, che fa da base stabile.
- Filetto dorato tra citazione e attribuzione: rimosso, "sembrava messo a caso" — galleggiava in uno spazio già vuoto senza separare nulla. La gerarchia la fa la tipografia, non le linee.
- Due pulsanti di condivisione ("storia" e "post") per far scegliere il formato: provati e rimossi, appesantivano l'interfaccia. Il pulsante resta uno solo e il formato lo decide il codice (`DEFAULT_SHARE_FORMAT`). Entrambi i formati restano definiti in `SHARE_FORMATS`, così cambiare scelta è una riga.
