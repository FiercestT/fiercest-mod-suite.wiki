# Fiercests Waypoints - FIER_WP

This mod is client-side only.

## Variant: FIER_WP3

`FIER_WP3` is a preconfigured version of this mod that allows **3 simultaneous waypoints**.  
It is functionally identical to `FIER_WP`, but includes a built-in override for convenience.

## Changing the Maximum Number of Waypoints

If you want to allow more than 1 or 3 waypoints, you can override the limit in your own mod.

1. Create a new mod or use an existing one.  
   Make sure it uses `FIER_WP` as a dependency.

2. **Create a script file** in your mod and paste the following code:

   ```c
   modded class FIER_WP_WaypointCore {
       override static int GET_MAX_WAYPOINTS() {
           return 3; // Change this number to your desired max
       }
   }
