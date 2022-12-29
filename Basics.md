## WPF

I've been experimenting with using WPF to handle the UI in a game for a while now. The hardest part, for me, to making a game without an engine is having complex UI. I hate UI. 

***

## Monogame

When I make games I usually stick to 1 of 3 options. 
* Unity/C#
* MonoGame/C#
* Html Canvas/ Javascript

Sometimes I'll venture into pygame, or C++/directX, but those seem unnecessary most of the time. 
***

## Marc Stan's MonoGame WPFInterop

When I make games without an engine, I usually use monogame. So Marc stans Monogame WPF Interop library is really useful. He replaces the Game base class in monogame with WPFGame, which is a WPF control. So you can use "Games" as WPF controls throughout your app. The possibilities quickly become evident. You could imagine a WPF app with tabs, each having different "Games". Or even a UI based game engine. Where you could show an editable game view with UI representations of all their properties, like Unity or Unreal. 

I've spent countless hours experimenting with the idea of Native UI in a game. A game that doesn't run on GDI graphics that is. A game that uses your graphics card. 
There's so many options here. WPF runs on DirectX I believe. WPFInterop does some low level DirectX stuff. I've used other libraries like this. They all either use SharpDX, SharpGL, OpenTK. There's a million libraries like this. They are just wrappers for either DirectX or Open GL. If we use DirectX, we are basically limited to Windows. If we use OpenGL, we could be cross platform. 

Whatever, I don't care. This game is windows only, sorry.
***

### Val Antonini's AStarLite

Why write my own A* implementation?
***

### Eric Lippert's Shadow Caster

Used to calculate field of view. Might be limiting and need to be implemented myself, but for now this works.
***




