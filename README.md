# Religionsresan

Religionsresan is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://religionsresan.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/religionsresan

> Sortera, jämför och besök: kristendom, judendom, islam, hinduism, buddhism och sekulära livsåskådningar – symboler, högtider, gudshus och riktningar.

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

Sortera, jämför och besök: kristendom, judendom, islam, hinduism, buddhism och sekulära livsåskådningar – symboler, högtider, gudshus och riktningar.

![Religionsresan](https://www.skolappar.org/images/ad9e9b2a8c4b9dc345766f5e5a4de62a.png)

**Spela:** https://religionsresan.skolappar.org · **På Skolappar:** [skolappar.org/app/religionsresan](https://www.skolappar.org/app/religionsresan) · öppen källkod (MIT)

## Om appen

Religionsresan tar eleven genom fem världsreligioner och sekulära livsåskådningar som humanism och ateism. Eleven drar symboler, skrifter och begrepp till rätt tradition, jämför två religioner (bara den ena, den andra eller båda) och placerar högtider i kalendern – och upptäcker varför ramadan flyttar runt genom året. I Besöket går man in i en synagoga, moské, kyrka, mandir eller ett buddhistiskt tempel och hittar föremålen, med råd om vad man tänker på som besökare. Riktningar visar variationen inom traditionerna, och ett slutquiz blandar allt; efter varje fel kommer en förklaring.

Lgr22: RE.7-9.1.2, RE.7-9.1.3, RE.7-9.1.4, RE.7-9.1.6. Gratis, utan konto och utan reklam.

## Läroplanen

Religionsresan följer Lgr22 och tränar det här centrala innehållet:

- **Religionskunskap, åk 7–9 – Religioner och andra livsåskådningar:** Centrala tankegångar inom kristendom, islam, judendom, hinduism och buddhism. (RE.7-9.1.2)
- **Religionskunskap, åk 7–9 – Religioner och andra livsåskådningar:** Likheter och skillnader i religiösa tolkningar och praktiker mellan och inom olika religioner. Huvudinriktningar inom kristendom och andra religioner. (RE.7-9.1.3)
- **Religionskunskap, åk 7–9 – Religioner och andra livsåskådningar:** Tolkning av och samtal om religiös och livsåskådningsmässig symbolik och mening i Bibeln och andra religiösa urkunder, samt i ritualer och estetiska uttryck. (RE.7-9.1.4)
- **Religionskunskap, åk 7–9 – Religioner och andra livsåskådningar:** Orientering om sekulära livsåskådningar och livshållningar, till exempel humanism och ateism. (RE.7-9.1.6)

## Om Skolappar

Religionsresan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Religionsresan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Stationerna

1. **Sortera** – dra symboler, skrifter, högtider och begrepp till rätt tradition (sex lådor, inklusive sekulärt). 8 kort ur en bank på 47.
2. **Jämför** – två traditioner: gäller påståendet den ena, den andra eller båda? 6 påståenden ur 24.
3. **Högtidskalendern** – dra högtiden till en månad då den firas, eller till ”Flyttar runt genom året” (islams månkalender). 7 högtider ur 19.
4. **Besöket** – två gudshus av fem (synagoga, moské, kyrka, mandir, buddhistiskt tempel): hitta föremålen i rummet. 8 uppgifter.
5. **Riktningar** – para ihop riktningar (katolsk, sunni, reformjudendom, theravada, vishnuism, humanism …) med det som kännetecknar dem. 8 ur 16.
6. **Slutquiz** – 8 frågor ur 28, med förklaring efter varje svar.

Efter ett fel visas alltid en förklaring. Varje omgång slutar med ett resultat och stjärnor som sparas på enheten.

## Filerna

- `app.js` – innehållet och stationerna. `core.js` – Skolappars motor (stationer, stjärnor, ljud, resultat), oförändrad.
- `index.html`, `style.css`, `icon.svg`, `manifest.webmanifest`.

Ren HTML, CSS och JavaScript utan byggsteg. Inga externa anrop utom Skolappars kodsnutt `kotten.js`.
Symbolerna och gudshusen är ritade i koden som SVG.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
