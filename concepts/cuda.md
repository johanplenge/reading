# CUDA

- **Status:** forklaret (3. dec. 2026), ikke genfortalt endnu
- **Dukker op i:** [The Thinking Machine](../books/the-thinking-machine.md)
- **Hænger sammen med:** [CPU vs. GPU](cpu-vs-gpu.md)
- Johan hørte det som "Cooper" i lydbogen.

## Kort sagt
CUDA er Nvidias software, der gør det muligt at give GPU'en almindelige regneopgaver, ikke kun grafik. Den kom i 2006 til 2007.

## Analogi
GPU'en er stadionet med tusindvis af folk med lommeregnere. Før CUDA kunne man kun tale til stadionet i "billedsprog": vil du have regnet noget ud, må du forklæde det som farver og pixels. CUDA er højttaleranlægget, der lader dig give stadionet en hvilken som helst regneopgave direkte.

## Lag 2
- I starten af 2000'erne opdagede forskere, at grafikkort var ekstremt hurtige til simpel matematik. Men de skulle snyde: lade som om deres tal var billeder og bruge grafiksoftware til det. Det var besværligt og kun for de få.
- Ian Buck lavede som ph.d.-studerende på Stanford et sprog til netop det (Brook). Nvidia ansatte ham, og det blev til CUDA. Udviklerne kunne nu skrive næsten almindelig programkode (C) til GPU'en.
- Nvidia lagde CUDA ind i alle sine grafikkort, også de billige til gamere. Det kostede penge og chipplads i årevis, før ret mange brugte det. Til gengæld havde hver studerende en lille supercomputer i sin gamer-pc.

## Hvorfor det betyder noget: voldgraven
- Da AI tog fart, var al forskningen og alle værktøjerne bygget på CUDA. At skifte til en konkurrents chip (fx AMD) betyder, at man skal skrive meget om.
- Hardware kan kopieres på et par år. Et økosystem, hvor millioner af udviklere har lært dit sprog, er langt sværere at kopiere. Det er en klassisk platform-voldgrav (switching costs), som Johan kender fra forretningssiden.

## Mine ord (Johans genfortælling)
- (mangler)

## Åbne spørgsmål
- 
