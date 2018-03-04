Vue.js’iga saab luua erinevaid dünaamilisi rakendusi, kuid seni oleme ainult uurinud selle raamistiku funktsionaalsusi, ning kõik meie näited ei ole pakkunud praktilisi lahendusi veebiarenduse vallas. Selle alapeatükki vältel vaatame kuidas me saame seni omandatud teadmisi rakendada vormide külge (Logrocket, 2017).

Kõige tavalisem vormi element ```<input type=”text”>``` saab kergelt liidestada meie Vue.js andmete külge **_v-model_** direktiiviga. Nüüd meil on kahe-poolne andmete sidumine, ning saame reaalajas uuendada meie nimi väärtust.

```
<div id="exercise">
	<p>Sinu nimi on: {{ formData.name }}</p>
	<form>
		<input type="text" v-model="formData.name" value=“Autor“>
	</form>
</div>
<script>
    new Vue({
        el: '#exercise',
		data : {
			formData : {
				name: '',
			}
		}
    });
</script>
```

**Koodinäide 26. Input välja liidestamine meie andmete objektiga v-model direktiiviga**

Pidage meeles, et **_v-model_** ignoreerib kõiksugu eelnevaid atribuudi väärtusi ```<input>``` elemendi küljes, nagu eelnevas koodis ```value=“Autor“```. Soovi korral saab ise määrata nimi algse väärtuse (Logrocket, 2017).

```<textarea>``` toimib sama moodi, nagu ```<input>```, ning selle ainuke piirang on, et me ei saa siduda selle väärtust loogeliste sulgude kujul (Logrocket, 2017).

```<textarea>{{ formData.text }}</textarea>```

**Koodinäide 27. Kuidas ei saa siduda väärtust <textarea> sees**

```<textarea v-model=”formData.text”></textarea>```

**Koodinäide 28. Kuidas peaks siduma väärtust <textarea> sees**

Võiks arvata, et ```<select>``` puhul peame siduma **_v-model_** selle individuaal ```<option>``` valikutega, kuid tegelikult piisab kui me lisame selle ```<select>``` elemendile. Me peame endiselt defineerima muutuja nime, kuid selle väärtus tuleb ```<option><option>``` vahelisest sisust.

```
<div id="exercise">
	<p>Sinu valik on: {{ selectedOption }}</p>
	<form>
		<select v-model="selectedOption">
			<option>Valik 1</option>
			<option>Valik 2</option>
			<option>Valik 3</option>
		</select>
	</form>
</div>
<script>
    new Vue({
        el: '#exercise',
		data : {
			selectedOption : ''
		}
    });
</script>

```
**Koodinäide 29. Kuidas siduda <select> element**

Checkbox tüüpi sisendil tuleb määrata boolean väärtus (true/false).

```
<div id="exercise">
	<p>Sinu valik on: {{ formData.userChoice }}</p>
	<form>
		<label>
		  <input type="checkbox" v-model="formData.userChoice">
			<p>Valik 1</p>
		</label>
	</form>
</div>
<script>
    new Vue({
        el: '#exercise',
		data : {
			formData : {
				userChoice: false
			}
		}
    });
</script>
```
**Koodinäide 30. Checkbox tüüpi sisendi kasutus**

Mitme checkboxi puhul tuleb vaid määrata mõlemale elemendile **_v-model_** atribuut sama väärtusega, ning selle väärtuse tuleb defineerida massiivina. Samuti tuleb anda mõlemale sisendile **_value_** atribuut.

```
<div id="exercise">
	<p>Sinu valik on: {{ formData.userDecision }}</p>
	<form>
		<label><input type="checkbox" v-model="formData.userDecision" value="valik 1"><p>Valik 1</p></label>
		<label><input type="checkbox" v-model="formData.userDecision" value="valik 2"><p>Valik 2</p></label>
	</form>
</div>
<script>
    new Vue({
        el: '#exercise',
		data : {
			formData : {
				userDecision: []
			}
		}
    });
</script>
```

**Koodinäide 31. Mitme checkbox’i rakendamine**

Viimase elemendi puhul, kasutame sama loogikat mis eelmises näites (Koodinäide 29). Raadio nupud jagavad sama **_v-model’i_** poolt liidestatud väärtust.

```
<div id="exercise">
	<p>Sinu valik on: {{ formData.userDecision }}</p>
	<form>
    <label><input v-model="formData.userDecision" type="radio" value="Jah">Jah</label>
    <label><input v-model="formData.userDecision" type="radio" value="Ei">Ei</label>
	</form>
</div>
<script>
    new Vue({
        el: '#exercise',
		data : {
			formData : {
				userDecision: ''
			}
		}
    });
</script>
```

**Koodinäide 32. Raadio nupude liidestamine**


