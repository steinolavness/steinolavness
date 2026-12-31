c# Hei, eg er Stein Olav 👋

Eg arbeider med informasjons- og teknologiarkitektur i prosessindustrien.

## Kva eg er oppteken av

- 🏭 Informasjonsstyring, enterprise architecture og data engineering
- ⚡ Anleggsinformasjon og prosessdata
- 🕸️ Semantiske modellar, anleggskontekst og kunnskapsgrafar
- 🤖 Industriell KI og KI-assistert utvikling

## Prosjekt

- 🎿 **[Rindabotn Rampage](https://github.com/steinolavness/rindabotn-rampage)** – «Sogndal på ski, utan brems». Eit ski-arkadespel i pikselstil med heile Sogndalsrunden frå Rindabotn til Blåfjellet og ned att, dialekt, rivalar og dagleg utfordring. Fungerer offline og er bygt og testa av KI ut frå eitt samla prompt. [▶️ Spel Rindabotn Rampage](https://steinolavness.github.io/rindabotn-rampage/)
- 🚀 **[Fjøraflyg](https://github.com/steinolavness/fjoraflyg)** – eit jetpack-spel gjennom Sogndal, bygt og testa av KI ut frå eitt samla prompt. [▶️ Spel Fjøraflyg](https://steinolavness.github.io/fjoraflyg/)
- 🧮 **[Mattesveip](https://github.com/steinolavness/matte)** – matematikktrening med sveip for 7.–10. trinn (LK20). Fungerer offline og lagrar framgangen berre på eininga. [▶️ Prøv Mattesveip](https://steinolavness.github.io/matte/)

## Slik utviklar eg med KI

Eg vil bruke KI til å byggje heile program, men eg vil ikkje stole på at noko fungerer fordi det «ser ut til å fungere». Difor går eit samla prompt føre seg i fleire kontrollsteg, og KI-en må dokumentere kva som faktisk er sjekka.

1. **Research før kode.** Stader, namn og dialektuttrykk blir kjeldebelagde i ein eigen tabell med lenke og sikkerheitsgrad (*sikker*, *truleg* eller *usikker*). Det som ikkje lèt seg kjeldebelegge, blir merkt usikkert og stilisert fritt, ikkje diktet opp som fakta.
2. **Arkitektur som kan testast.** Spelmotoren har ingen DOM, ingen tilfeldigheit og ingen klokke. Han køyrer med fast tidssteg og frø, så same frø gir same utfall. Det gjer at KI-en og eg kan køyre tusenvis av økter utan nettlesar.
3. **Fleire testnivå.**
   - *Einingstestar* for reglar, data, determinisme og lagring.
   - *Simulering med robotar* som kvar spelar mange hundre økter med ulike frø og ferdigheit. Dei sjekkar at alle strekk kan fullførast, at ingenting låser seg eller gir NaN, og at vanskegraden stig utan å bli umogleg.
   - *Ende-til-ende i ein ekte nettlesar* (Playwright, mobil-viewport og touch) med skjermbilete av kvart strekk og kvar overgang, i tillegg til offline-test av service worker.
4. **Testane finn feil, og ikkje berre KI-en.** I Rindabotn Rampage fanga simuleringane hinder som gjorde landingar umogelege og tidsgrenser som var for stramme. Ei kontroll av filstrukturen fanga ein `index.html` som peikte på ei fil som var slått saman. Alt vart retta og testa på nytt før levering.
5. **Ei ærleg sluttrapport.** KI-en må skrive kva som er kjeldebasert, kva som er tolka eller usikkert, og kva testar som faktisk køyrde, med tal. Det som ikkje er verifisert, står der òg.
6. **Eg eig resultatet.** Dialektlister og replikkar bør lesast av ein lokalkjend, og spela skal spelast av menneske, ikkje berre av robotar.

**Ærleg om avgrensingar:** robotar og automatiske testar viser at spelet *fungerer*, ikkje at det er *morosamt*. Ved publisering av Rindabotn Rampage var ytelse på ein ekte Android-telefon, lydkvalitet og menneskeleg speltest ikkje verifisert, og mutasjonstesting (å øydelegge reglar med vilje for å sjå om testane feilar) var ikkje gjort. Fjøraflyg vart testa med mutasjonar. Eg ville heller skrive det enn late som alt er kontrollert.

## Kontakt

[LinkedIn](https://www.linkedin.com/in/DITT-BRUKARNAMN/)
