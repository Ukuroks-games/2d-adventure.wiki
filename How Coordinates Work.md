# How Coordinates Work

There are 2 types of coordinates:
+ Screen coordinates
+ Map coordinates

This is done to prevent objects on the map from shifting on different screens.

Map coordinates are calculated in pixels of the map image. If you need to somehow get the coordinates of an object, then use this type. 
For get it use:
```luau
physic.GetCoordinates(self: PhysicObject): Vector2
```

Screen coordinates are simply frame coordinates and are used only for physics calculations.
Usually you don't need to use it. For get it you can use
```luau
local obj: PhysicObject

obj.physicImage.AbsolutePosition -- Hitbox sizes

obj.Image.ImageInstance.AbsolutePosition -- Object sizes

obj:GetPosition(): Vector2  -- Object sizes
```

