# Our code conventions


1: Start comments off with a space

Example:
```
// This is a comment
```
  
  
2: Private access modifier is IMPLICIT

Example:
```
private string Name; // incorrect
string Name; // correct
```
  
  
3: Align variable names

Example:
```
int    A;
float  B;
bool[] C;
```

4: Attributes have to be above the declaration

Example:
```
// correct:
[SerializeField]
int health;

// incorrect:
[SerializeField] string name;
```

5: If there's only ever one instance of some MonoBehaviour class, we use the singleton pattern and create a static reference to it set in it's Awake()

Example:
```
class RoundManager : MonoBehaviour
{
    public static RoundManager reference;
    void Awake() => refer = this;
}
```

6: Variable names have to be typed out FULLY if either they're public or they're not self explanatory

Example:
```
// not wrong
foreach(var c in Clients)
{
    c.Kill();
}

// wrong:
List<string> pfj; // we got no idea what this is
```

7: You may not use the var keyword for default types (int, string, char, float, double, etc.)

8: Backing fields of properties names' have to be prepended with an underscore and start with a non capital letter

Example:
```

// correct:
float Health
{
    get => _health;
    set => _health = value;
} float _health;

// incorrect:

```

9: Avoid code duplication
Example:


10: 
