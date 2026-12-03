# CPU vs. GPU

- **Status:** forklaret (3. dec. 2026), ikke genfortalt endnu
- **Dukker op i:** [The Thinking Machine](../books/the-thinking-machine.md)

Status-trappen: *forklaret* (Claude har forklaret det) → *genfortalt* (Johan har forklaret det tilbage) → *sidder* (han kan bruge det i en ny sammenhæng).

## Kort sagt
En CPU er bygget til at lave én ting ad gangen meget hurtigt og træffe mange beslutninger undervejs. En GPU er bygget til at lave den samme simple regneopgave på enorme mængder data på én gang.

## Analogi
- **CPU:** en håndfuld professorer. Hver kan løse næsten alt, hurtigt og fleksibelt, men der er kun få af dem.
- **GPU:** et stadion fuldt af folk med lommeregnere. Hver enkelt kan kun det simple, men giver du dem alle den samme opgave på hver sit tal, er de færdige på et øjeblik.

## Lag 2: lidt mere præcist
- En laptop-CPU har typisk 8 til 24 kerner. Hver kerne er kompleks: store caches, forudsigelse af hvilken vej programmet går, og den kan omrokere instruktioner for at blive hurtigere. Den er optimeret til lav **latency**: få svaret på én opgave hurtigst muligt.
- En stor GPU har tusindvis af simple kerner (et RTX 4090-grafikkort har ca. 16.000). De er optimeret til høj **throughput**: få flest mulige svar pr. sekund i alt.
- Grafik passer perfekt til GPU'en: hver pixel på skærmen beregnes med den samme formel, uafhængigt af de andre. Millioner af pixels, samme regnestykke.

## Hvorfor det betyder noget (Jensens væddemål)
- Et neuralt netværk er langt hen ad vejen kæmpe matrixmultiplikationer: milliarder af små gange-og-læg-sammen-regnestykker, der kan laves samtidig. Det er den samme slags arbejde som grafik.
- Nvidia lavede CUDA (2006 til 2007), så man kunne programmere GPU'en til andet end spil.
- I 2012 blev AlexNet trænet på to Nvidia-grafikkort til spil og knuste konkurrenterne i billedgenkendelse. Det regnes ofte som startskuddet til den moderne AI-bølge.

## Mine ord (Johans genfortælling)
- (mangler)

## Åbne spørgsmål
- (udfyldes)
