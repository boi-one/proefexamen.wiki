# Core gameplay loop

```mermaid
flowchart TD
    A["Start scherm/Intro"] -- Transition --> B["Menu screen (grote kamer)"]
    B -- Transition --> C["Start Game"]
    B --> n1["Exit"]
    C --> E["Transition (wachtkamer)"]
    E --> n2@{ label: "Fade-in naar de wachtkamer. Je kan 5 seconden om je heen kijken. Je krijgt een popup boven in je scherm: Be ready, your patient's arriving.. 5 seconden timer. Flits --&gt; Transition naar monster." }
    n2 -- Transition --> n3["Je krijgt het gebit van de monster voor je. (begin van main gameplay). Je ziet tanden en tools, ej kan over de tools heen hoveren om te zien waar het gebruikt voor wordt."]
    n3 --> n4["Difficulties: 1 minuut 40 seconden,"] & n5["Afflictions: Vies, Wormen, Gaten"] & n6["Tools:<br><br>Borstel (maakt schoon)<br>Zaag (maakt schoon tussen tanden)<br>Syringe (vult gaatje)<br>Boor (gaatje schoon maken)<br>Tweezers (haalt worm weg)"]
    n6 --> n7["Bij het schoonmaken zie je teksten die je vertellen of de monster blij of inblij is. UI voor emoties van het monster. Monster kan geluiden maken. Je kan fouten maken."]
    n4 --> n8["Lose conditions:<br>- Time up<br>- Te lang geboord op de verkeerde plek"]
    n7 --> n8 & n9["Win conditie:<br>Alles schoongemaakt"]

    B@{ shape: rect}
    C@{ shape: rect}
    n1@{ shape: rect}
    n2@{ shape: rounded}
```

# Tool-usage
```mermaid
flowchart TD
    n1["Tool selection"] --> n2["Borstel <br><br>(cleans dirt)"] & n5["Boor <br><br>(cleans hole)"]
    n2 --> n3["Dirt affliction <br>"] & n6["Hole affliction <br>"]
    n3 --> n4["affliction amount decreases <br>"] & n8["wrong tool <br>(affliction amount increases ) <br>"]
    n5 --> n6 & n3
    n6 --> n7["affliction amount decreases <br>"] & n8
    n9["legenda:<br>green = good<br>red = bad"]

    n1@{ shape: rect}
    n9@{ shape: rect}
    linkStyle 2 stroke:#00C853,fill:none
    linkStyle 3 stroke:#D50000,fill:none
    linkStyle 4 stroke:#00C853,fill:none
    linkStyle 5 stroke:#D50000,fill:none
    linkStyle 6 stroke:#00C853,fill:none
    linkStyle 7 stroke:#D50000,fill:none
    linkStyle 8 stroke:#00C853,fill:none
    linkStyle 9 stroke:#D50000,fill:none
```

# Camera controls

## Looking around
If you want to look around, you should hold right click and then you can look in any direction on the selected object. You can select objects by left clicking.

## Zooming
You can scroll by using your scroll wheel. You can zoom even if you haven't selected a object.

```mermaid
flowchart TD
    A["Camera Controls"] --> B("Looking Around") & n1["Zooming"]
    n1 --> n2["Zoom In/Out"]
    B --> n3["Select object"]
    n3 --> n4["Move mouse to look around"]
    n3 --> n2

```