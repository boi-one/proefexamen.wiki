Description;  
  
This document contains the technical designs for the features in our game.

---

#### Affliction & Tooling System
![Technical Design](https://github.com/user-attachments/assets/ccf58372-d2c7-4088-9c5b-b57a154d71d9)

#### Class Diagram:
```mermaid
flowchart TD
    A["class<b> Patient</b><br><br><b>Members:</b><br>- string Name<br>- Part[] Parts"] --> n1@{ label: "class<b> Part</b><br><br><b>Members:</b><br>- Affliction[] Afflictions<br><br><span style=\"--tw-scale-x:\"><b>Desc:<br></b></span>The base class for all parts, like teeth, gums, nose, etc<br style=\"--tw-scale-x:\"><span style=\"--tw-scale-x:\"><br><b>Functionality:</b><br>Initializes all afflictions on Awake, setting their amounts to 1f</span>" }
    n1 --> n2["class<b> Affliction</b><br><br><b>Members:</b><br>- AfflictionType Type<br>- float Amount<br>- UnityEvent OnAdded,OnRemoved<br><br><b>Desc:</b><br>The base class for all afflictions, such as bleeding, worms, whatever"] & n6["class<b> Tooth : Part</b><br><br><b>Members:</b><br>- MeshRenderer meshRenderer"]
    n2 --> n3["<b>-- AfflictionType --</b><br>dirt, blood, hole"]

    n1@{ shape: rect}
```