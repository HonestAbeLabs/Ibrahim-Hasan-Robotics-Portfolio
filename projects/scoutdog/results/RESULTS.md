# ScoutDog results

Recorded hardware observations are from December 8, 2026. The local software tests were rerun from this portfolio copy; their complete output is in [unit_tests.txt](unit_tests.txt). Hardware was not rerun to prepare this repository.

| Check | Observation | What it establishes |
|---|---|---|
| OwlSight camera | Real 1280 x 720 images; configured stream rate 15 fps | Camera integration; no independently measured end-to-end frame rate |
| HUSKYLENS | Seven modes acknowledged; ID 1 confirmed as person | Mode switching and category detection on this setup, not identity recognition |
| Stand, tail, head | Operator confirmed balance, tail wag, and corrected head movement | Specific observed motions; no position-feedback measurement |
| Revised continuous gait | Three completed Brisk cycles plus part of a fourth in a 12-second check; operator reported improvement | Improvement in this trial after removing intermediate Stand resets |
| Final following run | 20 completed forward commands and four completed right curves; operator stopped the run | Logged command completion, pauses, and stop behavior; no tracking-accuracy metric |
| Local AI | Stationary person watch stopped on a real detection; an earlier Normal-speed patrol completed four cycles | Specific bounded watch/patrol behavior, not general autonomous navigation |
| Camera-informed watch | Timed out with no decisions or movement | Experimental integration remains unreliable |
| Software checks | 195 mocked tests passed | Tested software logic; hardware behavior is not simulated comprehensively |

The final follow trial included continued search during absent detections and pauses for near or multiple people. Command completion is not proof that the robot followed the same individual, moved a measured distance, or maintained a smooth gait throughout. No final demonstration video is included in this portfolio.

## Reproduction and evidence

Run `python3 -m unittest discover -s tests -v` from the project folder. Tests use synthetic fixtures and mocks. The hardware observations above summarize contemporaneous command records and operator feedback; raw session records and classroom images remain private. No tracking accuracy, false-positive rate, cooling improvement, stopping distance, or navigation success rate was measured.
