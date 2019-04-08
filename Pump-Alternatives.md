Slurry pumps are needed in 2 or 3 places. Each of the slurries must be moved to the extruder, mixed and then extruded from a nozzle.

# Auger pump
Auger pumps rely on fluid friction to "screw" the fluid in the desired direction. While they are reversible, they are also leaky, especially with non viscous fluids.
![Recipe Space](https://github.com/gdville/PhoXtruder/blob/master/Images/AugerPump.jpg)

# Centrifugal pump
Centrifugal pumps use an impeller to "fling" water from an outlet and create suction at the inlet.  [Eddy](https://eddypump.com/) pumps implement a slight angular offset of the impeller axis to generate an inlet vortex.  Centrifugal flow is **not** reversible.

# Positive displacement pumps
Positive displacement pumps make fluid move by trapping a fixed amount and displacing the trapped volume into a discharge pipe. The volume is constant through each cycle of operations, theoretically producing the same flow for a given speed (RPM) regardless the discharge pressure or fluid viscosity. PD pumps are generally reversible.

## Progressive cavity pump (Moineau)
The moineau pump is a controlled method of pumping slurries. While it does not inherently provide efficient mixing, it is gentle on slurry.

Moineau pumps are comprised primarily of a rotor and a stator. The rotor is (usually) driven eccentrically while the stator is held in place. Such pumps are longitudinal.
![Moineau](http://www2.mat.dtu.dk/people/J.Gravesen/MoineauPump/hypo3_2-animate4.gif)

## Gear pump / Lobe pump / Screw pump
These pumps have intermeshing teeth/lobes/vanes that force the fluid.  The screw pump is the same concept with a twist. Gear/lobe pumps move the pumped media tranverse to the rotor axes. Screw pumps add a longitudinal component to the flow.

![Roots blower](https://upload.wikimedia.org/wikipedia/commons/2/20/RootsBlowerAnimation.svg)
![Recipe Space](https://github.com/gdville/PhoXtruder/blob/master/Images/LobePump.jpg)

## Peristaltic pump
A peristaltic pump gently squeezes material through a flexible hose.

## Piston / Syringe pump
A syringe pump uses a plunger to hydraulically push material out of a cylinder. The plunger travel must then be reversed to add more material into the cylinder (meaning extrusion must stop while reloading).  
![Recipe Space](https://github.com/gdville/PhoXtruder/blob/master/Images/SyringePump.jpg)
A reciprocating piston pump reloads and discharges via various valve designs.
