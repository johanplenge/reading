# CPU vs. GPU

- **Status:** genfortalt (3. dec. 2026)
- **Dukker op i:** [The Thinking Machine](../books/the-thinking-machine.md)
- **Hænger sammen med:** [CUDA](cuda.md), [Moore's Law og chippens grænser](moores-law.md)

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

## Lag 3: hvorfor kan CPU'en ikke bare gøre det samme?
- Den kan godt. Det er den samme matematik. Den er bare langt langsommere til netop den slags arbejde, fordi der kun er få kerner til at dele opgaven.
- Analogi: 10.000 regneark med simple gangestykker. 8 professorer mod 10.000 skolebørn. Hver professor er hurtigere pr. ark, men børnene er færdige længe før.
- Omvendt: én svær opgave, hvor hvert skridt afhænger af det forrige (som en opskrift, eller at køre Windows og Excel). Den kan ikke deles ud, og så vinder professorerne. Derfor har en computer stadig brug for begge dele.
- Hvorfor ikke bare give CPU'en tusind kerner? Pladsen på chippen er begrænset. CPU'en bruger sin plads på at være klog (cache, forudsigelse, styring). GPU'en bruger sin plads på mange simple regneenheder. Med samme chipstørrelse vælger man mellem få kloge og mange simple.
- Parallel computing betyder bare: del opgaven op i bidder, der kan løses samtidig, fordi ingen bid venter på en anden. Det virker kun, når opgaven kan deles sådan.

## Lag 4: hvor mange gange hurtigere?
- Man kan kun sammenligne på én bestemt slags arbejde: regnestykker, der kan deles ud. Målet hedder FLOPS (regnestykker med kommatal pr. sekund).
- Groft skøn (min baggrundsviden, størrelsesorden): en H100 når ca. 1.000 billioner AI-regnestykker pr. sekund med de tal, AI bruger. En topmoderne server-CPU når nogle få til ca. 10 billioner. Altså omkring 100 gange mere på AI-arbejde. På opgaver, der ikke kan deles ud, er CPU'en hurtigere.
- Hukommelsen tæller også: GPU'en kan hente data flere gange hurtigere ind end CPU'en, og det er ofte den egentlige flaskehals.
- Konkret eksempel fra 2012 til 2013: Google Brain lærte et netværk at genkende katte i YouTube-videoer på ca. 1.000 computere med 16.000 CPU-kerner. Kort efter gentog Andrew Ng og Bryan Catanzaro (Nvidia) det med 3 computere og 12 GPU'er.

## Lag 5: mange GPU'er sammen
- 40.000 GPU'er giver ikke 40.000 gange så meget som én CPU, men op mod 40.000 gange én GPU. Og ikke helt, fordi GPU'erne hele tiden skal udveksle resultater. Forbindelserne imellem (tunnelerne mellem stadionerne) bliver flaskehalsen. Derfor sælger Nvidia også netværk og hele serverskabe.
- Google bruger mest sine egne AI-chips (TPU), ikke Nvidias. Meta, Microsoft/OpenAI og xAI har bygget klynger med titusinder til over hundrede tusinde Nvidia-GPU'er.

## Hvorfor det betyder noget (Jensens væddemål)
- Et neuralt netværk er langt hen ad vejen kæmpe matrixmultiplikationer: milliarder af små gange-og-læg-sammen-regnestykker, der kan laves samtidig. Det er den samme slags arbejde som grafik.
- Nvidia lavede [CUDA](cuda.md) (2006 til 2007), så man kunne programmere GPU'en til andet end spil.
- I 2012 blev AlexNet trænet på to Nvidia-grafikkort til spil og knuste konkurrenterne i billedgenkendelse. Det regnes ofte som startskuddet til den moderne AI-bølge.

## Mine ord (Johans genfortælling)
- 2026-12-03: "En computer har både en CPU, som er hjernen, og en GPU til at rendere grafik, og de er bygget forskelligt."
- 2026-12-03, anden runde: "En CPU er designet til meget komplekse opgaver, men kan kun foretage færre på én gang (8 professorer). En GPU kan foretage tusinder af simple regnestykker på én gang (stadion). Derfor er den velegnet til AI, hvor det handler om at træne på kæmpe datamængder, og det ville tage alt for lang tid med CPU. Man kan gøre stadionet større ved at forbinde GPU'er." Korrekt i kernen. Rettet: skalering er ikke lineær, og AI kræver tre ting: data, regnekraft og bedre algoritmer.
- Rettet i første runde: Han troede, at CPU'en har en særlig grænse for antal transistorer. Det er ikke rigtigt. Begge er lavet af de samme transistorer på de samme fabrikker og rammer de samme fysiske grænser. Forskellen er, hvad de bruger transistorerne til. Se [moores-law](moores-law.md).

## Åbne spørgsmål
- (udfyldes)
