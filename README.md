# luxtac-isaacgymenvs

IsaacGymEnvs with the TacSL tactile simulation, as used by
[LuxTac-Sim](https://github.com/AdeeshDesai/LuxTac-Sim).

## Installation

Install through LuxTac-Sim; its `install.sh` clones this repository and sets everything up.

To install on its own, set up the IsaacGym TacSL build first, then:

```bash
pip install -e .
```

## License

Based on NVIDIA [IsaacGymEnvs](https://github.com/isaac-sim/IsaacGymEnvs) and
[TacSL](https://arxiv.org/abs/2408.06506). See `LICENSE.txt` and `assets/licenses/`.

## Citing

```bibtex
@misc{makoviychuk2021isaac,
  title   = {Isaac Gym: High Performance GPU-Based Physics Simulation For Robot Learning},
  author  = {Viktor Makoviychuk and Lukasz Wawrzyniak and Yunrong Guo and Michelle Lu and Kier Storey and Miles Macklin and David Hoeller and Nikita Rudin and Arthur Allshire and Ankur Handa and Gavriel State},
  year    = {2021},
  journal = {arXiv preprint arXiv:2108.10470}
}

@article{akinola2024tacsl,
  title   = {TacSL: A Library for Visuotactile Sensor Simulation and Learning},
  author  = {Iretiayo Akinola and Jie Xu and Jan Carius and Dieter Fox and Yashraj Narang},
  year    = {2024},
  journal = {arXiv preprint arXiv:2408.06506}
}
```
