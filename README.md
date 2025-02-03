# evc_design

## Project Structure

- assets
    - stls for battery, router, jetson, standoffs, etc.
- parts
    - custom parts (intended for base and middle plate designs, prob not needed)
- assembly.FCStd: main
- db21j_assembly.FCStd: duckiebot assembly for reference

## Notes

- All assemblies are eyeballed, measure actual dims for designing base plate.
- db21j blender files from [here](https://github.com/duckietown/gym-duckietown/tree/master/gym_duckietown/meshes) and [here](https://github.com/duckietown/dt-ros-commons/tree/daffy/packages/duckietown/urdf/meshes/duckiebot/DB21M).
- Battery dims: 62 x 100 x 24.5 mm, from [store page](https://get.duckietown.com/products/duckiebattery)
- Wheel dims might be wrong. Caster wheel standoff will be adjusted depending on what the actual wheel dims are.

### Possible design choices

#### Two plate
- Similar to db21, baseplate holds the battery (and router), middle plate holds the jetson, no need for top plate.
- Camera mount can be mounted on the middle plate.

#### Single plate
- Same layout of jetson, battery and router.
- Skip the middle plate, and mount the jetson using standoffs.
- Camera mount will require additional mounting point.

Regardless of these two, baseplate will require:
- Mounting points for motor
- Mounting points/holes for TOF and IMU sensors.
- Holes for: standoffs (either middle plate or jetson standoffs), caster wheel standoffs

## To-dos

- [ ] parts
  - [x] camera mount: reused from db21
  - [x] battery: box based on dims from store page
  - [x] ~router~ : using a similar model, dims might be off
  - [x] caster wheel: using an open model, dims might be off
  - [x] ~hat~: left enough space, check dims
  - [x] jetson nano: cooling fan not included

  - [ ] baseplate
  - [ ] middle plate?

