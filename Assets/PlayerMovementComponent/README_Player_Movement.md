# **Player Movement Component** 

This Player Movement component uses a Player Movement Script, Animations
and the Animator to create an 8 Directional Top Down movement.

## How to use component in a Unity Project:

Use an idle character sprite that is Facing Down and drag into the heirachy 
and rename this Player. In the inspector with player selected add a Rigid 
Body 2D Component and set gravity to 0 as gravity is not needed beacuase 
its a top down environment.

using the animator we need to create new animations, starting from walking
down to walking bottom right create all 8 animations by dragging the frames
and spacing it out evenly. once these are created you will need to create idle
frames either using a still idle for the corresonding direction or add the
multiple idle frames in.

Once these animations are saved you will need to go to the animator and delete
all the states. 

## Coding Explained:

