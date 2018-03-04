Direktiiv on juhend, mida me lisame oma HTML koodi. Selle tunneb „v-“ eesliite järgi ära. Eelmises näites me kasutasime v-model direktiivi, mis lubas meil luua kahesuunalise andmete sidumise. VueJS’il on sisse ehitatud üheksa direktiivi, ning kui sellest ei piisa võib arendaja defineerida ka oma direktiivid.

```
<div id="harjutus">
	<input type="button" v-on:click="show = !show" value="Nimekiri toggle">
	<div v-if="show">
		<ul v-for="nimi in nimed">
			<li>{{ nimi }}</li>
		</ul>
	</div>
	<div v-else>
		<p>Nimekiri on tühi...</p>
	</div>
</div>
<script>
    new Vue({
        el: '#harjutus',
        data: {
            show: true,
            nimed: ['Fred', 'Toomas', 'Kris', 'Raigo'],
        }
    });
</script>
```
**Koodinäide 8. Direktiivide kasutus**

Antud koodis on kasutusel kolm kõige praktilisemat direktiivi: 

* v-on: Peamiselt kasutatakse, et kuulata HTML’is kasutaja interaktsioone (nupu vajutus, teksti sisestus) meie dokumendil. Antud koodis kuulatakse nupu vajutust, ning selle aktiveerumisel vahetatakse loogikamuutuja „show“ selle vastandväärtuseks;
* v-if: Lubab meil luua tingimuslauseid HTML elementide vahel. Vastavalt tingimusele, VueJS näitab või peidab elementi, mille vahele ta on sisestatud. See direktiiv otsib automaatselt v-else või v-else-if tingimusi, kuid võib kasutada ka ilma nendeta nagu tavalises JavaScript koodis;
* v-for: Täidab sama funktsiooni, mida iga teinegi for-tsükkel. Selle koodi puhul ta laeb meie nimede massiivi <ul> elemendi sees.

Lisaks koodis välja toodud direktiivile on veel neli varianti:

* v-show: Võtab sisendiks tingimuslause nagu v-if. Nende peamine vahe seisneb selles, et v-if kustutab või näitab elementi objektimudelist, ning v-show ainult muudab elemendi display reeglit block’ilt none’ile.
* v-bind: Seob väärtused HTML elemendi atribuutide külge. Seni oleme kasutanud loogelisi sulge, et siduda defineeritud väärtused HTML elementide vahel. Selle piirang on, et me ei saa sama meetodit kasutada näiteks sellisel kujul:

```<div class=”{{ nimi }}”>Minu element</div>```

**Koodinäide 9. Kuidas mitte siduda andmeid atribuudi külge**

Vaid tuleb kasutada v-bindi, sellisel kujul:

```<div v-bind:class=”nimi”>Minu element</div>```

**Koodinäide 10. Kuidas õieti siduda andmeid atribuudi külge**

* v-text: täidab sama funktsiooni mis loogelised sulud andmete kuvamisel.

```<div v-text=”nimi”></div>```

```<div>{{ nimi }}</div>```


**Koodinäide 11. Kahte moodi kuidas siduda andmeid ühe-poolselt HTML koodiga.**

* v-model: Loob kahesuunalise andmete sidumise HTML koodis. Tavaliselt kasutatakse <input>, <textarea>, <select> elementidega.