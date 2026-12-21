# CLAUDE.md

## What this is

Dataset collector for **CognitiveDrone: A VLA Model and Evaluation Benchmark for Real-Time
Cognitive Task Solving and Reasoning in UAVs** (IROS 2026, arXiv 2503.01378). A ROS 1 Noetic +
Gazebo 11 workspace that spawns three gates with labels (celebrity faces, people patterns,
animals, logos, letters, digits, food, math) and moves a camera drone along a spline to the
gate with the correct answer, recording 256x256 frames, 4D actions (dx, dy, dz, yaw change)
and poses. The same scene drives the CognitiveDroneBench goal-reaching loop. The VLA model
itself (OpenVLA-7B + LoRA) and its training code are not in this repository, and no weights
are released (only the dataset, on Hugging Face `ArtemLykov/CognitiveDrone_dataset`).

## Layout

- `Dockerfile`, `docker-compose.yaml`, `doc/` — upstream container (px4io/px4-dev-ros-noetic +
  ArduPilot source) and manual setup notes (GUI via X11).
- `catkin_ws/src/drone_sim/` — the ROS package:
  - `launch/launch_world.launch` (world `iris_arducopter_runway_drone.world`, drone
    `iris_camera_copy`, 1024x768 camera, ArduPilot plugin) and `launch/launch_world_drone.launch`
    (world `iris_arducopter_runway.world`, static `iris_camera`, 256x256 camera: the paper's
    image size); `launch/record.launch` runs `scripts/spawn_model.py`.
  - `scripts/spawn_model.py` — `SpawnerModels`: reads `<DATA>/<Category>/<Type>.json` (prompt,
    options, correct gate, gate size/shape/colour), moves gates, rewrites
    `models/label_{1,2,3}/model.sdf` mesh URIs in place, respawns labels, then calls the mover.
  - `scripts/camera_move.py` — `SpawnerCamera`: spline trajectory recorder; writes
    `recorded_dataset/<Category>/<Type>/<datetime>/{data.csv,images/,setup.json}`.
  - `scripts/camera_move_bench.py` — `BenchCamera`: closed-loop goal reaching at 20 Hz with
    0.1 m steps, logs SUCCESS (< 1 m from the correct gate) / FAIL (> 10 m) to
    `goal_reaching_log.csv`. `spawn_model.py`'s `__main__` currently runs this one.
  - `scripts/gates_move.py` — `SpawnerGates`: 3 sets of 18 gates, background models from
    `droneVLA_dataset/Backgrounds` (folder not in the repo).
  - `objects_tasks/scene_setup.csv` — gate/label/math poses (gates at (4,4), (5,0), (4,-4)).
- `model_for_data_collection/` — task JSONs (500 per type; Math_desk 166) and label meshes (.dae).
- `Validation/` — benchmark task JSONs and 218 recorded reference episodes (authors' output).
- `eval_after_reasoning/` — the same validation JSONs rewritten with simpler prompts (R1 module).
- All paths are hard-coded to `/home/sim/ardupilot_docker/...`.

## Docker (replication)

```bash
docker build -t cognitivedrone:demo -f docker/Dockerfile.demo .
docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void cognitivedrone:demo
```

The upstream `Dockerfile` no longer builds (expired ROS apt key); `docker/Dockerfile.demo` is
standalone on the same pinned base image. `docker/demo/run_demo.bash` uses the base image's Xvfb and starts `launch_world_drone.launch gui:=false` (256x256
world), then `docker/demo/collect_demo.py` imports the unmodified upstream classes and runs
`recording_json()` with the recorder and with the benchmark loop on the first N tasks of each
type (`DEMO_TASKS`). `docker/demo/check_dataset.py` checks every recorded episode (header,
rows == images, 256x256 non-blank images, 45–75 rows, final position within 0.65 m of the
correct gate; thresholds from the 218 bundled reference episodes, which all pass it).
