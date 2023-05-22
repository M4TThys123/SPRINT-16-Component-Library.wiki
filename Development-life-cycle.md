# Development life cycle

# 👀 Analyseren:

Als eerste ben ik begonnen met het analyseren van de opdracht. Dit heb ik gedaan door de `[INSTRUCTIONS.md](http://INSTRUCTIONS.md)` van de Component-Library leertaak en de Component-Building-Block deeltaak goed door te lezen. 

Daarnaast heb ik gekeken naar de gedrdgscriterea die ik moet bewijzen deze sprint. Op basis van deze kennis heb ik een `To-Do:` lijst gemaakt.

## To do:

- [x]  je een component library hebt gemaakt.
- [x]  je hebt gewerkt volgens de verschillende fases van de development-lifecycle
- [x]  je hebt je werk gedocumenteerd in de Readme en Wiki (user story, ontwerpbeslissingen, schetsen en code voorbeelden)
- [x]  de website op Github staat en een live url heeft
[Link](https://vercel.com/m4tthys123/sprint-16-component-library)

# 🎨 Ontwerpen:

Voor de Component Library heb ik weinig tijd besteed aan de ontwerpfase, daarvoor wil ik je verwijzen naar de component building block leer taak.

Dit is het design voor de website die ik ga bouwen.

![Untitled](https://github.com/M4TThys123/SPRINT-16-Component-Library/assets/70703948/3e8ef905-9635-4cdb-91e9-8956b3a89071)

## Breakdown chart met `components`, `props` & `variabels`

Het doel van deze breakdown chart, om de componenten, props en variabelen visueel weer te geven om een keuze te maken welke componenten ik ga gebruiken voor mijn home pagina.
![Untitled 1](https://github.com/M4TThys123/SPRINT-16-Component-Library/assets/70703948/937b17d3-e119-4976-8501-ec9c4b4029b7)


# 🔨 Bouwen:

## Installeren van `CMD Midterm component library`

```bash
npm install cmd-midterm-components
```
<img width="282" alt="Screenshot_2023-05-12_at_10 21 40" src="https://github.com/M4TThys123/SPRINT-16-Component-Library/assets/70703948/02e84d14-462f-4520-b61d-741ce7ea9f1e">

## Importeren van de `Component library`

Na het installeren liep ik dat ik de `node_modules` folder niet kon vinden. Dat kwam omdat ik er vanuit ging dat ik niet in de juiste map zat bij het importeren, en ik `../` of `../../` moest toeveogen aan het importeer pad. Dat is beide niet nodig.

```bash
import CmdMidtermComponents from "cmd-midterm-components"
```

Na het testen van kwam ik er achter dat niet alle componenten werkte. Dit zijn de componenten die ik kan importeren zonder foutmeldingen van de `cmd-midterm-components`.

```jsx
// Importeren van de NPM components
   import {
       Carousel,
       ChapterContent,
       Footer,
       Header,
       MainHero,
       StandardSection,
       TitleTextAsset
   } from "cmd-midterm-components";
```

Daarnaast waren er een aantal componenten die niet werkte vanuit `node_mudules/cmd-midterm-components`. Hiervan heb ik de code gekopieerd en aparte componenten aangemaakt.

```jsx
import HamburgerComponent from '../../components/HamburgerComponent.svelte'
import ChapterTitle from "../../components/ChapterTitle.svelte";
import ChapterText from "../../components/ChapterText.svelte";
import NavLink from "../../components/NavLink.svelte";
```

Veel van de componenten gaven de waarde `undefined` omdat je prop moet mee geven aan de componenten.  Ik ben begonnen door het het doorlezen van de `typescript` en `svelte` files, hierin kan je terug vinden wat voor props je kan mee geven.

## Definiëren van `props`

```jsx
// <Header />
let title = 'CMD Midterm';
let isYellow = false;

// <MainHero />
let title = 'Main Hero Title';
let image = 'images/detail-hero-image.jpg';
let imageAlt = 'Alt text for image';
let hasButtons = true;

// <ChapterTitle />
let number = 1.2
let title = '1.0 Beoogde leerresultaten';

// <NavLink />
let link = "link"
let text = 'Main Hero Text';

// <StandardSection />
let sections = [
    {
        title: 'Section 1',
        links: [
            { text: 'Link 1', href: '/link1' },
            { text: 'Link 2', href: '/link2' },
        ],
    },
    {
        title: 'Section 2',
        links: [
            { text: 'Link 3', href: '/link3' },
            { text: 'Link 4', href: '/link4' },
        ],
    },
];

// <TitleTextAsset />
let title = 'TitleTextAsset titel'
let text = 'TitleTextAsset text'
let src = 'images/detail-hero-image.jpg';
let altText = 'Alt text for image';
let imageLeft = true;
```

Zoals je kunt zien hier boven worden de props `title` en `text` meerdere keren gebruikt, dat maakt het lastig om de componenten samen te gebruiken, aangezien je niet 2x de zelfde variabele kunt gebruiken.

Ik had wel een fix gevonden online, maar die werkt voor mij helaas niet. Daarom ga ik er omheen bouwen. Ik heb de component toch niet allemaal in 1 file nodig en anders zet ik ze in een sub component.

## Meegeven van `props`

```html
<div>
    <Header {title} {isYellow} >
        <HamburgerComponent></HamburgerComponent>
    </Header>

    <MainHero
            {title}
            {text}
            {image}
            {imageAlt}
            {hasButtons}>
    </MainHero>

    <Carousel></Carousel>
    <ChapterContent></ChapterContent>
    <ChapterTitle {number} {title}></ChapterTitle>
    <ChapterText></ChapterText>
    <NavLink {link} {text}></NavLink>

    <StandardSection {sections}></StandardSection>

    <TitleTextAsset
            title={title}
            text={text}
            src={src}
            altText={altText}
            imageLeft={imageLeft}></TitleTextAsset>

    <Footer ></Footer>
</div>
```

Op basis van mijn breakdown chart heb ik ervoor gekozen om gebruik te maken van de `<Header>`, `<HamburgerComponent>`, `<MainHero>`, `<Carousel>`, `<StandardSection>` & `<Footer>` voor de **Home Pagina.**

Voor de API content pagina ga ik alleen de `<Footer>` en mogelijk de `<StandardSection>` toevoegen aangezien er een geen groot verschil zit tussen mijn data model en dat van de andere studenten, daarnaast heb ik de chapter title en text al in mijn pagina’s verwerkt.

# ⚙️ Integreren:

Ik heb deze repo live gezet op vercel. 
Live versie:
[https://sprint-16-component-library.vercel.app/](https://sprint-16-component-library.vercel.app/)

<img width="927" alt="Screenshot_2023-05-20_at_17 34 38" src="https://github.com/M4TThys123/SPRINT-16-Component-Library/assets/70703948/ca197ffb-3317-48e2-8b1f-fb4c8d3b4943">

# ✨Test fase:

Feedback Teamgenoten:

In eerste instantie leek het mij een goed idee om alle components te testen. Ik heb alle componenten geimporteerd

<img width="512" alt="Screenshot_2023-05-20_at_16 02 56" src="https://github.com/M4TThys123/SPRINT-16-Component-Library/assets/70703948/ac316928-ecce-4f9f-a056-688bf4ebe0ac">


## **Browser compatibiliteit test**:

Ik heb mijn component library in verschillende browsers getest om ervoor te zorgen dat de componenten goed werken en er consistent uit zien in verschillende browsers.
![Screenshot_2023-05-20_at_17 37 47](https://github.com/M4TThys123/SPRINT-16-Component-Library/assets/70703948/461a0a98-2d32-49a6-a5ba-db4d89f7d3b7)

![Screenshot_2023-05-20_at_17 38 50](https://github.com/M4TThys123/SPRINT-16-Component-Library/assets/70703948/826a5a04-7ebc-45ed-8d37-85889d7031d2)

Het enige verschil dat je visueel kunt zine is dat de **`TitleTextAsset titel`** anders is vormgegeven op de linker browser (safari), de text is een stuk kleiner dan op de andere 2 browsers.

### Vercel **build test**:

![Screenshot_2023-05-20_at_17 38 09](https://github.com/M4TThys123/SPRINT-16-Component-Library/assets/70703948/e8a3e1b0-ec59-46ea-acf4-19ae265b7429)

De `vercel` builds zijn identiek aan die van de `[localhost](http://localhost)` op het inladen van de header image na.