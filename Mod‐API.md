ModAPI Documentation for Optimized Sand Simulation
====================================================

Overview
--------
The ModAPI is a simple, global interface designed to allow mod developers to extend 
the functionality of the Optimized Sand Simulation without modifying the core code. 
It provides hooks for both updating the simulation state and drawing additional elements 
onto the canvas. This design encourages modularity and ease-of-integration for custom 
features, new particle interactions, visual effects, or other simulation enhancements.

ModAPI Structure
----------------
The ModAPI is implemented as a global object (attached to the window) and includes two 
arrays: one for update hooks and one for drawing hooks. These hooks are functions that 
modders can register to be called during the simulation’s main loop.

Key Properties and Methods:
--------------------------------
1. updateHooks (Array)
   - An array that stores functions (hooks) to be called during the update phase of 
     the simulation.
   - Each registered hook will be passed the following parameters:
       • grid: The flat Uint8Array representing the simulation grid.
       • cols: The number of columns in the grid.
       • rows: The number of rows in the grid.
       • cellSize: The size of each simulation cell (in pixels).
   - This allows mods to read or modify the grid data on every frame.

2. drawingHooks (Array)
   - An array that stores functions to be called after the core simulation grid is drawn.
   - Each drawing hook receives:
       • ctx: The canvas 2D drawing context.
       • grid: The simulation grid (flat Uint8Array).
       • cols: The grid’s column count.
       • rows: The grid’s row count.
       • cellSize: The size of each cell.
   - Mods can use these hooks to overlay additional visuals or debug information.

3. registerUpdateHook(hook)
   - A method to add a new update hook.
   - Usage: ModAPI.registerUpdateHook(function(grid, cols, rows, cellSize) { ... });
   - The hook function should be defined by the modder and will be invoked every 
     simulation update cycle.

4. registerDrawingHook(hook)
   - A method to add a new drawing hook.
   - Usage: ModAPI.registerDrawingHook(function(ctx, grid, cols, rows, cellSize) { ... });
   - This hook is called each frame after the simulation grid has been rendered.

5. getGrid(), getCols(), getRows(), getCellSize()
   - Utility methods that return the current grid, the number of columns, rows, and 
     the cell size respectively.
   - These functions provide mods with easy access to the core simulation data.

Usage Example
-------------
Below is a simple example of how a mod might use the ModAPI:

-----------------------------------------------------------
/* Example Mod: Highlight Fire Particles */

function highlightFire(ctx, grid, cols, rows, cellSize) {
    // Loop over the grid and draw a small white square on each fire particle.
    for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
            let i = r * cols + c;
            if (grid[i] === 5) {  // Assuming PARTICLE_FIRE is defined as 5
                ctx.fillStyle = "rgba(255, 255, 255, 0.5)";
                ctx.fillRect(c * cellSize, r * cellSize, cellSize, cellSize);
            }
        }
    }
}

// Register the drawing hook
ModAPI.registerDrawingHook(highlightFire);
-----------------------------------------------------------

In this example, the mod registers a drawing hook that iterates over the simulation grid 
and overlays a translucent white square on every cell where a fire particle exists.

Mod Loader Integration
----------------------
The simulation provides a “Load Mod” button in the main menu. When a user selects a mod 
file (a JavaScript file), its contents are read and injected into the page as a script. 
This mechanism allows mods to be loaded at runtime and immediately register hooks with the ModAPI.

Conclusion
----------
The ModAPI is designed to be minimal yet flexible. It allows mod developers to:
  - Inject custom update logic into the simulation.
  - Add extra drawing routines on top of the base simulation rendering.
  - Access core simulation data (grid, dimensions, cell size) via helper functions.
  
By using the provided API, modders can create a variety of enhancements without needing to 
alter the core simulation code, making for a more robust and community-driven simulation 
platform.

For further questions or suggestions regarding the ModAPI, please refer to the source code 
comments or contact the simulation developers.
-----------------------------------------------------------
