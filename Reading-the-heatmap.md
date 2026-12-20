## How 30 positions become one image

The simulator models echoes at 30 antenna positions along a line. For each candidate point in the image, back-projection accounts for the expected travel distance at each position and combines the echoes. Contributions that align reinforce one another and form a peak.

![Simulated reconstruction with two target markers at 90 by 250 and 215 by 290 millimeters](https://raw.githubusercontent.com/SknyP3t3/SKNY-LABS-Microwave-SAR-Scanner-Rail-sknyRF-/main/sar_sim_5800mhz.png)

## Check the reference example

1. Find the two green circles. They mark the locations supplied to the simulation.
2. Look for a nearby intensity peak at each marker. The first target is at (90, 250) mm and the second at (215, 290) mm.
3. Compare the terminal distances with the reference run, which reports roughly 5–8 mm between the target locations and nearby peaks.

These distances describe one synthetic example. They do not establish physical scanner accuracy or the minimum separation needed to distinguish two objects.

**Why is the travel 290 mm?** There are 29 intervals between 30 stops. At 10 mm per interval, the first and last measurements are 290 mm apart. The assembled rail with stands is longer at 342 mm.

[Run your own simulation](https://github.com/SknyP3t3/SKNY-LABS-Microwave-SAR-Scanner-Rail-sknyRF-/wiki/Simulator)
