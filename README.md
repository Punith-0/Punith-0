<img src="assets/wano-ryuo-vest-transparent.webp" width="960" alt="Punith Dewangan. Crimson and gold code rain forms the name beside an illustrated pirate with a flowing Ryuo aura.">

I build software around practical problems, from traffic simulations to campus tools. I like making the logic visible so people can understand what the system is doing and try it themselves.

## Featured projects

| Project | What you can explore |
| --- | --- |
| **[SignalLab](https://github.com/Punith-0/SignalLab)** | Compare a fixed-time traffic signal with a Q-learning controller under the same simulated traffic. Inspect the learned Q-table, try different arrival rates, or use the Python package in a notebook. |
| **[SkillSwap Campus](https://github.com/Punith-0/SkillSwap)** | A campus skill-exchange platform where students can share what they know and connect with peers to learn something new. |
| **[AMBU](https://github.com/Punith-0/AMBU)** | A SUMO simulation project exploring how traffic-signal priority could help an ambulance move through a congested route. |

## Try SignalLab in two minutes

[Open the live simulator](https://punith030.pythonanywhere.com/) or install my first Python package, [`signallab-rl`](https://pypi.org/project/signallab-rl/).

```bash
python -m pip install signallab-rl
```

```python
from signallab_rl import policy_choice

print(policy_choice(2, 4, green="ew"))
```

Give the model two North–South cars, four East–West cars, and a green light for East–West. It returns both Q-values and the learned decision. The [Python quickstart](https://github.com/Punith-0/SignalLab/blob/main/python-package/examples/quickstart.py) runs a complete matched comparison.

## What I work with

**Python** for simulation and analysis · **JavaScript and React** for web interfaces · **Flask and MySQL** for application backends · **SUMO** for traffic experiments

If you try a project and have feedback or find a bug, open an issue in its repository.
