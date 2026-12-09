# AI, datacentre og strøm

- **Status:** forklaret (9. dec. 2026)
- **Dukker op i:** [The Thinking Machine](../books/the-thinking-machine.md), kapitlet *Power*
- **Hænger sammen med:** [CPU vs. GPU](cpu-vs-gpu.md), [Moore's Law og chippens grænser](moores-law.md)

## Kort sagt
Hver gang en chip regner, skifter milliarder af små kontakter (transistorer) tænd/sluk, og hvert skift koster en smule strøm. En GPU gør det på titusinder af kerner, milliarder af gange i sekundet, døgnet rundt. Næsten al strømmen bliver til varme, som så også skal køles væk. Gang det med hundrede tusinde GPU'er i én hal, og du har et datacenter, der bruger strøm som en by.

## Analogi
Et spinninghold. Én rytter laver ikke meget varme. Et stadion med 100.000 ryttere, der træder max hele døgnet, kræver enorme mængder mad (strøm) og et kæmpe ventilationsanlæg (køling). Arbejdet bliver til varme, og varmen skal væk.
Hvor den halter: rytterne bliver trætte og holder pause. GPU'erne kører, så længe nogen betaler.

## Lag 2: tallene (min baggrundsviden, størrelsesorden)
- En Nvidia H100 bruger op til ca. 700 watt. Med server, netværk og køling omkring 1.000 til 1.400 watt pr. GPU.
- Kører den hele året: ca. 6.000 kWh for chippen alene. En dansk husstand bruger omkring 4.000 kWh om året. Én GPU bruger altså mere end et hjem.
- En klynge med 100.000 GPU'er (fx xAI's Colossus) bruger ca. 100 til 150 megawatt. Over et år er det ca. 1,3 TWh, eller omkring 4 % af hele Danmarks elforbrug (ca. 35 TWh).
- Træning (at bygge modellen) er én stor, lang omgang. Brug (inference: hver gang nogen spørger ChatGPT) er små portioner, men milliarder af gange. Det er brugen, der vokser hurtigst.

## Fysisk størrelse på en H100 (spurgt 9. dec. 2026)
- Selve chippen (die): ca. 814 mm², knap 3 x 3 cm. Et frimærke.
- Som kort i en almindelig server (PCIe): ca. 27 cm langt, to pladser bredt. Som et stort gamer-grafikkort.
- I et datacenter sidder de oftest 8 sammen i én server (DGX H100): ca. 130 kg, op til ca. 10 kW. Det svarer til at have tre-fire elkedler kørende konstant.
- Pointe: lille chip, stor varme. Det meste af kassen er køling og strømforsyning.

## Lag 3: klimaet (min baggrundsviden, ikke bogens)
- IEA (Energy and AI, april 2025): datacentre brugte ca. 415 TWh i 2024, ca. 1,5 % af verdens strøm. Forventet ca. 945 TWh i 2030, cirka det Japan bruger i dag.
- CO2: ca. 180 mio. tons i dag, omkring 0,5 % af verdens energirelaterede udledning. Til sammenligning står fly for ca. 2,5 %.
- Altså: globalt er det endnu lille. Det store er væksten og koncentrationen. I Irland gik ca. en femtedel af al strøm til datacentre i 2023. Et nyt datacenter kan presse et lokalt elnet og holde gas- og kulværker i gang længere.
- Hvor stor klimabelastningen bliver, afhænger af, hvor strømmen kommer fra. Derfor køber tech-firmaerne vind, sol og atomkraft.
- Modargument, der også findes: AI kan spare strøm andre steder (fx køling, logistik, materialeforskning). Det er endnu mest et løfte.

## Hvorfor det betyder noget
- Strøm er blevet flaskehalsen for AI, ikke kun chips. Nvidias nye chips sælges også på "mere regnekraft pr. watt".

## Mine ord
(mangler)

## Åbne spørgsmål
- Hvad siger bogen præcist om strøm og klima i kapitlet *Power*?
