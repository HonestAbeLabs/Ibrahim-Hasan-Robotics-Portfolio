# ScoutDog: supervised robot control and observation

ScoutDog integrates a SunFounder PiDog with a HUSKYLENS sensor, an Arducam OwlSight OV64A40 camera, a browser dashboard, and local AI. The problem is to make these components work together while keeping sensor state, motion ownership, and operator controls understandable.

## Approach and architecture

The Raspberry Pi 5 runs a loopback HTTP server and hardware adapters. The dashboard provides camera viewing, sensor modes, direct motion, local AI watch/patrol, and a separate sensor-driven following mode. Motion supervision validates ownership, timing, and control state independently of the language model.

```mermaid
flowchart LR
  Browser[Operator browser] --> Server[Python dashboard server]
  Server --> Control[Command supervisor]
  Control --> Hat[Robot HAT and servos]
  Husky[HUSKYLENS via I2C] --> Server
  Range[Front ultrasonic sensor] --> Control
  Camera[OwlSight via Picamera2] --> Server
  Server <--> Ollama[Local Ollama models]
```

Person following uses HUSKYLENS coordinates directly; it does not ask an LLM to choose every step. Object-recognition ID 1 means the operator-confirmed person category on this configuration, not the identity of an individual. OwlSight and HUSKYLENS have different viewpoints and coordinate systems.

## Results

- Real 1280 x 720 camera streaming and all seven HUSKYLENS mode changes were observed.
- The operator confirmed balanced Stand, tail wag, and corrected head movement.
- Removing intermediate Stand resets improved the observed continuous gait.
- The final following run logged **20 completed forward commands and four completed right curves** before the operator stopped it. Command counts are not measurements of distance, tracking accuracy, or physical gait quality.
- **195 mocked software tests** cover control, motion sequencing, sensor packets, following, local-planner validation, and camera-analysis behavior.
- Camera descriptions remained slow and imperfect; the combined camera-informed watch timed out in its recorded trial.

See [results](results/RESULTS.md) and the [test log](results/unit_tests.txt). These observations cover specific trials, not general reliability.

## Run without a robot

From the repository root, install [`requirements.txt`](../../requirements.txt) in a Python virtual environment. Then:

```sh
cd projects/scoutdog
python3 -m unittest discover -s tests -v
python3 server.py --mode preview --port 8788
```

Open http://127.0.0.1:8788/. Preview imports no physical robot drivers and shows illustrative data. Node.js is optional for `node --check static/app.js`.

## Hardware environment

The observed installation used Raspberry Pi 5, Debian Trixie, Python 3.13.5, PiDog 1.4.0, Robot HAT 2.5.8, and Picamera2 0.3.39. Hardware also requires the system libcamera bindings, `smbus2`, saved servo calibration, the OV64A40 camera overlay, and the connected sensors. Use the vendor's installation instructions for the installed hardware; the software-only requirements file does not install robot drivers.

Optional local AI features use Ollama with `llama3.2:3b` for planning and `qwen3-vl:2b-instruct` for stationary camera descriptions. Models are obtained separately. No cloud API key is needed. Do not run a second process against hardware already controlled by another service.

Read [operation details](OPERATIONS.md) before any supervised hardware run. Starting the server leaves servos uninitialized, but clicking a motion control can initialize and arm them automatically. Hardware operation requires an operator beside the calibrated robot, a clear level floor, and an unplugged charger.

## Data access

No training dataset is required. Unit tests generate synthetic images, packets, and mocked hardware behavior locally. The interface preview uses illustrative measurements. Hardware modes read the attached devices; optional vision sends a single frame to Ollama on the same Pi. This repository does not distribute private camera frames, classroom video, machine addresses, credentials, or raw session records. Published result tables summarize the recorded trials without identifying bystanders.

## Limits and next steps

- Manual/dashboard walking permits missing ultrasonic echoes. A retained close reading or terminal fault still blocks movement, but this is not comprehensive obstacle avoidance.
- After target loss, following can continue searching without a session or cycle-count limit. The operator must remain present and stop it when necessary.
- The front sensor cannot monitor stairs, sides, or rear obstacles. Servo commands do not measure actual position. Software Stop does not remove torque; the power switch is the hardware stop.
- Thermal sensing, mapped navigation, and autonomous recovery are not implemented. Person detection does not prove identity or intent.

Next work should bound target-loss search, improve head support, and measure physical gait and stopping behavior over repeated trials. The main integration lesson is to test each hardware path separately, then verify the combined behavior; passing mocks cannot establish physical performance.

## Contributions and sources

Ibrahim Hasan completed a significant portion of assembly, purchased the HUSKYLENS and upgraded camera, modified and mounted the hardware, and performed supervised hardware integration and testing. Vendor action definitions and drivers are credited in the [source record](../../SOURCES.md). The project was developed in a team course context.
