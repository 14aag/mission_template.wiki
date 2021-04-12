In this post I am gathering all sorts of tricks and tips of things you can do in 3DEN and Zeus to make your life easier. Most of these are going to include some sort scripting or code.

### AI can see their own minefields
When in Zeus run local code: `{ east revealMine _x } forEach allMines` This will reveal the mines to everyone on the side that you list. The sides are: **east** for OPFOR, **west** for BLUFOR, **independent** for INDFOR and **civilian** for Civilians.  

A little side-note about mines at the time of writing: APERS Bounding mines cannot be disarmed, refer to using normal APERS mines if you want players to be able to disarm them.