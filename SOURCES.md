# Sources and contribution record

## Personal contributions and project scope

Ibrahim Hasan reports completing a significant portion of the robot's assembly, purchasing the HUSKYLENS and Arducam OwlSight 64MP camera, modifying and mounting those components, taking the robot home, and performing hardware integration and supervised testing.

Courtesy Greeter is a software simulation prototype. Hardware observations for ScoutDog do not validate Courtesy Greeter; that separate prototype has not been run on hardware.

ScoutDog was developed in a team course context. The contribution description above identifies Ibrahim's work without claiming exclusive ownership of the team project.

## Upstream foundations

- [SunFounder PiDog source](https://github.com/sunfounder/pidog): robot drivers and vendor action definitions used by the adapters.
- [PiDog documentation](https://docs.sunfounder.com/projects/pidog/en/latest/): assembly, calibration, examples, and hardware operation.
- [Arducam OV64A40 documentation](https://docs.arducam.com/Raspberry-Pi-Camera/Native-camera/64MP-OV64A40/): upgraded-camera configuration.
- [Raspberry Pi Picamera2](https://github.com/raspberrypi/picamera2): camera capture and streaming.
- [HUSKYLENS Python reference](https://github.com/HuskyLens/HUSKYLENSPython/blob/master/HUSKYLENS/huskylib.py): packet protocol and sensor integration reference.
- [Ollama API](https://docs.ollama.com/api/chat) and [structured outputs](https://docs.ollama.com/capabilities/structured-outputs): local model interface.
- [Qwen3-VL model distribution](https://ollama.com/library/qwen3-vl:2b-instruct): optional stationary image description.
- [Courtesy Greeter source detail](projects/courtesy-greeter/SOURCES.txt): API, calibration, image-format, and example lineage for that project.

Upstream software and models retain their respective licenses. This repository does not redistribute those models or vendor libraries. Project tests and published observations should be interpreted within the limits stated in each project README.
