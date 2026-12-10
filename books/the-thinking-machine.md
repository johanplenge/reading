# The Thinking Machine (Stephen Witt)

- Undertitel: Jensen Huang, Nvidia, and the World's Most Coveted Microchip (2025)
- Format: lydbog (bekræftet 3. dec. 2026)
- Startet: ca. nov./dec. 2026
- Hvor langt: færdig (10. dec. 2026)
- Afsluttet / droppet / pause: afsluttet 10. dec. 2026
- Rating: 5/5 (også på Goodreads)
- Johans dom i én sætning:
- Begreber: [CPU vs. GPU](../concepts/cpu-vs-gpu.md), [CUDA](../concepts/cuda.md), [Moore's Law](../concepts/moores-law.md), [AI og strøm](../concepts/ai-og-strom.md), [AI-risiko og p(doom)](../concepts/ai-risiko.md)

## Hvorfor han valgte den
- Anbefalet 23. nov. 2026 i den tidligere læsechat: en founder-saga i stil med *Shoe Dog* (5/5), let at følge på løbeturen.

## Sessioner
### 2026-12-03 (sted ukendt)
- Svært at forstå forskellen på CPU og GPU. Første forklaring givet med analogien professorer mod stadion med lommeregnere. Se [cpu-vs-gpu](../concepts/cpu-vs-gpu.md).

### 2026-12-03 (efter kap. 13, Superintelligence)
- Johans egen opsummering: Nvidia kæmpede i et chipmarked, hvor Intel dominerede, fandt gamer-segmentet og lavede GPU'er. Forskere opdagede, at GPU'erne var bedre til udregninger, og brugte dem til research. Det førte til neurale netværk, AlexNet på Nvidia-GPU'er, softwaren CUDA og til sidst Jensens store væddemål på AI. "Super spændende."
- Spørgsmål: Hvorfor kan man ikke gøre det samme på en CPU? Hvad er parallel computing? Hvor spiller CUDA ind? Ønskede tidslinjen forklaret, som til en 10-årig.
- Hørt i lydbogen: "Cooper" = CUDA, "Alex Project" = AlexNet.
- Præcisering: Nvidia kæmpede ikke mod Intel om CPU'en. De valgte et marked ved siden af Intels: grafik, hvor der var mange konkurrenter.
- Genfortalte CPU vs. GPU med egne ord. Korrekt i kernen, så begrebet står nu som genfortalt.
- Huskede "en Google-supercomputer med vist nok 40.000 GPU'er" (?). Ikke bekræftet. Måske en sammenblanding med Google Brains katteforsøg fra 2012 (16.000 CPU-kerner), som Nvidia/Stanford gentog med 12 GPU'er. Tjek i bogen.
- Opfølgning: Bliver Nvidias chips fysisk større for at give mere regnekraft? Koblede selv til Moore's Law. Misforståelse rettet: grænsen for transistorer gælder både CPU og GPU. Se [moores-law](../concepts/moores-law.md).
### 2026-12-09 (efter kapitlet Power)
- Færdig med kapitlet *Power*. Kapitelnummer ikke bekræftet (?).
- Forstod ikke sammenhængen: hvordan kan GPU'er og datacentre bruge så meget strøm, og har det virkelig så stor betydning for klimaet? Forklaret, se [ai-og-strom](../concepts/ai-og-strom.md).
### 2026-12-10 (stadig efter kapitlet Power)
- Genfortalte strøm-sammenhængen: transistorer kræver strøm, parallelismen gjorde det muligt at skalere med flere GPU'er, og nu er strøm flaskehalsen. Rigtigt i kernen. Præciseret: strøm er én af flere flaskehalse, og det svære er at få strømmen frem til ét sted hurtigt. Se [ai-og-strom](../concepts/ai-og-strom.md).
### 2026-12-10 (færdig)
- Færdig, 5 stjerner. "Virkelig stærk." Især slutningen, hvor tonen bliver mørkere: Witt deler sin bekymring om AI, nogle af de mest indflydelsesrige AI-forskere er blevet bekymrede for, at AI kan udslette menneskeheden, mens Jensen giver det 0 % sandsynlighed.
- Huskede "et parameter, der hedder P et eller andet" = p(doom). Og at OpenAI havde hævet risikoen fra lav til medium (deres Preparedness Framework).
- Bad om argumenterne på begge sider. Forklaret, se [ai-risiko](../concepts/ai-risiko.md).
- Bekræftet af Johan: de tre bekymrede forskere i bogen er Hinton, Bengio og Sutskever. Han husker ikke, hvem der stod på den anden side ud over Jensen (måske LeCun (?)).
- Hans egen p(doom): ved det ikke, "et eller andet sted imellem", men over 0. "Jeg er altid skeptisk, når nogen siger 0 %. Det virker naivt og arrogant at være så skråsikker." Samtidig kan ingen være helt sikre.

- Videre om AI-risiko: tror ikke, udviklingen kan bremses. "Der har ikke været nogen tidspunkter i historien, hvor man har kunnet bremse noget. Tingene går sin gang, og mennesket adapter", indtil et event, hvor det ikke gør (atomkrig, AI, en meteor). Man skal blive ved med at regulere, være ansvarlig og belyse risici, men "man får ikke så meget ud af ren gætteri". Han har ingen rolle med indflydelse og håber, at laboratorierne og Jensen bruger deres magt ordentligt. Hans eget svar: bruge værktøjerne til at uddanne sig, blive bedre og bidrage så positivt som muligt.
- Min modvægt: historien har eksempler på teknologi, der blev bremset eller styret (atomvåben, menneskelig kloning, CFC-gasser). Stoppet nej, bremset og styret ja. Hans holdning ligner teknologisk determinisme, kombineret med stoisk fokus på det, han selv kan påvirke.
- Åbent spørgsmål til Johan: hvor går hans egen grænse for, hvad Tattoodo lader AI gøre for studier og kunder? Han vil tænke over det.

## Idéer og personer vi har gravet i

### Tidslinjen (min opsummering, ikke bogens kapitelinddeling)
- **1993:** Jensen Huang, Chris Malachowsky og Curtis Priem starter Nvidia. CPU'en er Intels domæne. Nvidia laver chips til grafik.
- **1999:** GeForce 256 markedsføres som "verdens første GPU". Gamere vil have pænere spil, så GPU'erne får flere og flere regneenheder.
- **Start 2000'erne:** forskere opdager, at grafikkort er lynhurtige til simpel matematik, men må forklæde deres tal som billeder.
- **2006 til 2007:** CUDA. GPU'en kan nu programmeres til alt muligt, og Nvidia lægger det i alle kort.
- **2012:** AlexNet (Alex Krizhevsky, Ilya Sutskever, Geoffrey Hinton, Toronto) vinder billedgenkendelseskonkurrencen ImageNet med stor margin. Trænet på to Nvidia-gamerkort (GTX 580) på ca. 5 til 6 dage.
- **Derefter:** Jensen satser virksomheden på AI.

## Hans egne refleksioner og koblinger
- 2026-12-03, om CUDA-væddemålet: "Jeg har drevet Tattoodo i 13 år som en underskudsforretning og ventet på, at markedet skulle være klar, så for mig giver det god mening." Jensen henviser til Clayton Christensens *The Innovator's Dilemma* (byg til i morgen, undgå at blive overhalet). Da han så forskere bruge Nvidia-chips til banebrydende AI-resultater, gik han all in med det samme, som om det var den mulighed, han havde ventet på. Johan hæfter sig ved, at Jensen kalder det "once in a lifetime opportunity". Det resonerer stærkt med ham.
- "I alle de år, hvor det ikke har gået godt resultatmæssigt, har jeg fokuseret på at dygtiggøre mig som CEO og menneske, så jeg er klar til at gribe muligheden, den dag den kommer." Derfor træner han hver dag, gør hårde ting og er draget af udholdenhedssport og ekstreme personligheder.

- Svar på "hvordan ved du, at markedet kommer?": "Det ved jeg heller ikke." Hvis det aldrig lykkes, tager han træningen og erfaringerne med til næste projekt. De er blevet ved, fordi der altid har været en ny tilgang at teste og tweake. Hans "AlexNet-øjeblik": med AI kan Tattoodo nu levere skræddersyede løsninger til studier og blive deres betalingssystem. Det var ikke muligt for få år siden (begrænsede tech-ressourcer, en industri præget af kontanter). Forskellen til konkurrenterne er den rækkevidde og distribution, Tattoodo har bygget over 13 år: leads og eksponering, som studierne ikke kan skaffe selv. Mål: de første 25 studier i drift i 2027, hvilket gør driften profitabel.
- Hvad skal de første 5 studier vise, før han går all in? "At de betaler og bliver." Åbent: hvor længe er "bliver", og hvor mange af 5 skal gøre det?
- Parallellen til Nvidia (min kobling): distributionen er hans CUDA, det han har bygget i årevis, før det blev guld værd. Et betalingssystem giver skiftomkostninger, ligesom CUDA gør.

## Forbindelser til andre bøger
- *Shoe Dog*, *Build*, *Zero to One*: founder-historier han har givet 4 til 5 stjerner.
- *Great by Choice* (Collins, 4/5): "return on luck", "fire bullets, then cannonballs" og "20 mile march" passer direkte på Nvidia og på Johans egen filosofi.
- *The Innovator's Dilemma* (Christensen): Jensen henviser til den. Står på Johans vil-læse-liste.
- *The Comfort Crisis*: misogi-reglerne (gør det hårdt, dø ikke) som billede på at gå all in uden at sprænge sig selv.

## Citater

## Usikkerheder
- Hvem bogen nævner som modpol til de bekymrede ud over Jensen. Måske LeCun (?).
- Om OpenAI's "medium" i bogen er GPT-4o (overtalelse, aug. 2024) eller o1 (kemiske/biologiske våben, sept. 2024) (?).
- Hvilket nummer kapitlet *Power* har (nævnt 9. dec.).
- Hvilket Google-eksempel med "40.000" bogen nævner (se session 3. dec.).
