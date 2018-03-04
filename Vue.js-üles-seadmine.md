Vue.js projekti saab kolme moodi üles sättida, aga kaks neist on põhimõtteliselt sama meetod, seega siin peatükkis räägib praktilises mõttes kahest meetodist.

## Vue.js failile viitamine

```
<html>
    <head>
	<script type=”text/javascript” src=”vue.min.js”></script>
    </head>
    <body>
    </body>
</html>
```
**Koodinäide 1. Vue.js failile viitamine HTML'is**

Ülaltoodud näites tõmbasime vue.min.js faili ametlikust Github repositooriumis ja panime talle viite meie HTML failis. Sellest täitsa piisab, et alustada meie rakendusega. Alternatiiv oleks viidata failile mis asub CDN aadressil:

```
<html>
    <head>
	<script type=”text/javascript” src=”https://cdn.jsdelivr.net/npm/vue@2.5.13/dist/vue.js”></script>
    </head>
    <body>
    </body>
</html>
```
**Koodinäide 2.Vue.js failile viitamine HTML'is CDN abil**

## Vue-cli

Vue.js pakub arendajatele ka käsurea vahendit, et kiirelt ja mugavalt panna vaid paari käsuga meie projekt üles lokaal serverisse. See on soovitatav meetod, kui plaanite arendada suuremat rakendust, ning teil on vaja testida ja kompileerida oma kood tootmis valmis olekusse.

Siin kohal tuleb mainida, et selle meetodi eelduseks on Node.JS olemasolu arvutil kuhu te plaanite installeerida vue-cli. Lihtsuse mõttes Autor ei kasuta seda meetodid ülejäänud seminaritöö raames, vaid tutvustab lugejale seda meetodid puhtalt akadeemilistel põhjustel.

![kasurida1](https://i.imgur.com/JvjIUMF.png)

**Joonis 1. vue-cli installeerimine**



Ülaltoodud joonisel anname npm käsu (Node.JS paketti haldus süsteem) installeerida vue-cli globaalselt. Me võime ka teha nii, et installeerime selle ainult meie projekti kausta, aga see on juba haldus teema ja lihtsuse mõttes laseme vue-cli tervele süsteemile peale.

![kasurida2](https://i.imgur.com/ehHCiPn.png)

**Joonis 2. vue projekti konfigureerimine**



Nüüd kui meil on vue-cli peale pandud saame anda talle käsu, et panna meie projekt üles. Vaatame seda käsku lähemalt ja lahkame selle individuaal osadeks

* vue-init - initsialiseerime vue projekti;
* webpack-simple - siin kohal tuleb meil valida mall mille põhjal meie projekt seadistatakse. Vue.js’il on valida kuue erineva malli vahel: webpack, pwa, webpack-simple, simple, browserify ja browserify-simple;
* rakendus - anname käsule kausta nime mida soovime luua, ning kuhu pannakse meie projekt.

Webpack-simple on ideaalne kasutaja jaoks kes soovib luua väikse kuni kesmise suurusega rakenduse.

Meilt palutakse veel paar sisendit, nimelt mis on meie projekti nimi, selle kirjeldus, autor, litsents ja kas me soovime kasutada SASS’i.

Nüüd on meil projekt olemas, aga veel tuleb see jooksutada. Õnneks ei pea midagi netist järgi uurima, vue annab meile need kolm käsku, et panna meie projekt käima. Lähme kausta käsuga „cd rakendus“, anname käsu installeerida meie projekti dependency’d ning paneme lokaal serveri käima „npm run dev“ käsuga. 

![tulemus](https://i.imgur.com/kJYiKVX.png)

**Joonis 3. rakendus jookseb lokaal serveris**

