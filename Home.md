Welcome to the Team Sigma UltimateGoal wiki!

# High Level Overview

## Robot components
There are 4 main parts for the robot:
* [drive train]
* [Shooter/indexer]: hold rings and shoot
* [Intake/transfer]: take rings from the ground and transfer to indexer
* [Arm]: pick up/drop off of wobble goals

Each of the components above would need to be prototyped, documented in notebook, programmed and integrated into the robot.

## Program
Besides the 3 components above, the following programming will be needed:

### Autonomous
* Determine how many rings there are and target zone
* Recognizing navigation target on perimeter wall (photos)
* Localization: understanding where is the robot at any given time
  * Configure road-runner (this repo is forked from road-runner-quickstart, which contains instructions)

### Teleop
* Field relative navigation
* Other helpful functions to help driver