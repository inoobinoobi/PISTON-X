PistonX - Dev Journal
Date: 13 December 2026
Software: AutoCAD 2027
Entry 1 - Getting started with CAD
Time: 1h 11m 22s

This was my first time using CAD, so I started by learning how to zoom, rotate the view and use basic commands. I decided to make a single-cylinder engine with a cutaway so you can see how the parts fit together.

I started with the piston. I struggled quite a bit with hollowing it out and accidentally ended up with overlapping cylinders. I eventually got it working using SUBTRACT instead of the shell tool. After that, I added three ring grooves, drilled the pin hole and made the piston pin.
 
Entry 2 - Connecting rod and crankshaft
Time: 50m 41s

I made the connecting rod, added holes at both ends and rounded the edges. Then I fitted it inside the piston and started working on the crankshaft.

Some of my cylinders kept coming out tilted, which was annoying. I learned to check their coordinates using MASSPROP and eventually found a more reliable way to rotate them. I also made a flywheel with six holes using a circular pattern and started making the cylinder block.
 
Entry 3 - Assembling and testing the engine
Time: Around 1h 18m

I added eight cooling fins to the cylinder and cut away one side so the piston would be visible. I made the cylinder head, spark plug, crankcase, bearing supports and a mounting base. I also added bolt holes and the PISTONX name to the base.
 
When I ran the interference test for the first time, I found five overlapping pairs. I fixed the inside of the crankcase and adjusted the clearance around the flywheel.
  
After some more corrections, I got zero interferences and repeated the test at three other crankshaft positions. I didn't save screenshots of the final results. These were static tests, so I still haven't verified whether the engine can rotate continuously.
Entry 4 - Finishing V1 and planning V6
Time: Not separately recorded here

I added blue, silver and black colours with gold branding to make the engine look better. I'm pretty happy with how it turned out considering I'd never used CAD before this project.
 
Instead of stopping at one cylinder, I want to try making a 60-degree V6 next. I'll reuse some of the parts I've already made, but I'll need to redesign the crankshaft and housing. I haven't made the separate piston rings yet.
Time log
- Lapse link: https://lapse.hackclub.com/timelapse/YqfExPS6SEys
- Hackatime project: PistonX
I modelled the parts myself in AutoCAD. This is a demonstration model, not a working combustion engine.
