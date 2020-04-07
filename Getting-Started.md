First of all, to get you up and running you have to know some basics of Lua and LÖVE engine since pancake uses them. Lua is **really** simple, so I advise getting yourself an app that teaches you Lua or learning it in any other way you want.

If this step is already made, you have to get the concept of LÖVE callbacks. I'll briefly discuss what they are, but you can always visit LÖVE's official tutorial on it (https://love2d.org/wiki/Tutorial:Callback_Functions).

So a callback is a function that will run when something else happens. For example, if you create a function named love.draw() it will run every time your game tries to update the display, so it will run every frame. Pancake has 3 main callbacks:

**## pancake.onCollision()**    Triggers whenever two colliding bodies collide

**## pancake.onOverlap()**      Triggers whenever two bodies overlap (collide, but they don't have to be colliding bodies)

**## pancake.onLoad**           Triggers after load animation finishes

Here are some LÖVE callbacks that you might want to get familiar with:

love.load()                     Triggers after your project loads
love.update(dt)                 Triggers after dt amount of seconds (NOTE: dt is not a constant value)
love.draw()                     Triggers on each frame being drawn. Here's where you want to render things!