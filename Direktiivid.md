Direktiiv on juhend, mida me lisame oma HTML koodi. Selle tunneb „v-“ eesliite järgi ära. Eelmises näites me kasutasime **_v-model_** direktiivi, mis lubas meil luua kahesuunalise andmete sidumise. VueJS’il on sisse ehitatud üheksa direktiivi, ning kui sellest ei piisa võib arendaja defineerida ka oma direktiivid.

```
<div id="exercise">
	<input type="button" v-on:click="show = !show" value="Nimekiri toggle">
	<div v-if="show">
		<ul v-for="name in names">
			<li>{{ name }}</li>
		</ul>
	</div>
	<div v-else>
		<p>Nimekiri on tühi...</p>
	</div>
</div>
<script>
    new Vue({
        el: '#exercise',
        data: {
            show: true,
            names: ['Fred', 'Toomas', 'Kris', 'Raigo'],
        }
    });
</script>

```
**Koodinäide 8. Direktiivide kasutus**

Antud koodis on kasutusel kolm kõige praktilisemat direktiivi: 

* **_v-on_**: Peamiselt kasutatakse, et kuulata HTML’is kasutaja interaktsioone (nupu vajutus, teksti sisestus) meie dokumendil. Antud koodis kuulatakse nupu vajutust, ning selle aktiveerumisel vahetatakse loogikamuutuja „show“ selle vastandväärtuseks;
* **_v-if_**: Lubab meil luua tingimuslauseid HTML elementide vahel. Vastavalt tingimusele, VueJS näitab või peidab elementi, mille vahele ta on sisestatud. See direktiiv otsib automaatselt **_v-else_** või **_v-else-if_** tingimusi, kuid võib kasutada ka ilma nendeta nagu tavalises JavaScript koodis;
* **_v-for_**: Täidab sama funktsiooni, mida iga teinegi for-tsükkel. Selle koodi puhul ta laeb meie nimede massiivi ```<ul>``` elemendi sees.

Lisaks koodis välja toodud direktiivile on veel neli varianti:

* **_v-show_**: Võtab sisendiks tingimuslause nagu **_v-if_**. Nende peamine vahe seisneb selles, et **_v-if_** kustutab või näitab elementi objektimudelist, ning **_v-show_** ainult muudab elemendi display reeglit block’ilt none’ile.
* **_v-bind_**: Seob väärtused HTML elemendi atribuutide külge. Seni oleme kasutanud loogelisi sulge, et siduda defineeritud väärtused HTML elementide vahel. Selle piirang on, et me ei saa sama meetodit kasutada näiteks sellisel kujul:

```<div class=”{{ name }}”>Minu element</div>```

**Koodinäide 9. Kuidas mitte siduda andmeid atribuudi külge**

Vaid tuleb kasutada **_v-bindi_**, sellisel kujul:

```<div v-bind:class=”name”>Minu element</div>```

**Koodinäide 10. Kuidas õieti siduda andmeid atribuudi külge**

* **_v-text_**: täidab sama funktsiooni mis loogelised sulud andmete kuvamisel.

```<div v-text=”name”></div>```

```<div>{{ name }}</div>```


**Koodinäide 11. Kahte moodi kuidas siduda andmeid ühe-poolselt HTML koodiga.**

* **_v-model_**: Loob kahesuunalise andmete sidumise HTML koodis. Tavaliselt kasutatakse ```<input>```, ```<textarea>```, ```<select>``` elementidega.