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

# Camera controls
