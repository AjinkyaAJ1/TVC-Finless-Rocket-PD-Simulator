# TVC-Finless-Rocket-PD-Simulator
A custom-built quaternion-based flight sim for a gimballed thrust finless rocket. Original purpose was to test the effect of induced roll on the rocket's trajectory. Gimballed motion controlled by PD structure.
This simulator was built off measurements for a future physical build as follows:

25.4 cm length, 350 grams weight, 5.08 cm diameter.

If you want to use it for your own rocket, be sure to change the file that you use for the motor profile. Also, be sure to do all the calculations for your own center mass, moment of inertia, torque, etc., based on your rocket's mass, length, and mass profiles.


THIS IS NOT INTENDED TO BE A ONE-SIZE-FITS-ALL SIM. It was built for a finless rocket with gimballed torque with the dimensions described above, and also with a mass curve that looks like this:

<img width="389" height="359" alt="image" src="https://github.com/user-attachments/assets/de7ee7dd-dbe2-400a-9f92-bd71b6e6ea5b" />

Of course, integrate only from 0.07 to 0.254. X axis is meters, y axis is kilos. From 0 to 0.07, use the Aero-RCJ file plus the function given in the image to get the mass as a function of time and then integrate as such.


Currently working on adding aerodynamics and putting finishing touches on wind gusts/natural disturbances.

Sensor for gimbal saturation and roll resonance failure built, sensor lag and servo limit still have to be built.
Next update will have aerodynamics and servo specs built in to the sim.
