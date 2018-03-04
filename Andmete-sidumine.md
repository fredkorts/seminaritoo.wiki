Üks VueJS põhitunnusjooni on tema dünaamiline andmete sidumissüsteem. See tähendab, et ta hoiab meie andmeid sünkroonis HTML ja VueJS eksemplari vahel. 

Eelmises koodinäites (koodinäide 3.) me defineerisime kasutaja nime ja vanuse, ning sidusime selle paragrahvi elementide vahele. Seda nimetatakse ühepoolseks andmete sidumiseks.

Defineeritud andmeid saab välja kutsuda HTML’is väga otsekohese süntaksi kujul, nimelt kasutame loogelisi sulge ja nende vahel meie defineeritud andmed või meetodid. Seda nimetatakse andmete interpolatsiooniks.

```
{{  nimi }} 
{{ vanus }}
{{ juhuslikNumber() }}
```
**Koodinäide 4. Andmete esitamine**

VueJS lubab meil kasutada ka JavaScript avaldisi nende sulgude sees, seega selline kood on täiesti lubatud:

```
{{ vanus + 1 }}
{{ nimi.split(‘’).reverse(‘’).join(‘’) }}
```
**Koodinäide 5. JavaScript avaldiste kasutus VueJS sulgude vahel.**

Ainuke piirang sellisele koodile on, et ta ei tohi sisaldada väiteid ega tingimuslauseid, näiteks:

```
{{ var vanus = 1 }}
{{ if(vanus<26) { return vanus} }}
```
**Koodinäide 6. JavaScripti näide mida ei tohi kasutada VueJS sulgude vahel.**

Kahesuunaline andmete sidumine toimub, kui andmed liiguvad DOM’ist VueJS suunas. Ideaalne näide oleks, kui me lisaks andmete sidumise _<input>_ elemendile.

```
<html>
<head><script src="https://unpkg.com/vue/dist/vue.js"></script></head>
	<body>
		<div id="harjutus">
			<p>Autori nimi on: {{ nimi }} </p>
			<input type="text" v-model="nimi">
		</div>
	</body>
	<script>
		new Vue ({
			el: '#harjutus',
			data: { nimi: "Fred",vanus: 26},
		})
	</script>
</html>
```
**Koodinäide 7. Kahesuunaline andmete adnmete sidumine input elemendi näitel**

Ülemises koodinäites (Koodinäide 7.) me kasutasime VueJS’ile omapärast html atribuuti v-model, et luua kahesuunaline andmete sidumine. Seda nimetatakse direktiiviks, ning see on meie järgmise peatüki teemaks.



