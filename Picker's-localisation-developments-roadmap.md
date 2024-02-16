# Niko's project
January to June 2024
## Steps

- [x] 1. Collect data with RTK mounted on a robot (see Data Collection below).
- [ ] 2. Use dataset to study the noise and what kind of correction can be performed.
- [ ] 3. Create an interface that allows people to give ground truth input during tracking and set topology constraints (e.g. block a row).
- [ ] 4. Look at the code, re-organise removing magic numbers. Look at the trolley devices, how to use them and what kind of GPS data can we retrieve (e.g. self-assessment of precision).
- [ ] 5. Develop/train a noise correction model (see Noise Correction Inputs).
- [ ] 6. Testing on dataset and simulation.
- [ ] 7. Real-world testing.

## Milestone

- **Noise Correction**. Date: TDB 
- **Interface to constrain the particles**. Date: TBD


## Data Collection
In the polytunnels and in the vineyard (both have a topological map), take the robot with the RTK device (ground truth) and the trolley device on top and collect as much GPS+RTK data as possible.  

Ideally, have two trolley devices on the robot to test whether the noises are similar, and also have additional trolley+RTK devices at the same time in different locations in the polytunnel. This is important to study whether errors are similar at the same time in different location -i.e. given the noise correction of a GPS device, can we perform the same correction to other GPS devices?

Data should be collected at different days and times if possible.

## Input data for noise correction
- Correction learned so far
- Device own estimate of precision, noise...
- Noise observed in other devices in the vicinity
- Ground truth inputs from user:
  1. human actively corrects the exact pose;
  2. human actively corrects just the row in which the robot is operating; 
  3. human indicates only if pose is incorrect (which triggers the system perturbing the particle filter, effectively causing it to reset and hopefully improve estimated pose).
- Information about the topology (i.e. the row is blocked)

# Future
- [ ] Integrate additional sensors, such as bluetooth, wifi mesh, on-board cameras (person detection/recognition), LIDAR (leg detector)...
- [ ] Collect concurrent data of factors that may affect the GPS noise, such as time of day, temperature, satellites connected, pressure, humidity, wind, etc. Use this to learn a prediction model for the noise.
- [ ] Scaling up the localisation to many pickers (optimise/parallelise code) and to large topologies (100 meter rows).