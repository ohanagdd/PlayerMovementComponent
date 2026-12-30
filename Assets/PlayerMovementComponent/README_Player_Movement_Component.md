# Player Movement Component

## 1. Component Overview

This component uses a Player Movement script, Unity's Input System, animations and the 
Animator to create an 8 directional top-down movement.

The player can move horizontally, vertically and diagonally. The Animator selects the 
corresponding walking animation and keeps the character facing the last movement direction 
when stationary. 

## 2. How to Use the Component in a Unity Project

### Setting up the Player

Drag a downward-facing idle sprite (example scene uses `Idle_Down_0`) into the Hierarchy and
name the GameObject `Player`.Add the following components on the `Player` in the inspector:

Add a Rigidbody2D component to the player and set the Gravity Scale to 0 (Gravity should 
be disabled because movement takes place along the X and Y axis.)

Under Rigidbody2D go to constraints and freeze Z rotation otherwise player will rotate if
colliding with another object.

### Configuring Player Input

In the Inspector attach a Player Input component to the `player` ,Then drag the Input action 
asset map named `PlayerMovementTopDown` onto Actions and also change the behaviour to 
`Invoke Unity Events`.

Open the `PlayerMovementTopDown` Input Action Asset. Under the `Player` action map, ensure the
`Move` action provides a Vector2 value and keep the imported bindings. 

On the Player Input component:

1. Expand **Events > Player > Move (CallbackContext)**.
3. Drag the `Player` GameObject from heirachy into the object field.
4. Select `PlayerMovement.Move` from the dynamic callback options and keep the event set 
   to **Runtime Only**.

### Animations and Animator

The imported Player Animator Controller contains 16 clips: eight walking animations and eight
idle animations. These do not need to be remade when importing the package. To use a 
different character, replace the animations in the existing blend trees with your own 
directional clips. Walking clips contain evenly spaced sprite frames, 
idle uses one.

The Animator has two main states, `Idle` and `walk`. Both use a **2D Simple Directional** blend tree.

| Parameter | Type | Function |
|---|---|---|
| `InputX` | Float | Current horizontal movement input. |
| `InputY` | Float | Current vertical movement input. |
| `LastInputX` | Float | Horizontal input before movement stopped. |
| `LastInputY` | Float | Vertical input before movement stopped. |
| `IsWalking` | Bool | Controls transitions between walking and idle. |

The `walk` blend tree uses `InputX` and `InputY`. The `Idle` blend tree uses `LastInputX` and `LastInputY`. 
Assign the eight clips in each tree using these positions:

| Direction | Pos X | Pos Y |
|---|---:|---:|
| Down | 0 | -1 |
| Left | -1 | 0 |
| Right | 1 | 0 |
| Up | 0 | 1 |
| Down Right | 1 | -1 |
| Up Right | 1 | 1 |
| Up Left | -1 | 1 |
| Down Left | -1 | -1 |

Set `Idle` as the default state. Disable `Has Exit Time` on both transitions so they can 
respond to input quickly, And in the transitions for Walk > Idle condition should be 
`IsWalking` `False` and for Idle > Walk condition should be `IsWalking` `True`.

### Testing

Enter Play Mode. Check all eight movement directions, the walking animations and the idle
direction when movement stops. Adjust Move Speed in the Inspector as needed. 

## 3. Coding Explained


### Script: PlayerMovement

```csharp
using UnityEditor.Build;
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerMovement : MonoBehaviour
{
    [SerializeField] private float moveSpeed = 5f;  
    private Rigidbody2D rb;
    private Vector2 moveInput;
    private Animator animator;

    void Start()
    {
        rb = GetComponent<Rigidbody2D>();
        animator = GetComponent<Animator>();
    }

    void Update()
    {
        rb.linearVelocity = moveInput * moveSpeed;

    }
    public void Move(InputAction.CallbackContext context)
    {
        animator.SetBool("IsWalking", true);

        if (context.canceled)
        {
            animator.SetBool("IsWalking", false);
            animator.SetFloat("LastInputX", moveInput.x);
            animator.SetFloat("LastInputY", moveInput.y);
        }
        moveInput = context.ReadValue<Vector2>();
        animator.SetFloat("InputX", moveInput.x);
        animator.SetFloat("InputY", moveInput.y);
    }

}
```

#### Variables and initialisation

`[SerializeField]` keeps `moveSpeed` private while allowing it to be edited in the Inspector.
The script defaults to 5, but the example scene overrides this to 3. The `Vector2 moveInput` 
stores horizontal and vertical movement input. In void `Start()`,the `GetComponent()`
retrieves the Rigidbody 2D and Animator attached to the Player.

#### Applying movement

`Update()` runs every frame. The script multiplies the movement input by the movement speed 
and applies it to `rb.linearVelocity`, moving the player along both axes. When movement input
returns to zero, the player's velocity becomes zero.

#### Input and Animations

The Player Input component calls `Move()` with the action's callback context. The method sets
`IsWalking` to true and, when input is cancelled, sets it back to false.

When the action is cancelled (when the movement keys are released),the previous X and Y 
inputs are saved to `LastInputX` and `LastInputY` before the current input is replaced. The
idle blend tree uses the saved inputs so that the player stays facing the last movement 
direction.

`context.ReadValue<Vector2>()` gets the current movement input. Its values are then passed 
to `InputX` and `InputY`, so the walking blend tree chooses the animation that matches the 
player's direction.


### References & PlaceHolder Assets
- [Character Sprite](https://gamekrazzy.itch.io/8-direction-top-down-character)
- [TileMap Art](https://pixel-boy.itch.io/ninja-adventure-asset-pack)
- [YouTube tutorial: eight-directional movement, animations and blend trees (2:30–28:00)](https://www.youtube.com/watch?v=HAVp6Z8b4xA&t=150s)
- [Unity Input System: Player Input component](https://docs.unity.cn/Packages/com.unity.inputsystem@1.9/manual/PlayerInput.html)
