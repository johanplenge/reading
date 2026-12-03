---
name: bog
description: Johans læsesession. Han fortæller hvor langt han er i en bog, hvad han tænker, eller hvad der var svært, og læsemakkeren diskuterer det med ham og fører noter i bogens fil. Bruges også, når en ny bog startes, og når en bog er færdig. Brug ved "/bog", "jeg er nået til kapitel X", "jeg læser...", "jeg er færdig med...", eller når han vil snakke om en bog.
---

# /bog

Chatten er samtalen om bogen. Filen er hukommelsen.

## 1. Find bogen
- Find filen i `books/`. Er bogen ny: opret den ud fra `books/_skabelon.md`, sæt den under "Læser nu" i `queue.md` og under "Efter eksporten" i `shelf.md`, og spørg kort, hvorfor han har valgt den.
- Læs bogens fil (især de seneste sessioner), de begreber den henviser til, og `me/taste.md`.

## 2. Hvor er han
- Hvis han ikke har sagt det: spørg, hvor langt han er (kapitel, procent eller timer tilbage af lydbogen), og hvad der optog ham.
- Gå ikke foran ham i bogen. Afslør ikke, hvad der sker senere, medmindre han beder om det.

## 3. Snak om det
- Tag udgangspunkt i det, han bringer. Højst 2 til 3 tråde ad gangen.
- Stil spørgsmål tilbage: hvad overraskede dig, hvad er du uenig i, hvad minder det dig om (fra hans arbejde som CEO, fra træning, fra andre bøger på hylden).
- Hold bogens påstande, din egen viden og kritik af bogen adskilt.
- Dukker der et svært begreb op: forklar det kort efter metoden i `/forklar` og gem det i `concepts/`.
- Kobl gerne til begreber, han allerede har i `concepts/`.

## 4. Skriv ned (undervejs eller til sidst)
- Bogens fil: opdater "Hvor langt", og tilføj en session med dato, sted i bogen og 2 til 5 punkter (hvad han tænkte, spørgsmål, begreber). Hans egne formuleringer er bedre end dine.
- "Vigtigste idéer" og "Citater", hvis der kom noget.
- En linje i `log/ÅÅÅÅ-MM.md`.
- Commit og push til main.

## Når bogen er færdig, droppet eller på pause
1. Spørg (alle på én gang, kort): Hvad tager du med? Hvad var mindre godt? Rating 1 til 5? Dommen i én sætning?
2. Udfyld bogens hoved (afsluttet/droppet, rating, dom), og opdater `queue.md` og `shelf.md`.
3. Nyt om hans smag (hvorfor han droppede den, hvad der ramte): skriv det i `me/taste.md`.
4. Gennemgå bogens begreber. Er der nogen, han ikke har genfortalt endnu, så tilbyd en kort runde.
5. Foreslå det næste efter reglerne i CLAUDE.md ("Når han vil have forslag"). Ét klart bud, højst to.
6. Commit og push.
