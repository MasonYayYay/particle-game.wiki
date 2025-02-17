Particle game ModAPI Documentation
=====================================

Overview
--------
The Particle game ModAPI is designed to allow mod developers to extend the simulation
without modifying the core code. In addition to providing hooks for updating and drawing
each frame, the extended ModAPI now supports:

  • Adding custom menus and settings.
  • Registering new particle types with associated update and drawing functions.
  
This modular design enables modders to create custom features, particles, and user interfaces
that integrate seamlessly with the core simulation of Particle game.

Core Components
---------------
1. Global Hook Registration
   ---------------------------
   - **updateHooks (Array):**
     A list of functions that are called during each simulation update cycle. Each update hook
     receives the following parameters:
       • grid      - The flat Uint8Array representing the simulation grid.
       • cols      - The number of columns in the grid.
       • rows      - The number of rows in the grid.
       • cellSize  - The size (in pixels) of each cell.
       
   - **drawingHooks (Array):**
     A list of functions that are called after the simulation grid is rendered. Each drawing hook
     is passed:
       • ctx       - The canvas 2D rendering context.
       • grid      - The simulation grid (flat Uint8Array).
       • cols      - The number of columns in the grid.
       • rows      - The number of rows in the grid.
       • cellSize  - The size of each cell in pixels.

   **Usage:**
     ```js
     ModAPI.registerUpdateHook(function(grid, cols, rows, cellSize) {
         // Custom update logic here...
     });
     
     ModAPI.registerDrawingHook(function(ctx, grid, cols, rows, cellSize) {
         // Custom drawing logic here...
     });
     ```

2. Extended Particle Registration
   --------------------------------
   - **registerParticleType(name, color, updateFunction, drawingFunction):**
     This method allows modders to add a new particle type to Particle game. It performs the following:
       • Assigns a new numeric constant for the particle type.
       • Appends the specified color to the internal particleColors array.
       • Maps the provided name (string) to the new constant in the particleMapping.
       • Stores the provided updateFunction and drawingFunction in separate dictionaries
         (ModAPI.particleUpdates and ModAPI.particleDrawings) for use in the simulation loops.
         
     The updateFunction should have the signature:
         `function(row, col, grid, cols, rows, idx) { ... }`
     where `idx` is a helper function to compute the index in the flat grid given row and col.
     
     The drawingFunction should have the signature:
         `function(ctx, row, col, cellSize) { ... }`
         
     **Example Usage:**
       ```js
       const glitterType = ModAPI.registerParticleType("glitter", "#ffff00",
           function(r, c, grid, cols, rows, idx) {
               // Custom update logic for glitter particles.
           },
           function(ctx, r, c, cellSize) {
               // Custom drawing logic for glitter particles.
           }
       );
       ```
       
     Once registered, the new particle type is accessible via the Particle game UI (if added)
     and can be referenced in mods using the new numeric constant.

3. Menus and Settings Support
   -----------------------------
   - **addMenu(menuId, menuTitle, menuContentHTML):**
     Creates a new overlay menu that modders can control. This function creates a new HTML
     element for a menu and appends it to the document. Modders can then show or hide this menu
     as needed to provide custom configuration panels or informational displays.
     
     **Example:**
       ```js
       ModAPI.addMenu("customMenu", "My Custom Menu", "<p>Settings for my mod...</p>");
       ```
       
   - **addSetting(settingName, defaultValue, onChange):**
     Registers a new mod setting. The setting is stored in `ModAPI.settings` with its default
     value, and a helper setter function is provided (with the key `settingName_set`) to update
     the setting. The onChange callback (if provided) is called whenever the setting is updated.
     
     **Example:**
       ```js
       ModAPI.addSetting("glitterIntensity", 5, function(newVal) {
           console.log("Glitter intensity updated to", newVal);
       });
       ```

4. Utility Methods
   ----------------
   - **getGrid(), getCols(), getRows(), getCellSize():**
     These functions allow modders to access the core simulation data of Particle game, including
     the grid, its dimensions, and cell size.
     
     **Usage:**
       ```js
       const grid = ModAPI.getGrid();
       const cols = ModAPI.getCols();
       const rows = ModAPI.getRows();
       const cellSize = ModAPI.getCellSize();
       ```

Mod Loader Integration
----------------------
Particle game includes a “Load Mod” button in the main menu. When clicked, users can select a
JavaScript file. The mod file’s contents are then injected into the document as a script, allowing
mods to immediately register hooks, add new menus, settings, or new particle types via the ModAPI.

Usage Example: Highlighting Custom Particles
---------------------------------------------
Below is a sample mod snippet that highlights all particles of a custom type ("glitter") by drawing
a white overlay on them. This mod would be loaded as a separate JavaScript file.

-----------------------------------------------------------
/* Example Mod: Highlight Glitter Particles */
ModAPI.registerDrawingHook(function(ctx, grid, cols, rows, cellSize) {
    for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
            let i = r * cols + c;
            // Assume the custom particle "glitter" was registered and its constant stored in glitterType.
            if (grid[i] === glitterType) {  
                ctx.fillStyle = "rgba(255, 255, 255, 0.3)";
                ctx.fillRect(c * cellSize, r * cellSize, cellSize, cellSize);
            }
        }
    }
});
-----------------------------------------------------------

Conclusion
----------
The extended ModAPI for Particle game offers modders a powerful and flexible interface to:
  - Insert custom update and drawing behavior into the simulation loop.
  - Register entirely new particle types with their own logic and visuals.
  - Add custom menus and settings for enhanced user interactivity.

By leveraging these methods, mod developers can create a diverse range of enhancements,
transforming Particle game into a robust, community-driven platform. For further questions
or ideas, please refer to the source code comments or contact the game developers.

Happy Modding!
-----------------------------------------------------------
