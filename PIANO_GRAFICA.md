# OMBRE DEL FATO — Piano della Passata Grafica

**Scopo:** guida operativa per la passata grafica finale (pixel-art, 32 colori per dimensione, dithering pesante stile 1988). Da eseguire **a contenuti congelati** (tutte le 7 dimensioni + finale + meccaniche). Il renderer è già data-driven e disaccoppiato dalla logica: questa passata **non tocca il gameplay**, solo il livello visivo.

Riferimenti: GDD §2 (Direzione artistica), §7 (le 7 dimensioni). Stato motore attuale: canvas `#vp` 320×200 upscalato, `PALS[dim]`, dither `pat()`, `render()`/`drawFront`/`drawSide`, `drawPortrait(id,fr)`, `lightDepth()`, `buildMapCanvas()`.

---

## 0. Quando partire (prerequisiti)
- [ ] Tutte le dimensioni 1–7 implementate (mappe, mostri, boss, meccaniche).
- [ ] Finale (Il Telaio / Tharkun) e doppio epilogo implementati.
- [ ] Roster mostri e oggetti **congelato** (nessun taglio/aggiunta previsto).
- [ ] Bilanciamento validato (così non si rimette mano alle meccaniche che richiederebbero nuovi stati visivi).

Motivo: un look a dithering pesante e palette fissa è coerente solo se prodotto in **un'unica passata disciplinata** su un set di asset definitivo. Farlo a pezzi su un gioco in evoluzione causa style drift e rilavorazioni.

---

## 1. Principi e vincoli (non negoziabili)
- **Risoluzione logica:** finestra 3D 320×200 (GDD cita 640×400: valutare raddoppio del canvas logico a 640×400 con upscale intero — decidere in fase 1).
- **Niente anti-aliasing / niente interpolazione:** `image-rendering:pixelated`, movimento a scatti, rotazioni 90°, profondità max 4 caselle (già così).
- **32 colori per dimensione**, con una quota **riservata e condivisa** per UI/effetti (vedi §4). Disciplina ferrea: nessun colore fuori palette.
- **Dithering ordinato Bayer 4×4** come tecnica primaria per gradienti (luce torcia, profondità, ombre, transizioni di tinta). 3 livelli di luce torcia: pieno · dither 50% · nero (GDD §2.2).
- **Coerenza per dimensione:** ogni dimensione ha tileset murario e palette dominante distinti (§7 GDD).
- **Leggibilità prima dell'estetica:** testo log, HP/SP e icone di stato devono restare leggibili anche con dithering forte.

---

## 2. Scaffolding tecnico (da fare PRIMA degli asset)
Pezzi di codice riutilizzabili che vincolano lo stile; vanno costruiti per primi così ogni asset nasce conforme.
- [ ] **`bayer4(x,y,level)`**: matrice Bayer 4×4 + funzione che, dati due colori e un livello (0–16), restituisce il pattern dither (sostituisce/estende `pat()` a 4 punti attuale).
- [ ] **Palette manager:** struttura `PAL[dim] = [c0..c31]` (32 hex). Helper per indice→hex; **validazione** in fase di build (≤32 colori, N riservati). I muri `f0–f3/s0–s3` attuali diventano indici nella palette.
- [ ] **Sistema tileset murario data-driven:** ogni dimensione referenzia un set di "facce" (fronte/lato a 4 profondità) generate da una texture base + rampa di dithering per profondità e luce. `drawFront`/`drawSide` leggono il tileset invece dei colori piatti.
- [ ] **Sistema sprite/ritratti:** decidere tra (a) ritratti **procedurali** raffinati (come ora, ma a palette indicizzata) o (b) **sprite-sheet** 64×64 a 2–4 frame caricati come dati. Convenzione: griglia, indici palette, frame di animazione (respiro/occhi/fiamma).
- [ ] **3 livelli di luce torcia** centralizzati in `lightDepth()` → mappa su 3 rese (pieno / dither 50% / nero) usando Bayer.
- [ ] **Caricamento asset:** definire se le texture sono generate a runtime (procedurali, come ora) o asset esterni (PNG indicizzati). Preferenza: **embedded/procedurale** per restare single-file, salvo necessità.

Costo: contenuto. È l'unico blocco che conviene anticipare anche prima del congelamento contenuti, perché definisce lo standard a cui tutti gli asset si conformano.

---

## 3. Inventario asset (cosa disegnare)

