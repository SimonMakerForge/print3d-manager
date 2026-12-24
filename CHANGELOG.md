# Novità / Changelog

Le versioni dalla 2.44 alla 2.48 non sono state pubblicate su GitHub: le loro novità sono raccolte qui sotto.
Versions 2.44 to 2.48 were not released on GitHub: their changes are collected below.

## V2.50 - 2026-12-24

### Italiano

**Importazione CSV**
- Fix: importando un CSV si cancellavano le bobine registrate, lo storico dei prezzi e i materiali con lo stesso nome di un altro. Ora si aggiornano solo i campi presenti nel file e tutto il resto rimane
- Nuovo: prima di importare, una finestra mostra materiali nuovi, modificati e rimossi, e avvisa se si perdono bobine; i dati cambiano solo dopo la conferma
- I materiali con lo stesso nome si distinguono per marca, codice e colore
- Se il prezzo di un materiale si calcola dalle bobine, quello del CSV non lo sostituisce e la riga viene segnalata

**Lingua**
- Completata la traduzione in inglese: preventivi, magazzino, importazioni, impostazioni, avvisi, lista materiali e lista ricevute
- I nomi dei filamenti seguono ovunque la lingua scelta per i colori, anche nel PDF interno, nelle ricevute, nelle liste e negli avvisi

### English

**CSV import**
- Fix: importing a CSV deleted registered spools, price history and materials sharing their name with another one. Now only the fields in the file are updated and everything else is kept
- New: before importing, a window shows new, changed and removed materials and warns if spools would be lost; data changes only after you confirm
- Materials with the same name are told apart by brand, code and color
- If a material's price is calculated from its spools, the CSV price does not replace it and the row is reported

**Language**
- English translation completed: quotes, inventory, imports, settings, alerts, material list and receipt list
- Filament names follow the language chosen for colors everywhere, including the internal PDF, receipts, lists and alerts

## V2.49 - 2026-12-24

### Italiano

- Fix: il costo dei materiali usa ovunque il prezzo registrato nel preventivo, così nel PDF interno le righe e il totale coincidono. Gli importi già salvati non cambiano: nei preventivi precedenti può restare una piccola differenza
- Fix: eliminando una stampa insieme al suo modello, gli altri modelli del preventivo mantengono i prezzi registrati
- Aggiornati Electron (45) e le altre dipendenze, con correzioni di sicurezza

### English

- Fix: material costs now use the price recorded in the quote everywhere, so rows and total match in the internal PDF. Amounts already saved do not change: older quotes may still show a small difference
- Fix: when deleting a print together with its model, the other models in the quote keep their recorded prices
- Updated Electron (45) and other dependencies, including security fixes

## V2.44 - V2.48 - 2026-12-23

### Italiano

**Stampe fallite**
- Nuovo: per ogni stampa fallita si indicano il tempo trascorso e il filamento consumato; costi e statistiche usano questi dati
- Nuovo: nei preventivi cliente le stampe fallite non sono addebitate; il loro costo resta a tuo carico e riduce il profitto
- Nuovo: un preventivo con stampe fallite si può completare comunque, e poi riaprire
- Il magazzino si adegua alla differenza se la stampa era già stata scalata, restituendo i grammi alle bobine

**Preventivi e ricevute**
- Nuovo: se prezzi o tariffe sono cambiati, modificando un preventivo si sceglie se mantenere i costi registrati o ricalcolarli
- Nuovo: il PDF per il cliente elenca i materiali usati e il totale di ogni modello
- Fix: nel PDF per il cliente la somma delle righe coincide con il totale salvato
- Fix: nella ricevuta la ritenuta d'acconto veniva sottratta due volte
- Fix: modificando una stampa collegata, si aggiornano anche i totali del preventivo
- Fix: annullando la modifica di un preventivo, alcune modifiche restavano comunque
- Fix: duplicando un preventivo si creano anche le sue stampe, e la copia non eredita più la ricevuta
- L'avviso di variazione prezzi non appare più sui preventivi completati o annullati

**Dashboard**
- Rinnovata: costi interni, fatturato, profitto e stampe fallite, andamento degli ultimi 12 mesi, composizione dei costi, ore, energia e filamento

**Magazzino e dati**
- Fix: il prezzo medio di un materiale non cambia più consumando filamento
- Fix: il costo di una stampa già completata non viene più ricalcolato con i prezzi di oggi
- Fix: dopo mezzanotte veniva proposta la data del giorno prima
- Fix: la numerazione delle ricevute è ora inclusa nel backup
- Fix: dopo aver scollegato il file di sessione, al riavvio l'app si ricollegava da sola
- Elenco stampe: più spazio al titolo del progetto

### English

**Failed prints**
- New: for each failed print you enter the elapsed time and filament used; costs and statistics use these figures
- New: in customer quotes, failed prints are not charged; their cost is borne by you and reduces profit
- New: a quote with failed prints can be completed anyway, and reopened later
- If stock had already been deducted, it is adjusted by the difference, returning grams to the spools

**Quotes and receipts**
- New: if prices or rates have changed, editing a quote lets you keep the recorded costs or recalculate them
- New: the customer PDF lists the materials used and the total for each model
- Fix: in the customer PDF, rows now add up to the saved total
- Fix: withholding tax was subtracted twice in receipts
- Fix: editing a linked print now also updates the quote totals
- Fix: some edits were kept even after cancelling a quote edit
- Fix: duplicating a quote now also creates its prints, and the copy no longer inherits the receipt
- The price change warning no longer appears on completed or cancelled quotes

**Dashboard**
- Redesigned: internal costs, revenue, profit and failed prints, last 12 months trend, cost breakdown, hours, energy and filament

**Stock and data**
- Fix: a material's average price no longer changes as filament is used
- Fix: the cost of a completed print is no longer recalculated at today's prices
- Fix: after midnight, the previous day's date was suggested
- Fix: receipt numbering is now included in backups
- Fix: after disconnecting the session file, the app reconnected to it on restart
- Print list: more room for the project title
