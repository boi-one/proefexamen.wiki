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

# /// **[CameraControl](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/CameraControl.cs "script") Script** \\\\\

## **1. Overview**
The [`CameraControl`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/CameraControl.cs "script") script is a Unity C# script designed to control the camera's movement, rotation, and zooming behavior. It allows the camera to pivot around a specified point, zoom in and out, and rotate based on user input (mouse movements and scroll wheel).

---

## **2. Key Components**

### **2.1 Variables**
- **`pivotPoint` (Transform)**:  
  - The point around which the camera rotates and pivots.
  - Static, meaning it can be accessed and modified globally.

- **`previousPivotPoint` (Transform)**:  
  - Stores the previous pivot point for reference or restoration.

- **`pitch` (float)**:  
  - The vertical rotation angle of the camera (up and down).

- **`yaw` (float)**:  
  - The horizontal rotation angle of the camera (left and right).

- **`zoomAmount` (float)**:  
  - The amount by which the camera zooms in or out when the mouse scroll wheel is used.

- **`zoom` (float)**:  
  - A clamped value representing the current zoom level of the camera.
  - Restricted between `1f` and `10f` to prevent excessive zooming.

---

### **2.2 Methods**
- **`Update()`**:  
  - Called once per frame.
  - Handles continuous updates for zooming and camera pivoting.

- **`Zoom()`**:  
  - Adjusts the camera's zoom level based on mouse scroll wheel input.
  - Increases or decreases the `zoom` value by `zoomAmount`.

- **`CameraPivot()`**:  
  - Manages the camera's rotation and position relative to the `pivotPoint`.
  - Resets the camera's rotation when a new pivot point is set.
  - Rotates the camera based on mouse movement while the right mouse button is held down.

---

## **3. Functionality**

### **3.1 Camera Zoom**
- The camera zooms in and out based on the mouse scroll wheel input.
- The `zoom` value is clamped between `1f` and `10f` to ensure the camera doesn't zoom too far in or out.
- The camera's position is updated relative to the `pivotPoint` using the formula:  
  ```csharp
  transform.position = pivotPoint.position - pivotPoint.forward * zoom;


### **3.2 Camera Rotation**
- The camera rotates around the `pivotPoint` when the right mouse button is held down.
- The `pitch` and `yaw` values are updated based on the mouse's delta movement (`Input.mousePositionDelta`).
- The `pitch` value is clamped between `-90` and `90` to prevent the camera from flipping upside down.
- The `pivotPoint`'s rotation is updated using `Quaternion.Euler`.

#### **Avoiding Gimbal Lock**
- **Gimbal Lock** is a phenomenon that occurs when two rotational axes align, causing a loss of one degree of freedom and making it impossible to rotate the object in one direction.
- To avoid gimbal lock, the script uses `Quaternion.Euler` to apply rotations. Quaternions are a mathematical representation of rotations that do not suffer from gimbal lock, unlike Euler angles.
- By converting the `pitch` and `yaw` values into a quaternion using `Quaternion.Euler`, the script ensures smooth and consistent camera rotation without the risk of gimbal lock.

### **3.3 Pivot Point Management**
- When a new `pivotPoint` is set, the camera's rotation is reset to zero.
- If no `pivotPoint` is set, the camera's rotation is also reset to zero.

---

## **4. Input Handling**
- **Left Mouse Button (`Input.GetMouseButtonDown(0)`)**:
  - Resets the camera's rotation and the `pivotPoint`'s rotation to zero.

- **Right Mouse Button (`Input.GetMouseButton(1)`)**:
  - Enables camera rotation based on mouse movement.

- **Mouse Scroll Wheel (`Input.mouseScrollDelta`)**:
  - Adjusts the camera's zoom level.

---

## **5. Potential Improvements**
1. **Smooth Transitions**:
   - Add smoothing (e.g., `Lerp` or `SmoothDamp`) for camera rotation and zooming to avoid abrupt movements.

2. **Input Customization**:
   - Allow users to customize input keys and mouse buttons via Unity's Input Manager or a custom settings menu.

3. **Pivot Point Transition**:
   - Add a smooth transition when switching between `pivotPoint`s.

4. **Zoom Limits Customization**:
   - Make the zoom limits (`1f` and `10f`) configurable via the Unity Inspector.

5. **Camera Collision Detection**:
   - Implement collision detection to prevent the camera from clipping through objects when zooming in.

6. **Reset Functionality**:
   - Add a method to reset the camera to its default position, rotation, and zoom level.

---

## **6. Example Usage**
1. Attach the [`CameraControl`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/CameraControl.cs "script") script to a camera GameObject in the scene.
2. Assign a `pivotPoint` (e.g., an empty GameObject) in the Unity Inspector.
3. Use the mouse scroll wheel to zoom in and out.
4. Hold the right mouse button and move the mouse to rotate the camera around the `pivotPoint`.
5. Click the left mouse button to reset the camera's rotation.

---

## **7. Code Structure**
```csharp
using System;
using UnityEngine;