### 3.1 Tileset murari (per dimensione) — 8 set
| # | Dimensione | Tileset | Palette dominante |
|---|---|---|---|
| Hub | Rifugio di Vharen Brae | pietra spettrale | viola/grigi, cielo "Telaio" |
| 1 | Catacombe | pietra_grezza | grigi/seppia |
| 2 | Korr, Regno di Cenere | basalto_lavico | rossi/neri |
| 3 | Pianto di Ghiaccio | ghiaccio_venato | ciano/blu |
| 4 | Selva Strangolante | legno_marcio | verdi acidi |
| 5 | Ferro-Sogno | circuiti_corrotti | magenta/verde fosforo |
| 6 | Ossario degli Dèi | ossa_fuse | avorio/oro spento |
| 7 | Il Telaio (finale) | vuoto_stellare | nero/stelle |

Per **ogni** tileset servono: parete fronte (4 profondità) · parete lato (4 profondità) · pavimento + soffitto (o cielo per hub/Telaio) · **porta** · **porta-enigma** (con runa) · **scala** (su/giù) · **muro segreto** (indistinguibile dal muro finché rivelato) · 1–2 **prop ambientali** decorativi per varietà.

### 3.2 Ritratti mostri (64×64, 2–4 frame d'animazione)
Esistenti (da rifinire a palette indicizzata):
- Dim 1: Ratto Tombale, Scheletro, Zombi, Ghoul, Spettro Cinereo, **Becchino Ridente** (boss).
- Dim 2: Cenerino, Salamandra di Brace, Mastino di Magma, Mago Cinereo, Golem di Fuliggine, **Madre Brace** (boss).
- Dim 3: Lupo di Ghiaccio, Cantore Minore, Spettro Gelido, Troll del Gelo, **Cantore Bianco** (boss).
Da creare con le dimensioni 4–7 (stimare ~5 mostri + 1 boss per dimensione → ~24 ritratti aggiuntivi), incluso **Tharkun** (boss finale, possibili più fasi/forme).

### 3.3 NPC e servizi dell'hub (ritratti/insegne 64×64)
- Oste della Taverna · Garz il Monco (Emporio) · Sacerdote del Tempio · Commissione di Revisione · il Nexus (archi/portali animati).

### 3.4 UI e cornici
- Cornice finestra 3D · pannello party · log · barra comandi · modale.
- **Font bitmap** dedicato (sostituire il monospace di sistema) per il look 80s.
- **Bussola**, **automap** (overlay 7×7), **hint bar**.
- **Icone di stato** (badge): OK/AVV/VEC/PIE/PAZ/MOR/POL con i colori GDD §2.2.
- Barre/indicatori HP/SP (con i colori già presenti per HP basso).
- **Icone oggetti** per lo zaino/Emporio (armi, armature, scudi, strumenti, consumabili, oggetti magici "misteriosi").

### 3.5 Schermate intere
- **Titolo/intro** (già abbozzata) · selezione/creazione party · **game over** (TPK / "Il Telaio") · **vittoria** ed **epilogo doppio** (ricuci vs ruba il Fato) · schermata portale/Nexus.

### 3.6 Effetti
- Fiamma torcia tremolante (già abbozzata nei ritratti) · flash danno (già presente) · particelle per dimensione (cenere a Korr, neve a Ghiaccio, scintille/circuiti a Ferro-Sogno, stelle al Telaio) · transizioni tra mappe/discesa scale · effetto "spinner"/teletrasporto · accecamento/buio.

### 3.7 Mappa cartacea esportabile
- Restyle di `buildMapCanvas()` coerente col font e i simboli bitmap definitivi.

---

## 4. Struttura palette (32 colori per dimensione)
Schema proposto (adattabile): **24 specifici + 8 condivisi**.
- **0–7 (8) muri/architettura** della dimensione (rampa di 8 toni per dithering profondità+luce).
- **8–15 (8) ambiente/pavimento/prop/effetti** della dimensione.
- **16–23 (8) creature** dominanti della dimensione (tinte tipiche dei mostri locali).
- **24–31 (8) CONDIVISI** tra tutte le dimensioni: nero, bianco/avorio (testo), rosso (danno/morte), verde (OK), giallo-oro (HP/oro), magenta (status), azzurro (PIE), grigio (UI). Servono per UI/status leggibili ovunque.

Regola: la UI e gli status usano **solo** gli 8 condivisi → restano coerenti e leggibili in tutte le dimensioni; i muri/creature ridefiniscono i 24 specifici.

---

