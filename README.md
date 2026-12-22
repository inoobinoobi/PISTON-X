PistonX

PistonX is a 3D mechanical CAD project based on a single-cylinder piston. I started this project to understand how engine components fit together and how the crankshaft and connecting rod convert the piston's linear movement into rotation.
<img width="482" height="676" alt="image" src="https://github.com/user-attachments/assets/6696f01c-021c-48f0-ae9c-d43a4fad1e0e" />


The model was designed in AutoCAD
Main components
- Cylinder – guides the piston.
- Piston – moves up and down inside the cylinder.
- Connecting rod – connects the piston to the crankshaft.
- Crankshaft – converts reciprocating movement into rotation.
- Pins – connect the moving components at their joints.
Files
- pistonx.dwg – base engine model.
- pistonx_motion.dwg – version used for exploring the motion of the mechanism.
- pistonx_testing.dwg – version used for testing the design.
- PistonX_QuarterTurn.dwg – assembly at a quarter-turn position.
- JOURNAL.md – development journal documenting the project.
- STEP (.step or .stp) – neutral CAD format for opening the model in other CAD programs, once exported and added to the repository.
How to open the model
1. Download the DWG version you want to inspect from this repository.
2. Open it in AutoCAD or another CAD program that supports 3D DWG geometry.
3. Switch to an isometric view to inspect the assembly.

The DWG files represent different stages or configurations of the same design. Use the supplied geometry as a reference when assembling the model. If you want to recreate the assembly from its individual components, use the following general order:
1. Position the cylinder and align the piston with its bore.
2. Connect the small end of the connecting rod to the piston using the piston pin.
3. Align the large end of the connecting rod with the crankshaft's crankpin.
4. Position the crankshaft so its rotation axis is perpendicular to the cylinder axis.
5. Check the alignment of the joints and compare their positions with the supplied DWG.
6. Check for unwanted interference between the solids. In AutoCAD, this can be done using the INTERFERE command.
To recreate the parts in AutoCAD, use the original DWG solids as dimensional references. Model the cylinder and its bore, piston, connecting rod, crankshaft and pins as separate 3D solids using suitable solid modelling operations such as extrusion, revolution and subtraction. Then follow the assembly order above. The supplied DWG files can also be opened directly without rebuilding the parts.

Use the dimensions and positions in the original CAD model as your reference. These are digital assembly instructions, not a physical manufacturing guide.
How it works
As the crankshaft rotates, the connecting rod changes its angle and moves the piston along the cylinder axis. The quarter-turn model illustrates one position of this mechanism. The same mechanism can be studied at different crankshaft angles.
Project status
PistonX is a digital mechanical design made for learning and experimenting with CAD.

The PistonX CAD project is complete.
