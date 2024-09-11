# LaboReeks Git
## Labo 1

In dit eerste labo zorgen we ervoor dat alles wat we nodig hebben om aan de slag te gaan met git ook effectief aanwezig is!
Samen hiermee controleren we ook meteen je instellingen en gaan we aan de slag met de basis git commando's (lokaal).

### Hoe werken de labo's?
Elk labo heeft een aantal uit te voeren stappen.
Deze stappen zullen steeds in een takenlijst te volgen zijn.

Volg alle stappen **exact** en **in volgorde**: het overslaan van een of meerdere stappen,
evenals het incorrect uitvoeren, kan er toe leiden dat je de rest van het labo niet langer succesvol kan afronden.
Bovendien kan dit je antwoorden op de aanvullende toets (zie verder) beïnvloeden zodat deze niet correct zijn.

#### Aanvullende toets op Leho
Na het afwerken van een labo heb je steeds op Leho een aanvullende toets met betrekking tot het labo en de leerstof gekoppeld aan het labo.
Je mag de aanvullende toets steeds afleggen gebruik makend van alle bronnen (cursusmateriaal, labo, online bronnen, ...).
**Belangrijk:** je kan de toets **NIET** naar behoren invullen zonder eerst het labo te maken!

---

### Deel 1: Installatie en configuratie van git
Indien je sommige van onderstaande stappen reeds had uitgevoerd voor je van start ging met het labo, kan je deze hier gewoon overslaan.

- [ ] Ga naar de [website van git](https://git-scm.com/) en download de laatste versie. _(De meest geschikte voor jouw OS)_
- [ ] Volg de stappen onder *Git Installatie* in de cursus over Git en installeer Git op jouw computer. Deze instructies kan je terugvinden op Leho.
- [ ] Na de Git installatie controleer je je gebruikersinstellingen, gebruik hiervoor de volgende commando's:
```git
git config --global user.name
git config --global user.email
```
- [ ] Indien je gebruikersinstellingen niet gekend zijn of verkeerd zijn, maak dan de nodige aanpassingen. Hiervoor kan je gebruik maken van volgende commando's:
```git
git config --global user.name "Jouw Naam"
git config --global user.email "voornaam.familienaam@student.howest.be"
```

---
### Deel 2: Van start met git!

- [ ] Open de Git Bash Console op de locatie waar je aan de slag zal gaan voor dit labo.
>**Tip!** Indien deze optie niet beschikbaar is, dan heb je een stap in de aanbevolen installatie overgeslaan. Herneem deze dan eerst even!

- [ ] Gebruik het gepaste git commando om een nieuwe folder aan te maken **mét** git version control. Deze folder krijgt de naam **labo1**.
>**Tip!** Het git commando dat je nodig hebt, helpt je om een nieuwe git repository te *initialiseren* gelijktijdig bij het aanmaken van een nieuwe folder.
We zijn op zoek naar één enkel commando.

- [ ] Ga vervolgens via de Console naar de nieuw aangemaakte folder.
>**Tip!** Het commando dat je hiervoor nodig hebt, is **geen** git commando.

- [ ] Maak via een passend console commando een nieuw bestand aan met de naam **labo1.md**
>**Tip!** Het commando dat je hiervoor nodig hebt, is **geen** git commando.

- [ ] Voer een gepast git commando uit om na te gaan dat git de nieuw toegevoegde file meteen detecteert in je *working directory*.

- [ ] Gebruik een passend git commando om het nieuwe bestand **labo1.md** toe te voegen aan de *staging area*.

- [ ] Controleer met het juiste git commando of het bestand **labo1.md** zich nu effectief in de *staging area* bevindt.
>**Tip!** Blijf proberen tot je kan bevestigen dat de wijziging correct in de *staging area* werd opgenomen, ga pas daarna verder met de volgende stappen.

- [ ] Zorg er nu voor dat het nieuwe bestand **labo1.md** dat klaar staat in de *staging area* definitief wordt opgenomen in het versiebeheer van git (d.w.z. in de repo). Gebruik hiervoor het juiste git commando.

- [ ] Verifieer met het juiste git commando dat het bestand **labo1.md** in de vorige stap effectief werd opgenomen in de git repo, m.a.w. dat er een nieuwe "snapshot" in de versiegeschiedenis is bijgekomen die deze wijziging bevat.
>**Tip!** Herneem vorige stappen tot je kan bevestigen dat ze gelukt zijn.

- [ ] Open het bestand **labo1.md** met een teksteditor naar keuze (bv. Visual Studio Code). Vul je naam erin in op de eerste regel. Sla je aanpassingen op.

- [ ] Gebruik de juiste git commando's om de wijziging aan **labo1.md** op te nemen in de geschiedenis van je git repository.
>**Tip!** Je hebt meerdere commando's nodig en hebt deze allemaal al eens eerder gebruikt tijdens dit labo.
