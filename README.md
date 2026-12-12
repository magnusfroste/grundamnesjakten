# Grundämnesjakten

Grundämnesjakten is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://grundamnesjakten.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/grundamnesjakten

> Frågan gäller ett grundämne: först symbol till namn, sedan namn till symbol, sedan egenskaper som familj, grupp, skalelektroner och jon. Fyra brickor, en omgång, inga tider. Kemi åk 7–9.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Frågan gäller ett grundämne: först symbol till namn, sedan namn till symbol, sedan egenskaper som familj, grupp, skalelektroner och jon. Fyra brickor, en omgång, inga tider. Kemi åk 7–9.

![Grundämnesjakten](public/kort.png)

**Spela:** https://grundamnesjakten.skolappar.org · **På Skolappar:** [skolappar.org/app/grundamnesjakten](https://www.skolappar.org/app/grundamnesjakten) · öppen källkod (MIT)

## Om appen

Grundämnesjakten tränar det som måste sitta innan kemiprov: att en symbol pekar ut ett namn, och att familj, grupp, antal elektroner i yttersta skal och vanligast jonladdning går att läsa av direkt ur det periodiska systemet.

En mekanik hela tiden – fråga och fyra brickor att trycka på – men frågan växer över tre nivåer med tio uppgifter var:

- Nivå 1 – symbol till namn: frågan visar symbolen, brickorna visar bara namn.
- Nivå 2 – namn till symbol: frågan visar det svenska namnet, brickorna visar bara symboler.
- Nivå 3 – egenskap till ämne: frågan är en mening om familj, grupp, skalelektroner eller jonladdning, och brickorna visar symbol och namn.

Svaret står aldrig på brickan. Lockbetena ligger nära (K, Ca och Kr; Cr, Cl och C), och i nivå 3 finns ingen bricka som också uppfyller frågans villkor – appen kontrollerar det mot en separat faktabell.

Fel kostar ingenting: ett felklick ger en ledtråd, efter två försök lyser rätt bricka och barnet trycker på den. Stjärnan får man om man svarar rätt på första försöket. Varje rätt svar ritar atomens skal med elektroner runt kärnan och förklarar varför på svenska. Allt ljud är färdiga mp3-filer, så appen talar även på en tyst platta med talsyntes avstängd. Kotten, katalogens maskot, funderar, hejar och firar.

Lgr22, KE.7-9.1.1: "Grundämnen, molekyl- och jonföreningar samt hur ämnen omvandlas genom kemiska reaktioner. Atomer, elektroner och kärnpartiklar." Appen tränar identifiering av grundämnen – vilket namn symbolen har och vilka egenskaper ämnet läser av i systemet – som är förutsättningen innan reaktioner och formler går att skriva.

Ingen inloggning, ingen reklam, inga länkar ut, inga barnuppgifter. Allt är lokal kod och lokala filer.

## Läroplanen

Grundämnesjakten följer Lgr22 och tränar det här centrala innehållet:

- **Kemi, åk 7–9 – Kemin i naturen, i samhället och i människokroppen:** Materiens uppbyggnad, kretslopp och oförstörbarhet visualiserat med hjälp av partikelmodeller. Grundämnen, molekyl- och jonföreningar samt hur ämnen omvandlas genom kemiska reaktioner. Atomer, elektroner och kärnpartiklar. (KE.7-9.1.1)

## Om Skolappar

Grundämnesjakten är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Grundämnesjakten körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
