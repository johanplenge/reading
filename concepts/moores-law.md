# Moore's Law og chippens grænser

- **Status:** forklaret (3. dec. 2026), ikke genfortalt endnu
- **Dukker op i:** [The Thinking Machine](../books/the-thinking-machine.md)
- **Hænger sammen med:** [CPU vs. GPU](cpu-vs-gpu.md), [CUDA](cuda.md)

## Kort sagt
Moore's Law er en observation fra Intels medstifter Gordon Moore (1965, justeret 1975): antallet af transistorer på en chip fordobles cirka hvert andet år, fordi transistorerne bliver mindre. Det går stadig fremad, men langsommere og dyrere, fordi transistorerne nærmer sig atomstørrelse.

## Grænserne gælder både CPU og GPU
- CPU'er og GPU'er er lavet af de samme transistorer, ofte på samme fabrik (TSMC laver både Nvidias, AMD's og Apples chips).
- Forskellen er, hvad pladsen bruges til: få kloge kerner eller mange simple regneenheder.

## Varmemuren omkring 2005 (min baggrundsviden, ikke nødvendigvis fra bogen)
- Indtil ca. 2005 blev CPU'er hurtigere ved at køre med højere clockfrekvens. Så blev de for varme, og hastigheden gik i stå omkring 3 til 4 GHz.
- Industrien måtte i stedet sætte flere kerner på, altså gå parallelt. Det gjorde GPU'ens måde at tænke på mere relevant.

## Bliver Nvidias chips større? Ja, op til et loft. Derefter andre tricks
1. **Loftet:** maskinerne, der "printer" chips, kan højst lave én chip på ca. 26 x 33 mm (ca. 850 mm²). Nvidias store datacenter-GPU'er ligger lige under: H100 (2022) er ca. 814 mm² med ca. 80 mia. transistorer.
2. **Lim to chips sammen:** Blackwell (B200, 2024) er to chips i maksimal størrelse, forbundet så de opfører sig som én GPU, med ca. 208 mia. transistorer.
3. **Forbind mange GPU'er til én stor computer:** med Nvidias NVLink kan fx 72 GPU'er i ét rack arbejde som én. Computeren er ikke længere chippen, men hele racket eller datacentret.
4. **Specialiserede enheder:** Tensor Cores (fra 2017) er dele af chippen, der kun laver matrixregning, altså AI'ens kernearbejde.
5. **Mindre præcise tal:** AI kan klare sig med færre decimaler (16, 8 eller 4 bit i stedet for 32). Så kan chippen nå langt flere regnestykker pr. sekund.

## Analogi
Stadionet kan ikke blive større, fordi grunden er brugt op. Så bygger man et stadion ved siden af og graver en tunnel imellem, giver nogle af børnene en særlig lommeregner til lige præcis gangestykker, og lader dem runde af til færre decimaler.

## Mine ord (Johans genfortælling)
- (mangler)

## Åbne spørgsmål
- 