public class CameraControl : Interaction
{
    #region Variables

    public static Transform pivotPoint;
    public Transform previousPivotPoint;

    float pitch = 0;
    float yaw = 0;

    [SerializeField]
    float zoomAmount;
    float zoom
    {
        get => _positionValue;
        set
        {
            value = Mathf.Clamp(value, 1f, 10f);
            _positionValue = value;
        }
    } float _positionValue;

    #endregion

    void Update()
    {
        Zoom();
        CameraPivot();
    }

    void Zoom() => zoom += Input.mouseScrollDelta.y != 0
            ? Input.mouseScrollDelta.y > 0
                ? -zoomAmount
                : zoomAmount
            : 0;

    void CameraPivot()
    {
        if (pivotPoint && Input.GetMouseButtonDown(0))
        {
            pivotPoint.eulerAngles = new(0, 0, 0);
            pitch = 0;
            yaw = 0;
            transform.eulerAngles = new(0, 0, 0);
        }
        if (!pivotPoint)
            transform.eulerAngles = new(0, 0, 0);

        transform.parent = pivotPoint;
        transform.position = pivotPoint ? pivotPoint.position - pivotPoint.forward * zoom : new Vector3(0, 0, -1) * zoom;
        if (Input.GetMouseButton(1) && transform.parent)
        {
            pitch = Mathf.Clamp(pitch, -90, 90);
            pitch += -Input.mousePositionDelta.y;
            yaw += Input.mousePositionDelta.x;
            pivotPoint.rotation = Quaternion.Euler(pitch, yaw, transform.rotation.z);
        }
    }
}
```

## **8. Conclusion**
The [`CameraControl`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/CameraControl.cs "script") script provides a flexible and intuitive way to control a camera in a 3D environment. With improvements such as smooth transitions and input customization, it can be adapted for various use cases, including games, simulations, and interactive applications.

# /// **[ScoreSystem](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/ScoreSystem.cs "script") Script** \\\\\

## **1. Overview**
The [`ScoreSystem`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/ScoreSystem.cs "script") script is a Unity C# script designed to manage scoring, progress tracking, and game state transitions (e.g., winning or losing) in a game. It uses a singleton pattern (`SingletonMonobehaviour`) to ensure only one instance exists in the scene. The script tracks player progress, updates a timer, and triggers events based on game conditions (e.g., time running out or completing objectives).

---

## **2. Key Components**

### **2.1 Variables**
- **`reference` (Transition)**:
  - A reference to a `Transition` object used for scene transitions.

- **`Angry` (UnityEvent)**:
  - An event triggered when the player makes a mistake (e.g., incorrect action).

- **`Win` (UnityEvent)**:
  - An event triggered when the player completes all objectives.

- **`NoTimeLeft` (UnityEvent)**:
  - An event triggered when the timer runs out.

- **`invokeNoTimeLeft` (Func<string>)**:
  - A delegate that handles the logic for when the timer runs out. It starts a transition, invokes the `NoTimeLeft` event, and disables the script.

- **`difficultyMultiplier` (int)**:
  - A multiplier that adjusts the difficulty by affecting the timer's speed.

- **`scoreTimer` (float)**:
  - A timer that counts down based on `difficultyMultiplier`. When it reaches 0, the player loses.

- **`progress` (float)**:
  - Tracks the player's progress as a percentage of completed objectives.

- **`popUpImage` (Image)**:
  - An image displayed when the player makes a mistake (e.g., an "Angry" icon).

- **`scoreText` (Text)**:
  - A UI text element that displays the remaining time.

- **`progressBar` (Slider)**:
  - A UI slider that visually represents the player's progress.

- **`maximumAmountDirt` (List<Affliction>)**:
  - A list of afflictions (e.g., dirt) that the player must resolve to win the game.

---

### **2.2 Methods**
- **`Awake()`**:
  - Initializes references to `Transition`, `popUpImage`, and other components.
  - Sets up event listeners for `Angry`, `Win`, and `NoTimeLeft`.
  - Populates the `maximumAmountDirt` list with afflictions from the `Patient` object.

- **`Update()`**:
  - Calls `ScoreManager()` every frame to update the timer and progress.

- **`TimerCoroutine(float time)`**:
  - A coroutine that reduces the timer by 5 seconds and displays the `popUpImage` for a specified duration.

- **`ScoreManager()`**:
  - Updates the player's progress and timer.
  - Displays the remaining time in the `scoreText` UI element.
  - Updates the `progressBar` slider.
  - Triggers the `Win` event if all objectives are completed or the `NoTimeLeft` event if the timer runs out.

---

## **3. Functionality**

### **3.1 Timer and Difficulty**
- The `scoreTimer` counts down based on `Time.deltaTime` and is affected by the `difficultyMultiplier`.
- When the timer reaches 0, the `invokeNoTimeLeft` delegate is called, triggering a transition to the "Lose" scene.

### **3.2 Progress Tracking**
- The player's progress is calculated as the percentage of resolved afflictions (`maximumAmountDirt`).
- The `progressBar` slider is updated to reflect this progress.

### **3.3 Event Handling**
- **`Angry` Event**:
  - Triggered when the player makes a mistake.
  - Reduces the timer by 5 seconds and displays the `popUpImage` for 1 second.

- **`Win` Event**:
  - Triggered when all afflictions are resolved.
  - Starts a transition to the "Win" scene.

- **`NoTimeLeft` Event**:
  - Triggered when the timer runs out.
  - Starts a transition to the "Lose" scene.

---

## **4. Input Handling**
- The script does not directly handle player input. Instead, it reacts to events triggered by other scripts (e.g., when the player resolves an affliction or makes a mistake).

---

## **5. Potential Improvements**
1. **Dynamic Difficulty Adjustment**:
   - Allow the `difficultyMultiplier` to change dynamically based on player performance.

2. **Customizable Timer Penalties**:
   - Make the timer penalty for mistakes (e.g., 5 seconds) configurable via the Unity Inspector.

3. **Progress-Based Feedback**:
   - Add visual or audio feedback when the player makes progress (e.g., resolving an affliction).

4. **Multiple Endings**:
   - Add more conditions for winning or losing (e.g., partial success if the player resolves some but not all afflictions).

5. **Localization**:
   - Support multiple languages for the `scoreText` UI element.

---

## **6. Example Usage**
1. Attach the [`ScoreSystem`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/ScoreSystem.cs "script") script to a GameObject in the scene.
2. Assign references to the `Transition`, `popUpImage`, `scoreText`, and `progressBar` in the Unity Inspector.
3. Trigger the `Angry` event when the player makes a mistake.
4. Update the `maximumAmountDirt` list dynamically as afflictions are resolved.
5. The script will automatically handle progress tracking, timer updates, and scene transitions.

---

## **7. Code Structure**
```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
using UnityEngine;
using UnityEngine.Events;
using UnityEngine.UI;
using UnityEngine.SceneManagement;
using TMPro;

