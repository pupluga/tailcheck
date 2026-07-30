# 🐾 TailCheck

Una versione tematica **Puppy Play** di un foglio interattivo delle preferenze (ispirato a KinkSheet).  
*Ex PupSheet — stesso tool, nuovo nome.*

## Come usarlo

1. Apri `index.html` nel browser (doppio click o `open index.html`)
2. Compila cliccando i pallini colorati in ogni riga:
   - 🟡 **Favorite** (oro/amber)
   - 🟢 **Like** (verde)
   - 🔵 **Interested** (blu)
   - 🔴 **No** (rosso)
   - Grigio = non impostato
3. Clicca **Link** → genera un link anonimo da condividere
4. La persona che riceve il link vede esattamente le tue preferenze
5. **Quiz Mode** → compila in modo guidato (ideale per la prima volta)
6. **Compare** → confronta due link (match, conflitti hard-limit, one-sided)
7. **TXT** → esporta tutto come testo semplice

## Caratteristiche Puppy Play

**Pup Gear**
- Pup hood / mask, ears, tail plug, collars + tags, leash, paw mitts, harnesses, muzzles, knee pads, ecc.

**Training & Commands**
- Sit/Stay/Heel, Speak, Fetch, Positive reinforcement, Correction, Protocol, Clicker...

**Play & Activities**
- Fetch, tug-of-war, leash walks, agility, crate time, bowl feeding, puppy pile, belly rubs, grooming, mounting play...

**Handler Dynamics**
- Being owned, inspection, "good pup" praise, degradation, service, showing off...

**Pack & Social**
- Multi-pup, hierarchy alpha/beta, puppy shows, group training...

**Restraints & Confinement**
- Full encasement, crate lock-in, tethering, forced crawling...

**Sensory & Body Play**
- Tail play, ear scritches, licking/grooming, scent play, paw worship, bark-only...

**Puppy Scenarios**
- Soft & hard/feral pet play, show dog, human furniture, discreet public pup, capture play, auction, sleepover pup, marking...

## Compare (due sheet)

1. Compila il tuo sheet e genera un **Link**
2. Chiedi all’altro il suo link
3. Apri **Compare** → Sheet A = tuo (precompilato) · Sheet B = il loro
4. Vedi subito:
   - 🟢 **Matches** — entrambi positivi (Favorite / Like / Interested)
   - 🔴 **Conflicts** — uno **No**, l’altro positivo (parlarne prima)
   - 🟡 **Discuss** — gap di intensità o limite solo da un lato
   - 🔵 **One-sided** — solo uno ha valutato l’item
   - ⬛ **Shared No** — hard limit condivisi
5. **Copy summary as text** per incollare su chat

## Dettagli tecnici

- Completamente offline e client-side
- Il link condivisibile usa l'hash `#s=...` (dati codificati, niente server) — i vecchi link PupSheet restano validi
- Compare lavora solo in memoria (non sovrascrive il tuo sheet locale)
- Stato in localStorage (`tailcheck-state`; migra automaticamente da `pupstate`)
- Nessun cookie, tracking o dati inviati

Play safe. Play well. 🐾

Ispirato a https://kinksheet.com/ — riadattato con focus puppy play.
