# Gestionale per un bar | case study (in costruzione)

> Il codice è privato: è il gestionale di un'attività reale, che qui non nomino. Il progetto è in costruzione: racconto cosa esiste già e cosa arriverà.

Un bar con cucina deve tenere sotto controllo magazzino, scadenze, HACCP, fornitori e costi, quasi sempre a mano e su carta. Sto costruendo un **gestionale da telefono**, installabile come app, con un **assistente AI** che legge bolle e fatture e prepara il resoconto del mattino. L'assistente propone, una persona conferma.

**Stack:** Vite 8 · TypeScript · lit-html · Firebase (Auth, Firestore, Storage, Cloud Functions su Node 24, Secret Manager, Scheduler) · Claude via OpenRouter · zxing-wasm (codici a barre) · pdf-lib · Vitest e test delle regole su emulatore

**In numeri:** circa 38.000 righe di TypeScript, 35 funzioni server, oltre 360 test automatici.

---

## Cosa c'è già

**Magazzino e HACCP**
- Arrivo della merce con il codice a barre, lotto, scadenza e controlli all'arrivo.
- "Apri o usa": dice quale confezione usare prima e ricalcola la scadenza dopo l'apertura.
- Scadenze, inventario luogo per luogo, storia dei lotti, richiami con avviso su tutti i telefoni.
- Schede HACCP firmate dal telefono, non conformità e PDF pronto per i controlli.

**Fornitori, prodotti e ricette**
- Listini con la storia dei prezzi.
- Confronto fra prezzo concordato, bolla e fattura, con l'email di contestazione già scritta.
- Ricette con food cost e allergeni calcolati, preparazioni con lotto interno ed etichetta.

**Assistente AI**
- Legge foto e file di bolle e fatture (anche Excel e Word) e prepara una bozza da confermare.
- Resoconto del mattino, ruoli e permessi per persona, export PDF ed Excel.

## Cosa arriverà

Dipendenti e turni, sito e prenotazioni, collegamento a cassa, POS e comande.

## Le scelte tecniche che contano

1. **L'AI non scrive mai da sola.** Non ha strumenti per creare movimenti, lotti o schede HACCP: prepara bozze con uno schema fisso e una persona conferma. Ha un tetto di spesa giornaliero controllato dal server.
2. **Funziona senza rete.** In cantina non c'è segnale: service worker, copia dei dati sul telefono e coda delle foto ridotte a circa 300 KB.
3. **Due telefoni offline non si pestano.** Il telefono registra i fatti, il server calcola la giacenza sommandoli: niente sovrascritture.
4. **Stesse regole su telefono e server.** Lotti e scadenze vivono in un pacchetto condiviso: il telefono mostra subito il risultato, il server tiene quello che conta.
5. **Dati sensibili separati.** Costi e fatture stanno in documenti a parte, perché Firestore protegge documenti interi e non singoli campi; regole collezione per collezione con test automatici e storico di ogni modifica.

---

### In English

A phone-first back office for a bar with a kitchen, currently in development: goods receiving with barcodes, lots and expiry dates, HACCP checklists signed on the phone, recalls, supplier price lists with delivery-note and invoice checks, recipes with food cost and allergens, and an AI assistant that reads delivery notes and invoices into drafts a person confirms. Vite, TypeScript and Firebase, offline-first with event-sourced stock, shared domain rules between client and server, and 360+ automated tests. Code is private.