public class ScoreSystem : SingletonMonobehaviour<ScoreSystem>
{
    #region Variables

    Transition reference;
    public UnityEvent Angry;
    public UnityEvent Win;
    public UnityEvent NoTimeLeft;
    Func<string> invokeNoTimeLeft => _invokeNoTimeLeft ??= () =>
    {
        reference.StartTransition();
        NoTimeLeft.Invoke();
        this.enabled = false;
        return "0";
    }; Func<string> _invokeNoTimeLeft;

    public int difficultyMultiplier = 1;
    float scoreTimer => _scoreTimer -= Time.deltaTime / difficultyMultiplier / 2;
    float _scoreTimer = 100;
    float progress;

    public Image popUpImage;
    Text scoreText => _scoreText ??= GetComponentInChildren<Text>(true);
    Text _scoreText;
    Slider progressBar => _progressBar ??= GetComponentInChildren<Slider>(true);
    Slider _progressBar;
    List<Affliction> maximumAmountDirt = new();

    #endregion

    void Awake()
    {
        FindObjectsByType<Transition>(FindObjectsSortMode.None).FirstOrDefault(_ => reference = _);
        popUpImage = FindObjectsByType<Image>(FindObjectsSortMode.None).FirstOrDefault(_ => _.name == "Angry Icon");
        Angry.AddListener(() => StartCoroutine(TimerCoroutine(1)));
        maximumAmountDirt = Patient.reference.Parts.SelectMany(_ => _.Afflictions).Where(_ => _.Amount > 0).ToList();
        Win.AddListener(() => reference.AddFunction(() => SceneManager.LoadScene("Win")));
        NoTimeLeft.AddListener(() => reference.AddFunction(() => SceneManager.LoadScene("Lose")));
    }