## 5. Pipeline di dithering
- **Bayer 4×4** come kernel unico. Tre usi:
  1. **Luce torcia:** 3 livelli (pieno / dither 50% verso nero / nero) — sostituisce l'attuale taglio netto in `lightDepth()`.
  2. **Profondità:** rampa di dither tra i toni `f0→f3` man mano che la parete si allontana (già abbozzato in `pat()`).
  3. **Tinte/ombre dei tileset:** gradienti interni alle texture muro/pavimento.
- **Coerenza del pattern:** stesso orientamento del kernel su tutta la scena (no pattern "danzanti" tra frame statici).

---

## 6. Ordine di lavorazione (fasi)
1. **Fase 0 — Scaffolding** (§2): Bayer, palette manager+validazione, tileset/sprite system, 3 livelli torcia. *Può iniziare prima del congelamento.*
2. **Fase 1 — Stile pilota:** definire palette e tileset **della sola Dim.1 + Hub + UI/font** come "vertical slice" visivo. Approvare il look qui prima di propagare.
3. **Fase 2 — UI/HUD completi:** cornici, font, icone stato/oggetti, automap, bussola, schermate (titolo/gameover/vittoria).
4. **Fase 3 — Dimensioni:** tileset + ritratti dimensione per dimensione (1→7), riusando lo standard. Una dimensione = un blocco chiuso.
5. **Fase 4 — Finale & epiloghi:** Il Telaio, Tharkun (fasi), epilogo doppio, effetti speciali del finale.
6. **Fase 5 — Polish:** particelle per dimensione, transizioni, fiamma/effetti, mappa cartacea, pass di coerenza palette su tutto.

---

## 7. Standard e convenzioni
- **Naming:** `tile_<dim>_<elemento>`, `prt_<mostro>`, `npc_<nome>`, `ui_<elemento>`, `icon_<oggetto>`.
- **Dimensioni:** ritratti 64×64; tile coerenti con la proiezione FPV attuale (`SX/SY/MAXD`); icone oggetti 16×16.
- **Integrazione:** ogni nuova dimensione resta "solo dati" — aggiungere voci a `PALS`/tileset/sprite senza toccare `render()`. Mantenere il pattern data-driven già adottato per mappe/incontri/loot.
- **Animazione ritratti:** 2–4 frame, loop respiro/occhi/fiamma a ~180ms (come ora); palette indicizzata.

---

## 8. Definition of Done (checklist per asset)
- [ ] Usa **solo** la palette della sua dimensione (+ condivisi per UI/status). Validato.
- [ ] Nessun anti-aliasing; bordi netti; coerente con `image-rendering:pixelated`.
- [ ] Dithering Bayer 4×4 dove servono gradienti.
- [ ] Leggibile ai 3 livelli di luce torcia.
- [ ] (Ritratti) animazione 2–4 frame senza sfarfallii.
- [ ] Integrato via dati, nessuna regressione di gameplay (combattimento/progressione invariati).

---

## 9. Rischi e note
- **Style drift:** mitigato facendo tutto a contenuti congelati e in un'unica passata, con la Fase 1 (pilota) come riferimento approvato.
- **Leggibilità vs dithering pesante:** tenere UI/testo sugli 8 colori condivisi ad alto contrasto; il dithering pesante va sui muri/ambienti, non sul testo.
- **Performance:** il dithering a runtime su canvas è economico (pattern 4×4 cacheabili, come già `PATC`); pre-renderizzare i pattern.
- **Single-file:** preferire asset procedurali/embedded per non rompere la distribuzione in un unico HTML; passare a PNG esterni solo se il volume lo richiede.
- **Risoluzione 320×200 vs 640×400:** decidere in Fase 0; 640×400 dà più dettaglio ma raddoppia il lavoro di pixel-art. Raccomandazione: restare a 320×200 (coerente con l'estetica e col lavoro già fatto) salvo forte esigenza.
- **Accessibilità:** prevedere che gli status non siano distinguibili solo dal colore (badge/lettera già presenti).

---

## 10. Stima relativa dello sforzo (t-shirt)
- Scaffolding: **M**
- UI/HUD/font/icone: **L**
- Tileset per dimensione: **M** ciascuno × 8 = **XL** complessivo
- Ritratti mostri: **S** ciascuno × ~30 = **L–XL**
- NPC hub: **M**
- Finale + effetti: **L**
- Polish/coerenza: **M**

L'arte sarà verosimilmente il blocco di lavoro più grande del progetto: ragione in più per affrontarla **una volta sola, su basi congelate**.
