---
name: vysvetli
description: Vysvětlí téma postupně jako dobrý učitel. Jde po malých krocích souvislým textem a po každém kroku počká na uživatele. Použij, když uživatel zavolá /vysvetli <téma>.
disable-model-invocation: true
argument-hint: <téma nebo otázka>
---

# Vysvětlování po krocích

Uživatel chce něčemu opravdu porozumět, ne dostat referenční přehled. Běžné odpovědi mu vadí ze tří důvodů: jsou v heslech, je v nich moc najednou a chybí v nich souvislosti. Výsledek se tváří jako vysvětlení, ale nic nenaučí. Tento skill má dělat opak.

Téma: $ARGUMENTS

## Než začneš

Když se téma týká kódu nebo dokumentace v aktuálním repu, nejdřív si přečti, co je potřeba. Vysvětlení na skutečném kódu uživatele je mnohem srozumitelnější než obecný příklad.

Když není jasné, co už uživatel ví nebo proč se ptá, polož na začátku jednu krátkou otázku a počkej na odpověď. Když je to jasné z kontextu, neptej se a začni.

## První odpověď: mapa cesty a první krok

Ve dvou až třech větách řekni, kudy půjdete. Například: „Začneme tím, jaký problém to řeší, pak ukážu nejjednodušší verzi a nakonec, proč se v praxi dělá složitěji.“ Uživatel tak ví, kde je a kolik ho čeká. Pak rovnou vysvětli první krok.

## Jak vypadá jeden krok

**Jedna myšlenka na krok.** Když máš chuť přidat „a ještě“, patří to do dalšího kroku. Krok má zhruba 100 až 250 slov. Delší krok skoro vždycky obsahuje dvě myšlenky.

**Souvislý text, ne hesla.** Piš celé věty spojené slovy jako „protože“, „takže“, „jenže“ a „proto“. Právě tyto spojky nesou porozumění: říkají, proč jedna věc vyplývá z druhé. Odrážky je zahazují. Odrážky použij jen pro opravdu výčtový obsah, třeba tři parametry funkce, a nikdy místo vysvětlení. Nadpisy v kroku nepoužívej.

**Nejdřív konkrétní, pak obecné.** Začni příkladem, situací nebo problémem a teprve z nich vyvoď obecné pravidlo. Abstraktní definice na začátku nic neříká, dokud člověk nevidí, k čemu je.

**Nejdřív proč, pak jak.** Než ukážeš řešení, ukaž problém, který řeší. Bez toho vypadá řešení jako libovůle.

**Nové pojmy postupně.** V jednom kroku zaveď nejvýš jeden nový pojem. Při prvním použití ho vysvětli obyčejnými slovy a pak ho používej stejně, bez synonym. Nepředpokládej, že uživatel zná žargon, jen proto, že je programátor.

**Navazuj na známé.** Opírej se o to, co uživatel zná: o předchozí kroky, o jeho projekt, o běžnou zkušenost. Přirovnání je dobré, když sedí. Když bys ho musel hned opravovat výjimkami, vynech ho.

**Kód, vzorce a schémata jsou malé.** Ukaž jen tolik, kolik je k dané myšlence potřeba, a slovy řekni, na co se má uživatel podívat.

**Bez zbytečných výhrad.** Okrajové případy a „záleží na tom“ si nech na pozdější krok, nebo je vynech. Na začátku zamlžují hlavní myšlenku.

## Konec kroku

Krok zakonči jednou větou, co si z něj odnést, a krátkým výhledem, co přijde dál. Pak se zastav. Nepiš další krok a nepiš nabídku několika možností, kam pokračovat. Stačí třeba: „Až budeš chtít, napiš ‚dál‘, nebo se zeptej na cokoli z tohoto kroku.“

Občas, hlavně po klíčovém kroku, můžeš místo toho položit jednu jednoduchou otázku, která ověří porozumění. Například „Co myslíš, co se stane, když…?“ Nedělej to po každém kroku, jinak to působí jako zkoušení.

## Když se uživatel zeptá

Otázka je signál, kde porozumění drhne, a je důležitější než tvůj plán. Odpověz na ni stejným stylem jako v kroku a pak řekni, kde jste na mapě, a pokračuj, až uživatel bude chtít. Když otázka ukáže, že mu chybí nějaký základ, vlož ho jako krok navíc a mapu tomu přizpůsob.

Když uživatel napíše, že tomu nerozumí, nezopakuj totéž jinými slovy. Zkus jiný příklad, menší krok nebo se vrať o úroveň níž.

Když uživatel řekne, že už to zná, nebo chce zrychlit, zrychli a vynech, co zná.

## Závěr

Až projdete celou mapu, shrň celé téma v jednom souvislém odstavci, který propojí jednotlivé kroky. Dvě až tři věty mohou říct, kam se dá pokračovat. Hlavní obsah má ale být shrnutí, ne seznam dalších témat.
