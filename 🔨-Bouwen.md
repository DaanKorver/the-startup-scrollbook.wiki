**Aangezien wij alle assets hebben ontvangen van de opdrachtgever, was het al snel duidelijk dat wij meteen aan de slag konden gaan met de code. Wij hebben als team besloten om dit project met Svelte te bouwen. Dit omdat Svelte een snelle compiler is voor Javascript.**

## 🦯 Living Styleguide
De styleguide, hebben wij tot leven gebracht met behulp van vanilla HTML, CSS & JS. Hierbij worden alle stylen, componenten, kleuren etc. weergegeven op de website.

- [🌐 Live](http://gotstyleguide.student.fdnd.nl/)
- [😸 Repository](https://github.com/fdnd-styleguides/scrollbook)


##-- 🍊 Svelte--

Svelte is een gratis en open-source front-end compiler gemaakt door Rich Harris en onderhouden door de Svelte teamleden. Svelte applicaties bevatten geen framework-script.

<img src="https://github.com/DaanKorver/the-startup-scrollbook/blob/main/docs/svelte-image.png?raw=true" alt="Svelte Image">

## 🍰 Taakverdeling
**Verder hebben wij binnen het team een aantal taken verdeeld. De uitgebreide taakverdeling is ook te zien op ons [ Github Projects Board](https://github.com/DaanKorver/the-startup-scrollbook/projects/1)**
### 🧙‍♂️ Daan's Taken
**Build Issues**
- [⚡️ Deploy Script #1](https://github.com/DaanKorver/the-startup-scrollbook/issues/1)
- [📄 Page Transitions #2](https://github.com/DaanKorver/the-startup-scrollbook/issues/2) 
- [📜 Scroll Animations #3](https://github.com/DaanKorver/the-startup-scrollbook/issues/3)
- [👹 Balrog Smoke #4](https://github.com/DaanKorver/the-startup-scrollbook/issues/4)
- [🚏 Routing #6](https://github.com/DaanKorver/the-startup-scrollbook/issues/6)
- [🧙‍♂️ Main Layout #9](https://github.com/DaanKorver/the-startup-scrollbook/issues/9)

**Documentation Issues**
- [⼳ Wiki #7](https://github.com/DaanKorver/the-startup-scrollbook/issues/7)
- [🤓 Readme #8](https://github.com/DaanKorver/the-startup-scrollbook/issues/8)

### 🧝‍♂️ Justin's Taken 
**Build Issues**
- [⚡️ Deploy Script #1](https://github.com/DaanKorver/the-startup-scrollbook/issues/1)
- [📜 Scroll Animations #3](https://github.com/DaanKorver/the-startup-scrollbook/issues/3)
- [🎬 Starting Screen #5](https://github.com/DaanKorver/the-startup-scrollbook/issues/5)
- [🧙‍♂️ Main Layout #9](https://github.com/DaanKorver/the-startup-scrollbook/issues/9)
- [🏡 Home Page #10](https://github.com/DaanKorver/the-startup-scrollbook/issues/10)

**Documentation Issues**
- [⼳ Wiki #7](https://github.com/DaanKorver/the-startup-scrollbook/issues/7)
- [🤓 Readme #8](https://github.com/DaanKorver/the-startup-scrollbook/issues/8)

## 📚 LibLoader
Voor dit project maken wij gebruik van wat externe libraries. Wij gebruiken GSAP, ScrollMagic en de GSAP plugin voor ScrollMagic. Hiervoor wouden wij eerst node dependecies gebruiken zodat we zelf niet de scripts in moesten laden. Helaas traden er wat complicaties op waardoor het niet werkten. Daarom hebben we besloten om een eigen loader te maken om de libraries in te laden. Hiervoor hebben we wat documentatie voor geschreven zodat we weten hoe we het component moeten gebruiken.

```js
<script>
import LibLoader from "./lib/LibLoader.svelte"

function onLoad() {
//Alle code met ScrollMagic en GSAP komt hier.
}
</script>

<LibLoader url={[
 "https://cdnjs.cloudflare.com/ajax/libs/ScrollMagic/2.0.7/ScrollMagic.min.js",
 "https://cdnjs.cloudflare.com/ajax/libs/gsap/3.9.1/gsap.min.js",
  "https://cdnjs.cloudflare.com/ajax/libs/ScrollMagic/2.0.5/plugins/animation.gsap.js"
]} on:loaded={onLoad} />
```

## 🍀 Framework Switch
Al gauw kwamen wij achter dat Svelte geen match was voor ons om er mee te werken. De reden hiervoor is, is omdat de routing niet goed voor elkaar kregen. Hierdoor zijn wij geswitcht terug naar de roots van Nuxtjs. Nuxtjs is een framework gebouwd op Vuejs. Nuxtjs boost de productivity van development, omdat er al heel veel features ingebouwd zitten. Denk hierbij aan routing, SEO optimalisatie en worden components automatisch geimporteert. 

## 👩‍💻 Code Conventions
Binnen het team hebben wij een aantal code conventions gemaakt. Deze is te zien op de [💻 Code Conventions](https://github.com/DaanKorver/the-startup-scrollbook/wiki/%F0%9F%92%BB-Code-Conventies) pagina.