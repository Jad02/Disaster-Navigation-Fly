# Fly-Brain-Inspired Disaster Navigation

An experimental rescue-navigation project for the Petoi Bittle. It combines a
multisensory simulation in Flydeck with a camera-guided robot workflow so a
training team can develop and compare navigation policies before hardware
trials.

<!-- Replace with the public YouTube URL when available. -->
**[Watch the demo](YOUTUBE_URL)**

**Award:** 2nd place at the Fly Brain & Tiny Machines hackathon.

## Project overview

The robot is asked to find a caller while navigating around an obstacle. The
simulation models a help call, a target odor to follow, a hazard odor to avoid,
and five distance rays for obstacle sensing. The environment can be played in
Flydeck or used headlessly to evaluate a Python policy across repeatable courses
and seeds.

The camera-rescue course connects this environment to a Bittle workflow. The
camera supplies the target bearing, and the spoken “Help” command starts the
rescue behavior. Since the demo does not use a physical maze, the laptop
provides the virtual obstacle distances and odor readings to the controller.
The robot estimates its course position from measured walking bursts and IMU
heading, so that estimate needs calibration on the demo floor.

## What it includes

- Flydeck courses for manual play, sensor experiments, and policy evaluation.
- Simulated stereo help-call levels, target odor, hazard odor and exposure, and
  five obstacle-distance rays.
- A Python environment and evaluator for comparing policies on consistent
  courses and seeds.
- A camera-rescue course with a fixed start and a target one meter ahead.
- Bittle firmware support for camera target results and an onboard rescue
  decision step, with the laptop supplying the course’s virtual sensors.

## Run the simulation

This project currently lives in the Flybrain workspace, which contains its
shared packages. From the workspace root:

```powershell
uv sync
uv run flydeck
```

In Flydeck, select **Disaster navigation**, enable **Try in simulator**, and
start the demo. For headless policy evaluation, place your policy in an
importable Python module and run:

```powershell
uv run disaster-navigation --evaluate --layout "Final demo" --policy team_policy:make_policy --seeds 0 1 2 3
```

See the [full simulator and hardware guide](demos/disaster-navigation/README.md)
for setup, sensor definitions, course layouts, and policy inputs.

## Hardware status

The camera-rescue firmware and host interface are implemented in the project.
Before a live run, the team still needs to verify the exact Bittle board and
camera, calibrate stride, turn direction, and body clearance, then rehearse the
course with the robot. The virtual wall and odor are simulated inputs; the
camera does not perceive a physical wall in this setup.

## Team and acknowledgments

This was developed as a team project across simulation, hardware, and training
and control work. The navigation environment adapts the ROS Navigation2
TurtleBot3 map for one training course; see its
[map license and attribution](demos/disaster-navigation/src/disaster_navigation/maps/LICENSE-Nav2.txt).

The workspace is distributed under the
[PolyForm Noncommercial License 1.0.0](LICENSE.md). Preserve the required
copyright notice and license if redistributing source from the workspace.
