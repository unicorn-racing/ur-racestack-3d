# Notices

Imported on 2026-12-04 from [HMCL-UNIST/unicorn-racing-stack](https://github.com/HMCL-UNIST/unicorn-racing-stack), branch
`ros1_3d`, commit 89eb304, with the lab's permission: the 3D stack of UNICORN Racing (HMCLab, UNIST), 1st place at the
ICRA 2026 RoboRacer competition. The history is not imported. The repository is MIT (`LICENSE`); parts from other projects
keep their own licenses:

| What | From | License |
|---|---|---|
| The stack's structure and many nodes | [ForzaETH/race_stack](https://github.com/ForzaETH/race_stack) (`README_eth.md`, `INSTALLATION_eth.md`) | MIT, Copyright (c) ForzaETH |
| `planner/gb_optimizer/src/global_racetrajectory_optimization`, `planner/2.5d_gb_optimizer/src/global_racetrajectory_optimization` | TUM global_racetrajectory_optimization | LGPL-3.0 (`LICENSE` in those folders) |
| `f110_utils/libs/FBGA` | FBGA | MIT (its `LICENSE`) |
| `f110_utils/libs/ccma` (submodule) | [ForzaETH/ccma](https://github.com/ForzaETH/ccma) | MIT |
| `sensors/blink` | blink(1) ROS driver | its `LICENSE` |
| `planner/3d_gb_optimizer` (submodule) | [unicorn-racing/ur-globalplan-3d](https://github.com/unicorn-racing/ur-globalplan-3d) | MIT |

Moved out of this repository (ROS 1 versions on a `ros1` branch of the org's driver repositories): `sensors/vesc`
→ [unicorn-racing/vesc](https://github.com/unicorn-racing/vesc/tree/ros1), `sensors/livox_ros_driver2` →
[unicorn-racing/livox_ros_driver2](https://github.com/unicorn-racing/livox_ros_driver2/tree/ros1), `sensors/elrs_joy` →
[unicorn-racing/ur-elrs-joy](https://github.com/unicorn-racing/ur-elrs-joy/tree/ros1).

Submodules from the same team (MIT): `state_estimation/TDF-Loc` = [unicorn-racing/TDF-Loc](https://github.com/unicorn-racing/TDF-Loc)
and `perception/RA-Track` = [unicorn-racing/RA-Track](https://github.com/unicorn-racing/RA-Track), forks of the authors' public
repositories; their own LICENSE and credits apply.

Not included: `state_estimation/GLIL_unicorn_racing` (GLIL, the localization the launch files still use) and
`perception/2.5d_detection` (the older detection, `ra_imm`) are separate repositories that are not public.
