# Densitetslabbet

Densitetslabbet is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://densitetslabbet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/densitetslabbet

> Räkna ut densiteten – och se om föremålet flyter eller sjunker. Fysik åk 7–9.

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

Räkna ut densiteten – och se om föremålet flyter eller sjunker. Fysik åk 7–9.

![Densitetslabbet](public/kort.png)

**Spela:** https://densitetslabbet.skolappar.org · **På Skolappar:** [skolappar.org/app/densitetslabbet](https://www.skolappar.org/app/densitetslabbet) · öppen källkod (MIT)

## Om appen

Densitetslabbet tränar sambandet mellan massa, volym och densitet. Ett föremål ritas i en vattenlåda och uppgiften ger två av tre storheter – eleven räknar ut den tredje.

Tre nivåer, fem uppgifter i varje:
• Nivå 1 – massa och volym är givna och eleven ställer in densiteten på ratten (densitet = massa / volym).
• Nivå 2 – densiteten och massan är givna och eleven ställer in volymen (volym = massa / densitet).
• Nivå 3 – massa och volym är givna och eleven avgör om föremålet flyter eller sjunker i vatten.

Föremålet rör sig i vattnet medan eleven ställer in värdet: ett föremål med densitet under vattnets 1 kilogram per liter flyter med andelen nedsänkt, ett med högre densitet sjunker till botten. På så vis syns sambandet och står inte bara.

Rätt svar ger en stjärna (om det kom på första försöket) och en förklaring som visar hela räkningen och vad densiteten betyder för flyter/sjunker. Fel svar kostar ingen stjärna: appen förklarar först, och efter två försök visar den rätt svar.

Appen lär: densitet = massa / volym, hur man räknar ut den åt båda hållen, och att ett föremål flyter i vatten om dess densitet är lägre än vattnets (1 kg/liter, det vill säga 1 000 kg/m³) och sjunker om den är högre.

Allt ritas i kod och allt ljud är inspelat (svensk röst, mp3) – appen fungerar också med ljudet avstängt, för frågan står också som text. Ingen inloggning, ingen reklam, inga länkar ut. Källor: Skolverket Lgr22, centralt innehåll fysik åk 7–9 (FY.7-9.1.2).

## Läroplanen

Densitetslabbet följer Lgr22 och tränar det här centrala innehållet:

- **Fysik, åk 7–9 – Fysiken i naturen och samhället:** Partikelmodell av materiens egenskaper samt fasövergångar, tryck, volym, densitet och temperatur. (FY.7-9.1.2)

## Om Skolappar

Densitetslabbet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Densitetslabbet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
