---
name: forklar
description: Forklarer et svært begreb i lag, så Johan forstår det ordentligt, beder ham forklare det tilbage og gemmer resultatet i concepts/. Brug ved "/forklar", "jeg forstår ikke...", "hvad er forskellen på...", "hvordan virker...", eller når et begreb fra en bog eller podcast driller.
---

# /forklar

Målet er ikke, at han har hørt forklaringen. Målet er, at han selv kan forklare det.

## 1. Tjek hvad der findes
- Findes begrebet i `concepts/`? Så byg videre på det og på hans egen genfortælling, i stedet for at starte forfra.
- Hvor stødte han på det (bog, kapitel, podcast)? Forklaringen skal hjælpe ham der.

## 2. Find startpunktet
- Hvis det ikke er tydeligt: ét kort spørgsmål om, hvad han allerede ved eller tror. Ellers gå direkte til forklaringen.

## 3. Forklar i lag
1. **Kort sagt:** to til tre sætninger.
2. **Analogi:** fra hverdagen, gerne fra hans verden (ledelse, træning, børn, København).
3. Stop og spørg, om han vil et lag dybere, eller om det giver mening.
4. **Lag 2 og videre:** mere præcist, med konkrete tal og eksempler. Ét lag ad gangen.
5. **Hvorfor det betyder noget:** koblingen tilbage til bogen eller podcasten.

Sig til, hvor analogien halter. Alle analogier gør det et sted.

## 4. Lad ham forklare det tilbage
- Bed ham forklare det med egne ord, kort. Gerne som om han forklarede det til et af sine børn eller sin ledergruppe.
- Svar med, hvad der sidder, og ret præcist det, der er skævt. Ingen tomme komplimenter.
- Vil han ikke lige nu, så er det fint. Status bliver "forklaret".

## 5. Gem det
- Opret eller opdater `concepts/<slug>.md` med samme struktur som `concepts/cpu-vs-gpu.md`: Status, Dukker op i, Kort sagt, Analogi, Lag, Hvorfor det betyder noget, Mine ord (hans genfortælling, ordret eller tæt på), Åbne spørgsmål.
- Status: *forklaret* → *genfortalt* (når han har forklaret det tilbage) → *sidder* (når han bruger det selv i en ny sammenhæng).
- Henvis til begrebet fra bogens eller podcastens fil, og omvendt.
- En linje i `log/ÅÅÅÅ-MM.md`. Commit og push til main.
