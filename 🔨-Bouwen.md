**Aangezien wij alle assets hebben ontvangen van de opdrachtgever, was het al snel duidelijk dat wij meteen aan de slag konden gaan met de code. Wij hebben als team besloten om dit project met Svelte te bouwen. Dit omdat Svelte een snelle compiler is voor Javascript.**

## 🥅 User Goal
Tijdens het bouwen, hebben wij altijd één ding in ons achterhoofd. Wat is onze **_user goal_**? Wie is onze gebruiker? Onze user goal is: Als gebruiker wil ik meer lezen met behulp van de interactieve scrollbooks van scrollbook zodat ik kennis kan opdoen en mijzelf kan ontwikkelen waarbij onze gebruiker een lezer is die nog niet van lezen houdt tussen de 16 en 20.

## 🦯 Living Styleguide
De styleguide, hebben wij tot leven gebracht met behulp van vanilla HTML, CSS & JS. Hierbij worden alle stylen, componenten, kleuren etc. weergegeven op de website.

- [🌐 Live](http://gotstyleguide.student.fdnd.nl/)
- [😸 Repository](https://github.com/fdnd-styleguides/scrollbook)


## 🥝 Nuxtjs
Nuxtjs is een framework gebouwd op Vuejs. Nuxtjs boost de productivity van development, omdat er al heel veel features ingebouwd zitten. Denk hierbij aan routing, SEO optimalisatie en worden components automatisch geimporteert. 
![Nuxtjs - Splash Screen](https://raw.githubusercontent.com/DaanKorver/the-startup-scrollbook/main/docs/nuxtjs-splash-screen.png)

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

## 🔥 Libraries 
We gebuiken een aantal libraries om de scrolling tot perfectie te maken. Hieronder worden een aantal libraries beschreven die wij voor dit project hebben gebruikt.

- [📜 ScrollMagic](https://scrollmagic.io/)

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
- [🔥 Fire Particles #15](https://github.com/DaanKorver/the-startup-scrollbook/issues/15)

**Documentation Issues**
- [⼳ Wiki #7](https://github.com/DaanKorver/the-startup-scrollbook/issues/7)
- [🤓 Readme #8](https://github.com/DaanKorver/the-startup-scrollbook/issues/8)

## 👩‍💻 Code Conventions
Binnen het team hebben wij een aantal code conventions gemaakt. Deze is te zien op de [💻 Code Conventions](https://github.com/DaanKorver/the-startup-scrollbook/wiki/%F0%9F%92%BB-Code-Conventies) pagina.

## ⚡ Performance
Als entry animatie voor het boek van Lord of the Rings hadden we bedacht dat we konden inzoomen op de poort van de mines of moria. Helaas kwamen hierbij wat performance issues bij kijken.

<img src="https://github.com/DaanKorver/the-startup-scrollbook/blob/main/docs/before-performance.gif" width=400/>

Dit zag er laggy uit en was totaal niet smooth! Hierdoor zijn wij gaan zoeken waaraan de issue lag. Wij dachten eerst dat het lag aan de library die we gebruikte (ScrollMagic), daarom besloten we om het in vanilla JavaScript na te gaan maken. Toen het af was, bleek het dat het helemaal niet uitmaakte of we nou een library gebruikte of niet. Uiteindelijk kwamen we bij de css property ```will-change: transform;``` terecht. Deze property was onze held in nood. Hierdoor is de performance drastisch verbeterd. https://developer.mozilla.org/en-US/docs/Web/CSS/will-change

<img src="https://github.com/DaanKorver/the-startup-scrollbook/blob/main/docs/after-performance.gif" width=400/>