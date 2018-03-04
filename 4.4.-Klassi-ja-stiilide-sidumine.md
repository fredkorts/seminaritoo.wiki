Tihti tuleb meil rakendust arendades dünaamiliselt muuta meie elementide klasse või nende stiili atribuute. Me võime seda teha nii jQuery’ga või puhta JavaScriptiga, kuid VueJS annab meile palju elegantsema lahenduse.

Kuna klass ja stiil on HTML elementide atribuudid siis me võime neid manipuleerida eelnevalt mainitud  **_v-bind_** direktiiviga.

Meil on mitu moodust kuidas me saame siduda klasse. 

```
<div id="exercise">
	<!--Esimene meetod-->
	<div v-bind:class="myClass"><h1>Minu tiitel</h1></div>
	<div v-bind:class="[class1, class2] "><h1>Minu tiitel</h1></div>

	<!--Teine meetod-->
	<div v-bind:class="{ red : booleanVar}"><h1>Minu 
tiitel</h1></div>
	<div v-bind:class="{ red : booleanVar, error-class : errorInCode}"><h1>Minu tiitel</h1></div>
</div>
<script>
    new Vue({
        el: '#harjutus',
		data : {
			myClass : 'red',
			class1 : ’random-class’,
			class2 : ’random-class-2’
			booleanVar : false,
		}
    });
</script>

```

**Koodinäide 12. Klassi sidumine väärtusega**

Esimene meetod on tavaline väärtuse sidumine **_v-bind_** abil, kus klassile antud väärtus osutab meie VueJS koodi muutujale. Lisaks sellele on meil ka võimalus siduda klasside massiiv.

Teine meetod annab klass atribuudile objekti mille valideerumis põhjal me kas lisame või eemaldame klassi. Selle meetodi puhul võime samade sulgude vahele panna mitu sellist kontrolli.

```
<div id="exercise">
	<div v-bind:class="myClass" v-bind:style="{ width: myWidth + 'px' }"></div>
	<button v-on:click="increaseSize">Suurenda</button>
</div>
<script>
    new Vue({
        el: '#exercise',
		data : {
			myClass : 'red',
			myWidth: 50,
			booleanVar : false,
		},
		methods : {
			increaseSize() {
				this.myWidth += 25;
			}
		}
    });
</script>
<style>
	.red {
		height: 50px;
		background: red;
		border: 2px solid black;
		transition: width .5s ease;
	}
</style>

```

**Koodinäide 13. Stiili sidumine väärtusega.**

Stiilide ja klasside sidumine käib sama moodi, ning ülal olevas näites anname praktilise rakenduse sellel teemal. Siin näites liitsime elemendi laiuse reegli väärtusega mille me defineerisime VueJS eksemplaris, ning lõime meetodi mis suurendab seda. Tulemuseks on dünaamiline stiili muutus