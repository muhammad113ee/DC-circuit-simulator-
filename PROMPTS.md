# Prompts for the Nodal Analysis Circuit App

7 Dec 2026 · @Mohammed

1. Build a single-page web app in plain HTML, CSS and JavaScript. It shows a grid where I can place a DC voltage source, resistors, a ground and wires, connect them, and set their values. Add a Run button that solves the circuit with nodal analysis and prints every node voltage and branch current. Start with the simplest working version, one source and two resistors in series, and explain the code structure before writing it.(WORKED)

2. Use symbols instead of component names on the tools and buttons. Remove the explanatory statements and the "how it works" paragraph. In the results, do not use symbols alone; use words as well.(WORKED)

3. Also find the power.(WORKED)

4. Show the direction of the current with an animation. Do not use arrowheads; the animation alone is enough. Make it a little faster.(WORKED)

5. Write only the result headings as statements. Show the values in tables, not as sentences.(WORKED)

6. Show the voltage across and the current through each component.(WORKED)

7. Make the results as short as possible.(WORKED)

##### NEW PROMPTS ########
1.Add a realistic interactive breadboard to Nodal Lab. Breadboard ke holes, connected rows, positive/negative rails aur internal connections show karo. Users components ko drag and drop karke place aur wires connect kar saken. Add both 2D and 3D views.(WORKED)

2.Add Dark Mode and Bright Mode to Nodal Lab with a theme toggle button. Interface, circuit board, panels, text aur buttons automatically theme ke according change hon. Save the selected theme.(WORKED)

3.Add a functional Settings button. Is mein theme selection, sound on/off, animation speed, display options aur customization controls hon.(PARTIALLY WORKED)

4.Improve dedicated Current Animation button. Click karne par circuit mein current flow animate ho. Conventional current aur electron flow ke darmiyan switch karne ka option bhi do.(WORKED)

5.Jab current kisi junction par divide ho, har branch mein different colours ke animated arrows aur particles show karo. Har branch ka current value aur direction bhi display karo. Colours clearly distinguishable hon.(PARTIALLY WORKED)

6.Implement automatic Current Division calculations for parallel branches. Calculate the current flowing through each branch according to its resistance and display the results directly on the circuit with animated visual indicators.(NOT WORKED)

7.Add zoom in and out controls.(WORKED)

8.Existing Nodal Lab features ko damage ya remove mat karna. New feature ko properly integrate karo, calculations accurate rakho aur ensure karo ke all buttons and functions fully working hon.(WORKED)

9.Fix this issue in Nodal Lab:
When I connect two resistors in parallel, current division is not displayed correctly. Sometimes branch colours and current values are missing.
Make sure current divides correctly at every junction, each branch has a different colour, and current values are visible.
Design simple rakho.(WORKED)

10.Existing features ko damage mat karna. Test everything and return the complete updated HTML file.(WORKED)
11.Create a small animated emoji button on left bottom which gives different statements acc to work and engage us ,also add some mcqs game in settings option (WORKED)
12.Add undo and redo option (WORKED)
#########
1.Implement component rotation (90°), deletion, and Undo (Ctrl+Z). Add Save and Load functionality to preserve the complete circuit, including component values, positions, orientations, and connections. After reloading, reconstruct the exact same circuit. Verify that simulation produces identical node voltages, currents, and results before and after reloading. Preserve all existing functionality and prevent regressions.(partially worked)
#######
7. Hand Calculations

Improve the Hand Calculations section and make it useful for students. Allow users to write and view circuit equations, show calculation steps and organize final answers separately.[Worked]

8. Undo and Redo
Add reliable Undo and Redo functionality for all circuit editing actions. Users should be able to restore deleted components, wires, movements and previous changes without losing circuit data.[Worked]

9. Component Rotation
Improve component rotation so users can rotate resistors, capacitors, inductors, sources and other components easily. Ensure wires and connections remain properly attached after rotation.[Worked]

10. Op-Amp Integration
Add operational amplifier components, including the 741 IC, with proper input and output terminals. Support common op-amp configurations such as inverting, non-inverting and voltage follower circuits, with actual simulation calculations.[Worked]
