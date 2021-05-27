# Feature list
* simulation of variable yield explosions
* blast wave simulation in 3 steps (20 psi / heavy damage, 5 psi / medium damage, 1 psi / light damage)
* thermal radiation effects
* nuclear radiation effects, with new UI overlay for affected players
* visual effects including: a fireball, condensation rings, a mushroom cloud, smoke pillars, a dustwave
* crater generation, with vastly improved performance
* burning buildings in the blast area
* huge customizability, easily toggle various effects on or of

# Features in detail

## Variable yields
Similar to the orignal script the range for various effect of the blast is calculated from the yield (in kT of TNT equivalent). You only have to specify the desired yield and the script does the rest. The formulas were created by gathering data from [NUKEMAP](https://nuclearsecrecy.com/nukemap/) and can in theory calculate effects for yield ranging from 0.1 kT to 100 MT with only small errors. In Arma however explosion are often limited by performance. You should be careful with yields exceeding 20 kT, but feel free to experiment.

## Blast wave simulation
The three stages of the blast wave which are simulated consist of:
* 20 psi overpressure, absolutely deadly, leveling every building
* 5 psi overpressure, often lethal, many buidlings collapse
* 1 psi overpressure, not lethal but dangerous, buildings are damaged
The 5 psi and 1 psi blast waves now also include a ragdolling effect, throwing people and vehicles (5 psi only) away from the blast.  