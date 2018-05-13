Jõudlustestid said läbi viidud keskkonnas loadimpact.com. Test hõlmas järk-järgult 25 kasutaja veebilehe samaaegse kasutamiseni jõudmisest ning nende samaaegset kahe alamlehe vahel liikumist.
Esimene test näitab tulemusi, kui määrata kasutajate päringute asukohta lehekülje serveri lähedale (ehk meie puhul Londonisse)

### Kasutajate arv ning lehelaadimise aeg
![](https://i.imgur.com/bpvsiJW.png)
![](https://i.imgur.com/3DGjPS5.png)

Nagu näha, siis samaaegne kastajate liikumine veebilehel ei tekitanud veebilehe laadimisajas suuremaid muutusi (v.a. mingid pseudohüpped).

### Mälu ja CPU jõudluse muutus olenevalt kasutajate arvust 
![](https://i.imgur.com/hYdRv5Y.png)

Kasutajate arvu kasvades kasvab sarnaselt ka protsessori ning mälu kasutus.

Sama testi tegime läbi kaugemal asuva serveriga (Sydney)
Siin näha, et VU load time on oluliselt aeglasem, kui testimise server asub veebilehe serverist kaugel.

### Kasutajate arv ning lehelaadimise aeg
![](https://i.imgur.com/iiinUtQ.png)

### Mälu ja CPU jõudluse muutus olenevalt kasutajate arvust 
![](https://i.imgur.com/EEuupSQ.png)

Jmeteriga katsetasime veel sarnast jõudlustesti teha olukorras, kus kasutajaid on rohkem.

### Jmeter'i jõudlustest
Testi info...
![](https://i.imgur.com/HetKWRO.png)
![](https://i.imgur.com/YUKdQBU.png)

Siin testisime ka veebirakenduse esilehe laadimisekiirust ja kuna sel alamlehel on rohkem infot, siis on ka minimaalne response time kõrgem ja avg. bytes samuti.