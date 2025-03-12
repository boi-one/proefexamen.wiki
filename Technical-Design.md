<!-- vim: set nofoldenable: -->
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

# **CameraControl Script**

## **1. Overview**
The `CameraControl` script is a Unity C# script designed to control the camera's movement, rotation, and zooming behavior. It allows the camera to pivot around a specified point, zoom in and out, and rotate based on user input (mouse movements and scroll wheel).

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
1. Attach the `CameraControl` script to a camera GameObject in the scene.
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
The `CameraControl` script provides a flexible and intuitive way to control a camera in a 3D environment. With improvements such as smooth transitions and input customization, it can be adapted for various use cases, including games, simulations, and interactive applications.