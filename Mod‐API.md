ModAPI Documentation for Particle game
===============================================================================

Overview
--------
The ModAPI for Particle game is designed to allow mod developers to extend
the simulation without modifying the core code. In addition to providing hooks for updating
and drawing each frame, the extended ModAPI now supports:

  • Adding custom menus and settings.
  • Registering new particle types with associated update and drawing functions.
  
This modular design enables modders to create custom features, particles, and user interfaces
that integrate seamlessly with the core simulation.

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

   Use:
     ModAPI.registerUpdateHook(function(grid, cols, rows, cellSize) { ... });
     ModAPI.registerDrawingHook(function(ctx, grid, cols, rows, cellSize) { ... });

2. Extended Particle Registration
   --------------------------------
   - **registerParticleType(name, color, updateFunction, drawingFunction):**
     Allows modders to add a new particle type to the simulation. This method:
       • Assigns a new numeric constant for the particle type.
       • Appends the specified color to the internal particleColors array.
       • Maps the provided name (string) to the new constant in the particleMapping.
       • Stores the provided updateFunction and drawingFunction in separate dictionaries
         (ModAPI.particleUpdates and ModAPI.particleDrawings) for use in the simulation loops.
         
     The updateFunction should have the signature:
         function(row, col, grid, cols, rows, idx) { ... }
     where `idx` is a helper function to compute the index in the flat grid given row and col.
     
     The drawingFunction should have the signature:
         function(ctx, row, col, cellSize) { ... }
         
     Example Usage:
       const newType = ModAPI.registerParticleType("glitter", "#ffff00", function(r, c, grid, cols, rows, idx) {
         // Custom update logic for glitter particles.
       }, function(ctx, r, c, cellSize) {
         // Custom drawing logic for glitter particles.
       });
       
     After registration, the new particle type is accessible via the dropdown (if modders add it)
     and can be referenced in mods using the new numeric constant.

3. Menus and Settings Support
   -----------------------------
   - **addMenu(menuId, menuTitle, menuContentHTML):**
     Creates a new overlay menu that modders can control. The new menu is appended to the
     document and can be shown or hidden via its assigned ID. This function is intended for
     modders who wish to add custom configuration panels or informational menus.
     
     Example:
       ModAPI.addMenu("customMenu", "My Custom Menu", "<p>Settings for my mod...</p>");
       
   - **addSetting(settingName, defaultValue, onChange):**
     Registers a new mod setting. The setting is stored in ModAPI.settings with its default
     value. A helper setter function is also created (under the key settingName + "_set") that,
     when called with a new value, updates the setting and calls an optional onChange callback.
     
     Example:
       ModAPI.addSetting("glitterIntensity", 5, function(newVal) {
         console.log("Glitter intensity updated to", newVal);
       });
       
4. Utility Methods
   ----------------
   - **getGrid(), getCols(), getRows(), getCellSize():**
     These functions provide modders with read-only access to the core simulation state, allowing
     for inspection or analysis of the grid, its dimensions, and cell size.

Mod Loader Integration
----------------------
The simulation includes a “Load Mod” button in the main menu. When clicked, users can select a
JavaScript file. The file’s contents are then injected into the document as a script, allowing mods
to immediately register hooks or new particle types via the ModAPI.

Usage Example: Highlighting Custom Particles
---------------------------------------------
Below is a sample mod snippet that highlights all particles of a custom type ("glitter") by drawing
a white overlay on them. This mod would be loaded as a separate JavaScript file.

-----------------------------------------------------------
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
The extended ModAPI offers modders a powerful and flexible interface to:
  - Insert custom update and drawing behavior into the simulation loop.
  - Register entirely new particle types with their own logic.
  - Add custom menus and settings to enhance user interactivity.
  
By leveraging these methods, mod developers can create a diverse range of enhancements,
transforming the simulation into a robust, community-driven platform. For further questions
or ideas, please refer to the source code comments or reach out to the simulation developers.

Happy Modding!
-----------------------------------------------------------
