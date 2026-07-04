# Ombre del Fato — Il Ladro del Destino

*Un dungeon crawler RPG retrò in prima persona, nello stile dei classici del 1988 (à la **Bard's Tale III**).*
*A retro first-person dungeon-crawler RPG in the style of late-1980s classics (à la **Bard's Tale III**).*

🇮🇹 [Italiano](#-italiano) · 🇬🇧 [English](#-english)

![Schermata iniziale / Title screen](docs/intro.png)

| ![Vista del dungeon / Dungeon view](docs/dungeon.png) | ![Il Rifugio di notte / The city hub at night](docs/citta.png) |
|:--:|:--:|
| *Catacombe alla luce della torcia / Torch-lit catacombs* | *Le vie del Rifugio / The city streets* |

| ![Bosco di Vharen / Vharen's Wood](docs/bosco.png) | ![Ritratto di un boss / A boss portrait](docs/boss.png) |
|:--:|:--:|
| *Il Bosco di Vharen / Vharen's Wood* | *Ritratto animato di un boss / An animated boss portrait* |

---

## 🇮🇹 Italiano

### Cos'è
**Ombre del Fato** è un gioco di ruolo a turni, in prima persona, ambientato in sette dimensioni intrecciate dal Telaio del Fato. Tharkun il Sognatore ha strappato la città di Vharen Brae dalla Trama del mondo: guidate una compagnia di sei avventurieri attraverso catacombe, regni di cenere, foreste strangolanti e altro ancora, per trovare i sette Frammenti del Fato e **ricucire il Telaio — o rubarlo**.

È un omaggio affettuoso ai dungeon crawler degli anni '80, scritto interamente in italiano.

### Come giocare
È un **singolo file HTML**: nessuna installazione, nessuna dipendenza, nessun passo di build.

- **Scarica e apri** `ombre_del_fato.html` in un qualunque browser moderno, **oppure**
- **[▶ Gioca online](https://esteban87.github.io/Ombre-del-Fato/ombre_del_fato.html)** (tramite GitHub Pages)

Il gioco salva automaticamente nel browser (localStorage) e permette l'**esportazione/importazione del salvataggio su file**, per spostarlo tra computer.

> Consiglio: alla prima partita, premi **📖 GUIDA RAPIDA** nella schermata iniziale.

### Caratteristiche
- **7 dimensioni** (21 piani) + doppio finale.
- **Classi** complete (Guerriero, Paladino, Ladro, Cacciatore, Bardo) e **incantatori** con scuole di magia a codici di quattro lettere; percorso di **cambio scuola** fino all'**Arcimago**.
- **Canzoni del bardo**, evocazioni, e un ricco set di **status** (veleno, pietra, follia, invecchiamento, e la temibile *polverizzazione* irreversibile).
- **Sistema di rarità** degli oggetti: comune · magico · raro · unico (un oggetto unico per dimensione).
- **Gestione della compagnia**: metti a riposo i personaggi alla taverna e reclutane di nuovi.
- **Bosco di Vharen**: una zona pratica per allenare le reclute prima del dungeon.
- **Guida rapida** integrata, **Diario/Bestiario**, **legenda degli stati**.
- **Audio chiptune procedurale** e velocità di combattimento regolabile (Lento → Istantaneo).
- Grafica **pixel-art procedurale** (vista 3D, ritratti animati, mappa cartacea), font bitmap, effetti CRT.

### Comandi
**Esplorazione:** frecce o `WASD` (muovi/gira) · `Invio`/`Spazio` azione · `C` magia · `B` canto · `Z` zaino · `O` ordine di marcia · `M` mappa · `J` diario · `1–6` schede personaggio.
**Combattimento:** `A` attacca · `T` tiro · `D` difesa · `C` incanta · `B` canta · `U` usa oggetto · `N` nascondi (Ladro) · `R` auto-round. In alto regoli velocità e audio.

### Tecnologia
HTML5 + JavaScript "vanilla" + `<canvas>`. Un unico file, nessun framework, nessuna build. Tutto (motore, dati, grafica, audio) è generato proceduralmente nel browser.

### Feedback
Hai trovato un bug o hai un suggerimento per migliorare il gioco? Apri una [Issue](https://github.com/Esteban87/Ombre-del-Fato/issues) — ogni proposta è benvenuta!

### Licenza e nota legale
Codice e contenuti originali rilasciati sotto licenza **MIT** (vedi [LICENSE](LICENSE)).
Questo è un **lavoro originale e amatoriale**, ispirato per *genere e stile* ai dungeon crawler classici. Non è affiliato, sponsorizzato o approvato da inXile, Electronic Arts o dai detentori del marchio *The Bard's Tale*, e non ne contiene alcun asset (testi, immagini, audio o dati).

---

## 🇬🇧 English

### What it is
**Ombre del Fato** ("Shadows of Fate — The Thief of Destiny") is a turn-based, first-person role-playing game set across seven dimensions woven by the Loom of Fate. Tharkun the Dreamer has torn the city of Vharen Brae out of the world's Weave: lead a party of six adventurers through catacombs, realms of ash, strangling forests and more, to find the seven Fragments of Fate and **mend the Loom — or steal it**.

It is a loving homage to 1980s dungeon crawlers. **Note: the game is written entirely in Italian.**

### How to play
It's a **single HTML file**: no install, no dependencies, no build step.

- **Download and open** `ombre_del_fato.html` in any modern browser, **or**
- **[▶ Play online](https://esteban87.github.io/Ombre-del-Fato/ombre_del_fato.html)** (via GitHub Pages)

The game auto-saves in the browser (localStorage) and supports **save export/import to a file** to move progress between machines.

> Tip: on your first run, press **📖 GUIDA RAPIDA** (Quick Guide) on the title screen.

### Features
- **7 dimensions** (21 floors) + a dual ending.
- Full **classes** (Warrior, Paladin, Thief, Hunter, Bard) and **spellcasters** with four-letter spell-code schools; a **school-changing** path up to the **Archmage**.
- **Bard songs**, summons, and a rich set of **status effects** (poison, petrification, madness, aging, and the dreaded irreversible *disintegration*).
- Item **rarity system**: common · magic · rare · unique (one unique item per dimension).
- **Party roster**: bench characters at the tavern and recruit new ones.
- **Vharen's Wood**: a practice area to train recruits before the dungeon.
- Built-in **quick guide**, **bestiary**, and **status legend**.
- **Procedural chiptune audio** and adjustable combat speed (Slow → Instant).
- **Procedural pixel-art** rendering (3D view, animated portraits, paper map), bitmap font, CRT effects.

### Controls
**Exploration:** arrows or `WASD` (move/turn) · `Enter`/`Space` action · `C` cast · `B` sing · `Z` backpack · `O` march order · `M` map · `J` bestiary · `1–6` character sheets.
**Combat:** `A` attack · `T` ranged · `D` defend · `C` cast · `B` sing · `U` use item · `N` hide (Thief) · `R` auto-round. Speed and audio toggles are at the top.

### Tech
HTML5 + vanilla JavaScript + `<canvas>`. One file, no framework, no build. The engine, data, graphics and audio are all generated procedurally in the browser.

### Feedback
Found a bug or have an idea to improve the game? Open an [Issue](https://github.com/Esteban87/Ombre-del-Fato/issues) — every suggestion is welcome!

### License & legal note
Original code and content are released under the **MIT License** (see [LICENSE](LICENSE)).
This is an **original, fan-made work**, inspired in *genre and style* by classic dungeon crawlers. It is not affiliated with, sponsored, or endorsed by inXile, Electronic Arts, or the holders of *The Bard's Tale* trademark, and it contains none of their assets (text, art, audio or data).

---
