Eelmistes näidetes me saime selgeks, et me võime kuvada sama komponenti mitu korda. Nüüd tutvustame veel ühe Vue.js’ile isepärase mõiste. 

Slot lubab meil edastada sisu komponentidele. Näiteks, kui meil on sama komponent mitu korda kuvatud, aga me tahame, et selle staatiline sisu oleks erinev, me lisame komponendi mallile ```<slot></slot>```, ning anname talle vanemalt sisu mida me soovime näha.


```
<div id="exercise">
	<my-title><h1>Esimene pealkiri</h1></my-title>
	<my-title><h1>Teine pealkiri</h1></my-title>
</div>
<script>
Vue.component('my-title', {
	template: '<div><slot></slot></div>',
})
    new Vue({
        el: '#exercise',
    });
</script>
```

**Koodinäide 24. <slot> kasutus komponendi sees**

Juhul kui me tahame anda mitu slot’i saame neid eristada _name_ atribuudi abil.

```
<div id="exercise">
	<my-title><h1 slot="header">Esimene pealkiri</h1><p slot="content">Lorem ipsum dolor</p></my-title>
	<my-title><h1 slot="header">Teine pealkiri</h1><p slot="content">Sit amet</p></my-title>
</div>
<script>
Vue.component('my-title', {
	template: '<div><slot name="header"></slot><slot name="content"></slot></div>',
})
    new Vue({
        el: '#exercise',
    });
</script>
```

**Koodinäide 25. Nimega eristatavad slot’id**

Eeltoodud näites võis komponendi teise slot’i jätta nimeta. Vue.js oleks automaatselt pannud teise sloti sisu default slot’i.
