Tihti tuleb meil rakendust arendades dünaamiliselt muuta meie elementide klasse või nende stiili atribuute. Me võime seda teha nii jQuery’ga või puhta JavaScriptiga, kuid VueJS annab meile palju elegantsema lahenduse.

Kuna klass ja stiil on HTML elementide atribuudid siis me võime neid manipuleerida eelnevalt mainitud  v-bind direktiiviga.

Meil on mitu moodust kuidas me saame siduda klasse. 

```
<div id="harjutus">
	<!--Esimene meetod-->
	<div v-bind:class="minuKlass"><h1>Minu tiitel</h1></div>
	<div v-bind:class="[klass1, klass2] "><h1>Minu tiitel</h1></div>

	<!--Teine meetod-->
	<div v-bind:class="{ punane : booleanMuutuja}"><h1>Minu 
tiitel</h1></div>
	<div v-bind:class="{ punane : booleanMuutuja, error-klass : vigaSees}"><h1>Minu tiitel</h1></div>
</div>
<script>
    new Vue({
        el: '#harjutus',
		data : {
			minuKlass : 'punane',
			klass1 : ’suvaline-klass’,
			klass2 : ’suvaline-klass-2’
			booleanMuutuja : false,
		}
    });
</script>
```

**Koodinäide 12. Klassi sidumine väärtusega**

Esimene meetod on tavaline väärtuse sidumine v-bind abil, kus klassile antud väärtus osutab meie VueJS koodi muutujale. Lisaks sellele on meil ka võimalus siduda klasside massiiv.

Teine meetod annab klass atribuudile objekti mille valideerumis põhjal me kas lisame või eemaldame klassi. Selle meetodi puhul võime samade sulgude vahele panna mitu sellist kontrolli.

```
<div id="harjutus">
	<div v-bind:class="minuKlass" v-bind:style="{ width: laius + 'px' }"></div>
	<button v-on:click="increaseSize">Suurenda</button>
</div>
<script>
    new Vue({
        el: '#harjutus',
		data : {
			minuKlass : 'punane',
			laius: 50,
			booleanMuutuja : false,
		},
		methods : {
			increaseSize() {
				this.laius += 25;
			}
		}
    });
</script>
<style>
	.punane {
		height: 50px;
		background: red;
		border: 2px solid black;
		transition: width .5s ease;
	}
</style>
```

**Koodinäide 13. Stiili sidumine väärtusega.**

Stiilide ja klasside sidumine käib sama moodi, ning ülal olevas näites anname praktilise rakenduse sellel teemal. Siin näites liitsime elemendi laiuse reegli väärtusega mille me defineerisime VueJS eksemplaris, ning lõime meetodi mis suurendab seda. Tulemuseks on dünaamiline stiili muutus