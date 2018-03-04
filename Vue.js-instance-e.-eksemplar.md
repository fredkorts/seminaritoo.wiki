Iga VueJS rakenduse põhjaks on selle üksikesindaja e. eksemplar. Selle koodi ülesanne on juhtida terve või osa meie rakendusest. Näiteks, kui meil on veebilehel mitu erinevat rakendust VueJS baasil, siis iga ühe jaoks on soovitatav kasutada eraldi VueJS eksemplar.

VueJS eksemplar saab endale parameetriks objekti mille sees me defineerime andmed, meetodid, HTML element millega soovime siduda meie rakendust jpm. All toodud näites on välja toodud vaid kõige enim kasutatavad parameetrid.

```
<html>
	<head><script src="https://unpkg.com/vue/dist/vue.js"></script></head>
	<body>
		<div id="harjutus">
			<p>Autor: {{ nimi }} </p>
			<p>Autori vanus: {{ vanus }} </p>
			<p>Juhuslik number: {{ juhuslikNumber() }}</p>
		</div>
	</body>
	<script>
		new Vue ({
			el: '#harjutus',
			data: {nimi: "Fred", vanus: 26,},
			methods: {
				juhuslikNumber: function() {
					return Math.floor(Math.random() * (100 - 1) + 1);
				}
			}
		})
	</script>
</html> 
```
**Koodinäide 3. VueJS eksemplari näide.**

* el: Defineerib meie rakenduse ulatuse HTML koodis. Võtab sisendiks HTML elementi id. Meie näite puhul on selleks "#harjutus"
* data: Andmete objekt kus me defineerime meie rakenduses kasutatavad väärtused. Näiteks "nimi" ja "vanus".
* methods: VueJS meetodid on puhas JavaScript funktsioonid. Ainuke erinevus on, et me peame neid defineerima "methods" objekti sees. 


