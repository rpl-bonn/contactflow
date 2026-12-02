# ContactFlow: A video action conditioning that transfers across embodiments

Contact Flow is the trajectory of the 3D contact points between an actor and an object: one action for human hands and robot grippers. ContactFlow is a Wan-based, action-conditioned video world model for robot manipulation that is conditioned on Contact Flow. Trained on human and robot video, it transfers zero-shot across embodiments, to robots, scenes and objects that it did not see in training.

[Paper on arXiv (2607.26579)](https://arxiv.org/abs/2607.26579) · [PDF](https://arxiv.org/pdf/2607.26579) · [Project page](https://rpl-bonn.github.io/contactflow/) · [Hugging Face paper page](https://huggingface.co/papers/2607.26579)

Sami Azirar, Enrico Pallotta, Jan Nogga, Jürgen Gall, Sven Behnke, Hermann Blum. University of Bonn and Lamarr Institute.

## Code and model weights

The code and the model weights are coming and will be released in this repository. Today the repository holds the project page and its result videos.

## How ContactFlow works

A contact point lies on the actor and on the object at the same time. ContactFlow therefore extracts Contact Flow in the same way from human hand-object videos and from robot videos. It leaves out the appearance and the kinematics of the actor. For a robot, Contact Flow is computed from the gripper geometry and a planned end-effector trajectory, so the same signal is available at inference.

The video world model is Wan, conditioned on Contact Flow. The paper tests it with Wan 2.1 14B and with Wan 2.2 5B and 14B. It is trained on human and robot interaction video from DROID, Taste-ROB, TACO, OakInk and LIBERO. From the first frame and a Contact Flow, it predicts the video of the interaction.

ContactFlow is used in a propose-imagine-verify-act pipeline for robot planning. A policy proposes a trajectory, and the world model generates the video of its outcome. A vision-language model checks that video before the robot executes the trajectory.

## Results in the paper

- On 25 held-out DROID clips, ContactFlow is compared with published video world models, among them Kinema4D, Ctrl-World and TesserAct (Table 1 of the paper).
- On four datasets that are not in the training data (RLBench, GenieSim, EgoDex and AgiBot), the same model runs without per-dataset adaptation. These sets show new embodiments, scenes and rendering styles (Table 2).
- The paper tests the pipeline on a real Franka Panda in 10 tabletop pick-and-place scenarios that are not in the training data. With Wan 2.2 14B, the world model predicts the real outcome correctly in 8 of 10 cases. The π0.5 policy deployed directly, without this check, has no successful run.

## Limitations

The world model captures interaction outcomes more faithfully than the underlying physics, which is enough for verification. Inference is far from real time. Contact quality depends on camera calibration, metric depth and the SAM 3 masks, so the method assumes a calibrated exocentric camera with reliable depth.

## Citation

~~~bibtex
@article{azirar2026contactflow,
  title   = {ContactFlow: A video action conditioning that transfers across embodiments},
  author  = {Azirar, Sami and Pallotta, Enrico and Nogga, Jan and Gall, J{\"u}rgen and Behnke, Sven and Blum, Hermann},
  journal = {arXiv preprint arXiv:2607.26579},
  year    = {2026}
}
~~~