    void Update() => ScoreManager();

    IEnumerator TimerCoroutine(float time)
    {
        _scoreTimer -= 5;
        popUpImage.enabled = true;
        yield return new WaitForSeconds(time);
        popUpImage.enabled = false;
    }

    void ScoreManager()
    {
        progress = maximumAmountDirt.Count(_ => _.Amount == 0) / (float)maximumAmountDirt.Count;
        scoreText.text = scoreTimer > 0 ? ((int)(difficultyMultiplier * scoreTimer)).ToString() : invokeNoTimeLeft();
        progressBar.value = progress;
        new Action(progress == 1 ? (Action)(() =>
        {
            reference.StartTransition();
            Win.Invoke();
            this.enabled = false;
        }) : () => { }).Invoke();
    }
}
```

## **8. Conclusion**
The [`ScoreSystem`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/ScoreSystem.cs "script") script provides a robust system for managing scoring, progress tracking, and game state transitions. It is highly customizable and can be adapted for various game mechanics and scenarios. With improvements such as dynamic difficulty adjustment and additional feedback mechanisms, it can enhance the player experience significantly.

# /// **[`Interaction`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/Interaction.cs "script") Script** \\\\\

## **1. Overview**
The [`Interaction`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/Interaction.cs "script") script is a Unity C# script designed to handle player interactions with objects in the scene using raycasting. It detects mouse clicks and determines if the player has clicked on an interactable object (e.g., a tooth). If the clicked object is interactable, it updates the `pivotPoint` in the [`CameraControl`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/CameraControl.cs "script") script, allowing the camera to pivot around the selected object.

---

## **2. Key Components**

### **2.1 Variables**
- **[`CameraControl.pivotPoint`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/CameraControl.cs "script") (Transform)**:
  - A static reference to the `pivotPoint` in the [`CameraControl`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/CameraControl.cs "script") script.
  - Updated when the player clicks on an interactable object.

---

### **2.2 Methods**
- **`Update()`**:
  - Called once per frame.
  - Calls the `RaycastDown()` method to handle interaction logic.

- **`RaycastDown()`**:
  - Detects mouse clicks (`Input.GetMouseButtonDown(0)`).
  - Converts the mouse position from screen space to world space using `Camera.main.ScreenToWorldPoint`.
  - Casts a ray from the camera to the mouse position to detect if an interactable object (e.g., a tooth) is clicked.
  - Updates the [`CameraControl.pivotPoint`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/CameraControl.cs "script") to the `Pivot` transform of the clicked object if it contains a `Tooth` component.

---

## **3. Functionality**

### **3.1 Raycasting**
- The script uses `Physics.Raycast` to detect objects under the mouse cursor when the player clicks.
- The ray is cast from the camera's position to the mouse position in world space.

### **3.2 [`Interaction`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/Interaction.cs "script") Handling**
- If the clicked object has a `Tooth` component, the script sets the [`CameraControl.pivotPoint`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/CameraControl.cs "script") to the `Pivot` transform of the clicked object.
- This allows the [`CameraControl`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/CameraControl.cs "script") script to pivot the camera around the selected object.

### **3.3 Connection to [`CameraControl`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/CameraControl.cs "script")**
- The [`Interaction`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/Interaction.cs "script") script directly updates the [`CameraControl.pivotPoint`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/CameraControl.cs "script") static variable.
- This connection ensures that the camera can dynamically pivot around the selected object based on player interaction.

---

## **4. Input Handling**
- The script listens for left mouse button clicks (`Input.GetMouseButtonDown(0)`).
- When a click is detected, it performs a raycast to determine if an interactable object was clicked.

---

## **5. Potential Improvements**
1. **Interactable Interface**:
   - Implement the commented-out `Interactable` interface to allow more flexible interaction handling for different types of objects.

2. **Multiple Interaction Types**:
   - Add support for different interaction types (e.g., right-click, hover) by extending the `RaycastDown()` method.

3. **Visual Feedback**:
   - Provide visual feedback (e.g., highlighting) when the player hovers over or clicks on an interactable object.

4. **Error Handling**:
   - Add error handling for cases where the `Camera.main` or `Pivot` transform is missing.

5. **Customizable Input**:
   - Allow the interaction input (e.g., mouse button) to be configurable via the Unity Inspector.

---

## **6. Example Usage**
1. Attach the [`Interaction`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/Interaction.cs "script")` script to a GameObject in the scene (e.g., an empty GameObject or the player).
2. Ensure that interactable objects (e.g., teeth) have a `Tooth` component and a child `Pivot` transform.
3. When the player clicks on an interactable object, the [`CameraControl.pivotPoint`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/CameraControl.cs "script") will be updated, and the camera will pivot around the selected object.

