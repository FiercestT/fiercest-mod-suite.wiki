This mod is client-side only.

## Variant: FIER_WP3

`FIER_WP3` is a preconfigured version of this mod that allows **3 simultaneous waypoints**.  
It is functionally identical to `FIER_WP`, but includes a built-in override for convenience.

## Changing the Maximum Number of Waypoints

If you want to allow more than 1 or 3 waypoints, you can override the limit in your own mod, if you know what you're doing, you can control it dynamically.

1. Create a new mod or use an existing one.  
   Make sure it uses `FIER_WP` as a dependency.

2. Create a script file in your mod and paste the following code:
```c
modded class FIER_WP_WaypointCore {
  static int s_iMaxWaypoints = 5; // Your number here
}
```
