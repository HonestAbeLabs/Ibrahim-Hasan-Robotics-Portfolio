# Ibrahim Hasan | Robotics Portfolio

**ITAI 2374 - Applied AI and Robotics | December 2026**

I am an Applied AI and Robotics student working with Raspberry Pi robotics, embedded sensors, computer vision, and local language models. This portfolio documents my hardware assembly and integration work, software components, and supervised testing.

## Featured projects

| Project | Problem and approach | Evidence |
|---|---|---|
| [ScoutDog](projects/scoutdog/README.md) | Integrate an upgraded camera, HUSKYLENS, browser controls, and local AI on a PiDog | Real hardware observations, command-log summaries, and 195 mocked software tests |
| [Courtesy Greeter](projects/courtesy-greeter/README.md) | Gate a bounded tail greeting on a centered green card, distance, and fresh sensor data | 30 software tests and a synthetic simulation; this build has not been run on hardware |

## My contribution

I completed a significant portion of the robot's assembly. I took the robot home to continue development, purchased the HUSKYLENS and Arducam OwlSight 64MP camera, modified the robot to fit the upgraded hardware, and mounted the components. I continued integration and supervised testing to bring the camera, sensors, controls, and robot behaviors into operation.

The larger class project involved a team; the contributions above describe my own work. SunFounder and other upstream projects supply the underlying drivers and libraries.

## Skills and technologies

- Robot assembly, component mounting, and physical integration
- Raspberry Pi 5, Robot HAT, I2C, CSI cameras, and HUSKYLENS
- Python, browser interfaces with HTML/CSS/JavaScript, and HTTP services
- Picamera2, camera configuration, local Ollama inference, and sensor-driven control
- Mocked unit tests, command logging, fault handling, and supervised hardware observation

## Reproduce the software checks

Python 3.10+ supports the software-only checks; the hardware installation used Python 3.13.5. From the repository root:

```sh
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
(cd projects/scoutdog && python3 -m unittest discover -s tests -v)
(cd projects/courtesy-greeter && python3 -m unittest -v test_greeter.py)
python3 projects/scoutdog/server.py --mode preview --port 8788
```

Open **http://127.0.0.1:8788/** for the interface-only preview. Preview mode uses illustrative sensor values and does not connect to a robot. See each project README for hardware prerequisites, data notes, results, and limitations.

## Lessons and next steps

Hardware integration required attention to camera overlays, mounting orientation, head load, and sensor coordinate systems. Motion testing also exposed a distinction between completing servo commands and producing a smooth gait: removing the intermediate Stand reset improved continuous walking in the observed test. Sensor freshness and explicit stop conditions matter even when a language model selects an action.

Next steps are repeated measured gait trials, better head-load support, stronger handling of missing range measurements, and bounded search behavior. The current prototype does not establish reliable autonomous navigation, person identity tracking, or unattended operation.

## Contact and sources

- [GitHub profile and contact](https://github.com/HonestAbeLabs)
- [Applied AI coursework collection](https://github.com/HonestAbeLabs/applied-ai-coursework-2026)
- [Sources and contribution record](SOURCES.md)
- [ScoutDog results and evidence boundaries](projects/scoutdog/results/RESULTS.md)

This repository presents selected work and its evidence. Separate live demonstrations and other course assignments have their own requirements.