---

## **7. Code Structure**
```csharp
using System;
using NUnit.Framework.Constraints;
using UnityEngine;

// interface Interactable
// {
//     public Func<bool> unInteracted { get; }
// }

public class Interaction : MonoBehaviour
{
    void Update() => RaycastDown();

    void RaycastDown()
    {
        if (!Input.GetMouseButtonDown(0))
            return;
        
        var screenToWorldPoint = Camera.main.ScreenToWorldPoint(Input.mousePosition + new Vector3(0, 0, 0.1f));
        Physics.Raycast(screenToWorldPoint, (screenToWorldPoint - Camera.main.transform.position).normalized, out RaycastHit hit);
        CameraControl.pivotPoint = hit.transform?.GetComponentInChildren<Tooth>() ? hit.transform.Find("Pivot") : null;
        
        // if (hit.transform?.GetComponentInChildren<Interactable>() is { } a && !a.unInteracted())
        // {
        //     
        // }
    }
}
```

## **8. Conclusion**
The [`Interaction`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/Interaction.cs "script") script provides a simple yet effective way to handle player interactions with objects in the scene. By updating the [`CameraControl.pivotPoint`](https://github.com/boi-one/proefexamen/blob/Development/Assets/Scripts/CameraControl.cs "script"), it enables dynamic camera movement based on player input. With improvements such as an Interactable interface and visual feedback, it can be adapted for more complex interaction systems.

----------

## Tooth afflictions
In the tooth class during Awake the meshRenderer is grabbed from the tooth then for each affliction the corresponding material is applied to the material list of the tooth. Then the affliction level is determined per tooth, depending on the difficulty. The affliction level is passed to the shader that is on the material and that determines the visual intensity of the affliction.

```cpp
public void Awake()
{
    meshRenderer = GetComponentInChildren<MeshRenderer>();
    List<Material> toothAfflicions = new List<Material>();
    foreach (var affliction in Afflictions)
    {
        toothAfflicions.Add(meshRenderer.materials[0]);
        toothAfflicions.Add(affliction.material);

        int chance = affliction.Type == AfflictionType.hole ? 6 : 3;
        if (Mathf.FloorToInt(UnityEngine.Random.Range(1, chance * ScoreSystem.reference.difficultyMultiplier)) == 1)
            affliction.Amount = UnityEngine.Random.Range(0.3f, 1.0f);
    }
    meshRenderer.SetMaterials(toothAfflicions);
}
```

The uniform in the shader is updated to the affliction amount of the corresponding affliction.

```cpp
meshRenderer.materials[i].SetFloat("_Dirtyness", Afflictions[i].Amount);
```


### Tooth shader

The tooth shader has properties that you can adjust in the inspector, the tooth shader has 2 textures the clean and dirty texture. Dirtyness is the value how far between the 2 is interpolated. 1 is completely dirty and 0 is completely clean.
There is also a color value that adjusts the color of the mesh.
```cpp
Properties
{
    _Color("Color", color) = (1, 1, 1, 1)
    _CleanTex ("Clean Texture", 2D) = "white" {}
    _DirtyTex ("Dirty Texture", 2D) = "white" {}
    _Dirtyness("Dirtyness", Range(0.0, 1.0)) = 1.0
}
```
De variable moeten de zelfde naam hebben als de properties om ze te kunnen gebruiken.
```cpp
fixed4 _Color;
sampler2D _CleanTex;
sampler2D _DirtyTex;
float _Dirtyness;   
```

The vertex shader is called for each vertex in the mesh. UnityObjectToClipPos converts the vertices to clipspace. The UV in the vertex shader maps the texture onto the mesh. o is the output.

```cpp
v2f vert (appdata v)
{
    v2f o;
    o.vertex = UnityObjectToClipPos(v.vertex);
    o.uv = v.uv;
    return o;
}   
```
The fragment shader is called for every pixel within the boundaries of the vertices. i is the input, which is returned by the vertex shader as o. The 2 textures clean and dirty are mixed.
```cpp
fixed4 frag (v2f i) : SV_Target
{
    fixed4 ctextureColor = tex2D(_CleanTex, i.uv);
    fixed4 dtextureColor = tex2D(_DirtyTex, i.uv);
    return lerp(ctextureColor, dtextureColor, _Dirtyness) * _Color;
}
```
---
## Transition effect
The effect must be on an image. This attribute takes care of that.
```cpp
[RequireComponent(typeof(Image))]
```
In the `Awake()` the image is assigned, and the canvas is added to DontDestroyOnLoad.
```cpp
void Awake()
{
    reference = this;
    transitionImage = GetComponent<Image>();
    DontDestroyOnLoad(transform.parent.gameObject);
}
```
The transition screen alpha is updated every frame so that when `TransitionFade` is called the fade effect happens.
```cpp
void Update()
{
    if(transitionScreen) 
        transitionScreen.alpha = alpha;

    if (startTransition)
    {
        TransitionFade(transitionSpeed, waitTime);
    }
}
```

The `StartTransition` function has multiple parameters.
color: what color the fade is.
transitionSpeed: how fast it transitions.
waitTime: how long it takes before it fades out again.
loading: whether the loading screen is called.

the function assigns the variables to the transition class and starts the transition.

```cpp
public void StartTransition(Vector3 color = default, float transitionSpeed = 3f, float waitTime = 3f, bool loading = true)
{
    if (loading)
    {
        transitionImage.sprite = Images[0];
        StartCoroutine(LoadingScreen(0.5f));
    }
    else transitionImage.sprite = null;
    this.transitionSpeed = transitionSpeed;
    this.waitTime = waitTime;
    startTransition = true;
    transitioningBack = false;
}
```

With `AddFunction` you can add a function that will be triggered during the fade effect. The function will be removed after it is called.
```cpp
    public void AddFunction(Action function)
    {
        void Temp()
        {
            transitionEvent -= Temp;

            function.Invoke();
        }

        transitionEvent += Temp;
    }
```

FadeIn fades the screen in.

```cpp
    void FadeIn(float speed = 1f)
    {
        if (alpha < 1) alpha += 0.1f * (speed * Time.deltaTime);
    }
```
FadeOut fades the screen out.
```cpp
    void FadeOut(float speed = 1f)
    {
        if (alpha > 0) alpha -= 0.1f * (speed * Time.deltaTime);
    }
```
`TransitionFade` has 2 parameters, how fast the transition happens, and how long it stays black before fading out. The fade in waits a few seconds, triggers the function and fades out again.

```cpp
    public void TransitionFade(float speed = 3f, float waitTime = 3f)
    {
        if (!transitioningBack) FadeIn(speed);
        if (alpha >= 1 && !transitioningBack)
        {
            transitioningBack = true;
            waitTime += Time.time;
            transitionEvent();
        }
        if (Time.time > waitTime && transitioningBack)
        {
            FadeOut(speed);
        }
    }
```



