Komponendid on VueJS üks kõige võimsamatest funktsionaalsustest. Nad pakuvad võimaluse organiseerida meie kood eraldi plokkideks (Vuejs, kuupäev puudub).

Suuremate rakenduste puhul on soovitatav eraldada meie kood väiksemateks tükkideks, kuid keegi ei keela hoida kogu meie rakenduse loogikat ühes failis.

Enne kui me saame kasutada oma uut komponenti, tuleb meil see registreerida. Seda tehakse koodiga:

```
Vue.component(‘my-component’,{
	template: ‘<div>Minu component</div>’
})
```
**Koodinäide 14. Komponendi registreerimine**

Võtame eelmise koodinäite kus me kuvasime nimekirja ning muudame osa sellest eraldi komponendiks.

```
<div id="exercise">
	<input type="button" v-on:click="show = !show" value="Nimekiri toggle">
	<div v-if="show">
		<ul v-for="name in names">
			<li>{{ name }}</li>
		</ul>
	</div>
	<div v-else>
		<empty-list></empty-list>
		<empty-list></empty-list>
<empty-list></empty-list>
	</div>
</div>
<script>
	Vue.component('empty-list',{
		template:'<p>Nimekiri on tühi...</p>'
	})
    new Vue({
        el: '#exercise',
        data: {
            show: true,
            names: ['Fred', 'Toomas', 'Kris', 'Raigo'],
        }
    });
</script>
```

**Koodinäide 15. Komopendid kasutus**

Antud koodis võtsime varasema ```<p>Nimekiri on tühi...</p>``` osa meie HTMList ning tegime sellest eraldi komponendi mida me võime välja kutsuda kus iganes meie rakenduse siseselt. 

Komponente saab registreerida kahte moodi, globaalselt ja lokaalselt. Antud näites kasutasime globaalset meetodid. Juhul kui soovime piirata kus me saame oma komponenti kuvada tuleb seda registreerida lokaalselt:

```
var myComponent = { template: '<div><p>Nimekiri on tühi… </p></div>' };
new Vue({
    el: '#exercise', 
    components: {'empty-list': myComponent}
});
```

**Koodinäide 16. Lokaalne komponendi registreerimine**

Komponendid on väga sarnased VueJS eksemplarile. Neil on peaaegu kõik samad parameetrid, ning ainuke erinevus seisneb selles kuidas komponent peab tagastama andmeid.

```
Vue.component('empty-list',{
    template:'<p> {{ error-message }} </p>',
    data() {
        return {
            error-message: 'Nimekiri on tühi...'
        }
    }
})
```

**Koodinäide 17. Komponendi andmete tagastus näide**

Iga kord kui me kuvame oma komponenti on meil tegemist eraldi eksemplariga, ning just selle tõttu on meil vaja et neil oleks eraldi scope. Vastasel juhul kui ühes komponendis toimuks muudatus siis see peegelduks kõikide teiste näol.

Järgmisena vaatame kuidas toimub komponentide vaheline suhtlus. Peamine viis kuidas saab vanemalt lapsele (VueJS eksemplarilt komponendile või komponendilt alamkomponendile) andmeid edastada on läbi **_props_** atribuudi.

```
<div id="exercise">
	<empty-list status="Nimekiri on endiselt tühi..."></empty-list>
</div>
<script>
	Vue.component('empty-list',{
		template:'<p> {{ status }} </p>',
		props: ['status']
	})
    new Vue({
        el: '#exercise',
    });
</script>
```

**Koodinäide 18. Andmete edastamine vanemalt lapesele props atribuudiga.**

Ülaltoodud näites registreerisime oma propi nimetuse ning sisestasime sõnumi mida me tahtsime näha, aga see veel ei ole vanema ja lapse vaheline andmete edastus. Selle jaoks tuleb kasutada   **_v-bind_** direktiivi.

```
<div id="exercise">
	<empty-list :status="myVariable"></empty-list>
</div>
<script>
	Vue.component('empty-list',{
		template:'<p> {{ status }} </p>',
		props: ['status']
	})
    new Vue({
        el: '#exercise',
		data: { myVariable: 'Nimekirjas puuduvad andmed...'}
    });
</script>
```

**Koodinäide 19. Andmete sidumine vanemalt lapsele props ja v-bind atribuudiga**

Vahest on meil vaja kontrollida milliseid andmeid me edastame mistahes põhjusel. VueJS’il on selle jaoks eraldi kontroll sisse ehitatud. 

```
props: {
	name: String,
	status: {
		type: String,
		default: 'Sisend tekst'
	},
	age: {
		type: Number,
		required: true
	}
}
```

**Koodinäide 20. Sisendi kontroll**

Seni me oleme näinud ainult ühes suunas andmete voogu, vanemalt lapsele. Kindlasti tekivad juhused kus läheb vaja saata andmeid lapselt vanemale. Selle jaoks peame vaatama eri sündmusi. Siin tuleb kasuks v-on direktiiv millest sai varem räägitud.

Iga VueJS eksemplaril on oma kuulajate liides. See tähendab, et ta kuulab evente, ning suudab neid vallandada. Selleks et andmed jõuaks kuhugi välja tuleb meil defineerida event nimi mille kaudu toimub andmete vahetus, ning lapse komponendis tuleb otsustada milliseid andmeid saadame. All olevas koodis saadame lapse muutuja **_childValue_**. 

```
<div id="exercise">
	<p>{{ total }}</p>
        <p>Lapse summa {{ childTotal }}</p>
	<my-button v-on:toParent="increaseTotal"></my-button>
</div>
<script>
Vue.component('my-button', {
	template: '<button v-on:click="increaseValue">{{ childValue }}</button>',
	data: function () {
		return {
			childValue: 0
		}
	},
	methods: {
		increaseValue: function () {
			this.childValue++
			this.$emit('toParent', this.childValue)
		}
	}
})
    new Vue({
        el: '#exercise',
		data: { total: 0, childTotal: 0},
		methods: {
			increaseTotal: function (childValue) {
				this.total++;
                                this.childTotal = childValue;
			}
		}
    });
</script>
```

**Koodinäide 21. Andmete edastamine lapselt vanemale.**

Suuremates Vue.js rakendustes on meil ka kolmas meetod mis lubab komponentidel jagada infot väljaspool vanema-lapse hierarhiat, ning selleks on tühi Vue.js eksemplar. 

```var eventBus = new Vue();```

**Koodinäide 22. tühi Vue.js eksemplar**

Me ei pea midagi selle sees defineerima, ning piisab vaid sisse ehitatud funktsioonidest($emit ja $on), et vahetada andmeid komponentide vahel, ning kutsume selle välja oma komponentides

```
//esimene komponent vallandab eventi
eventBus.$emit(‘listenToThisEvent’, eventVariable)

//teine component kuulab
eventBus.$on(‘listenToThisEvent’, doSomething(eventVariable))
```

**Koodinäide 23. Andmete edastus kahe erineva komponendi vahel**