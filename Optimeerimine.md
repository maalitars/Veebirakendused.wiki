Lehe 46.101.6.112/login.php optimeerimine

### Algseis:

Desktopi vaates ja mobiili vaates

![esimene pilt](https://i.imgur.com/nBrArGF.png)

![teine pilt](https://i.imgur.com/IA5SQCv.png)

![kolmas pilt](https://i.imgur.com/uoSVrcl.png)

![neljas pilt](https://i.imgur.com/WJHgYPp.png)

![viies pilt](https://i.imgur.com/gbNysez.png)

![kuues pilt](https://i.imgur.com/AJRAa9Z.png)


### Optimeerimised

1. Lisasime välise cdn skripti juurde märksõna “async”, sest ilma selleta on välise javascripti faili laadimine blokeeriv ning see aeglustab lehe laadimist . Lisandusega “async” muutsime javascripti faili toomise asünkroonseks. https://developers.google.com/speed/docs/insights/BlockingJS
Skoor muutus: desktop 86 -> 96, mobiil 32 -> 86

2. Render blocking external stylesheets: soovitati tõsta css html koodi sisse, kui see on piisavalt lühike. Kuna meie css fail on vägagi pikk, siis me seda teha ei saanud. Otsutasin proovida minimeerida css faili, et see laeks kiirmini ära. Esialgu pole skoor paranenud (ega halvenenud) pärast selle muudatuse sisseviimist. https://developers.google.com/speed/docs/insights/OptimizeCSSDelivery

3. Ei teinud html-i minimeerimist, sest ei näinud, et see oleks vajalik ning muudaks edasise koodi kirjutamise väga raskeks.

4. Leverage browser caching. Lisasin .htaccess faili read:

`<IfModule mod_expires.c>`
  `ExpiresActive on`
  `ExpiresByType text/css                  "access plus 1 year"`
  `ExpiresByType application/javascript    "access plus 1 year"`
`</IfModule>`

`<IfModule mod_headers.c>`
  `<FilesMatch "\.(js|css)(\.gz)?$">`
    `Header set Cache-Control "max-age=2628000, public"`
  `</FilesMatch>`
`</IfModule>`

Algul ei muutunud midagi. Testimine ütles ikkagi, et css ja js failidele pole cachimise pikkust määratud. Proovisin serverisse paigaldada mod_headers.c ja mod_expires.c moodulid. Server väitis, et need on juba paigaldatud ja aktiveeritud. Testimine andis endiselt tulemuseks, et css ja js failidele pole cachimise pikkust määratud.

https://developers.google.com/speed/docs/insights/LeverageBrowserCaching

### Lõppseis:

![seitsmes pilt](https://i.imgur.com/5MSrOF4.png)

![kaheksas pilt](https://i.imgur.com/nN5cYLb.png)


