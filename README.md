# Perceptual Symbols in Minecraft

A computational model of Lawrence Barsalou's **Perceptual Symbol Systems** (1999) built in Minecraft. In this project, an agent is able to learn concepts from raw sensorimotor experience alone, without the use of any block IDs, labels, or other extraneous symbols. Through the use of simulators, the agent is able to "imagine" by reenacting certain sensations associated with a concept. For example, the concept of a "zombie" enemy. When the agent hears just the groan of the zombie, it is able to recreate what the zombie looks like, how it feels to fight, and the effects on its body.

This is just a proof of concept I built for fun, just to see if the Perceptual Symbol System could be implemented like this. I chose to use Minecraft as my virtual environment because of my familiarity with it and its inner workings, as well as its innate simplicity. Plus, its gameplay lends itself to the labeling of several rudimentary senses:

**Sight**: The screen itself as the agent navigates the world.

**Hearing**: The sounds the environment produces in the game 

**Touch**: Measured through the amount of contact while hitting or using something. For example, a log block takes ~3 seconds to break while a stone block takes ~7.

**Interoception**: Internal feelings like health, hunger, and oxygen.

**Proprioception**: Sensing if the agent is moving, the angle of the camera, and whether the agent is on ground or in water.

A separate neural network is trained for each sense, so the agent learns sensorimotor features of its experiences individually. Then, a simulator binds what these networks learned through a shared space, which is what allows one sense to evoke the rest. This linked system is the agent's version of a concept.



![Vision imagined from sound alone](figures/imagined_from_sound_run1.png)

*Each row is a category. "seen" is what the agent actually saw in one event (its vision representation, decoded). The other columns are what the model imagines seeing when it is given **only the sound** of four held out events. This example is from an earlier run. The results below are from the final 400 episode dataset.*

## The idea

In his original 1999 paper, Barsalou proposed that aspects of what we experience are recorded as perceptual symbols. For example, when we eat an apple, sensory areas of our brain fire in particular patterns: one in the visual cortex as we see its red color, another in the auditory cortex as we hear the crunch of a bite, etc. The brain keeps a partial record of each pattern, and those records are perceptual symbols. Traditionally, concepts were thought of as amodal symbols, which, like words, are arbitrarily linked to whatever they are referencing. The word 'red' only evokes the color because we've learned to associate the string of 'r', 'e', and 'd' with it. In contrast, perceptual symbols aren't arbitrary. They represent whatever they're associated with because they stay in the format of the sense they came from.

Through these perceptual symbols, concepts can be described as a structure Barsalou termed a simulator. After many encounters with apples, we gain many different perceptual symbols about them: how they look from different angles, their different colors, their different tastes. Over time, these perceptual symbols become organized and linked across the senses, so that one can bring back the others. This organized system is the simulator, and according to Barsalou, it is the concept itself. When we think of an apple, it's not a dictionary definition that comes to mind. Instead, it's a reenactment of its features, drawn from many different encounters and shaped by the situation we're in. Each of these reenactments is called a simulation. For example, hearing the crunch of a bite might bring back an apple's taste and color.

This project builds these same pieces in Minecraft, with an agent that forms its own perceptual symbols and simulators from raw experience.

| Barsalou's construct | Project Equivalent |
|---|---|
| Perceptual states | One neural network per sense: vision, sound, touch, interoception, proprioception |
| Selective attention | A crop around the crosshair, where the agent is looking and acting |
| Perceptual symbols | Each sense's learned representation of an event |
| Convergence zones | A shared space inside a separate neural network, where the representations from each sense become linked |
| Simulator | The trained system linking all five senses, which can reenact any of them from any other. This is the agent's version of a concept |
| Simulation | A reenactment of an experience given a sensory input |

The agent itself never receives any symbols or labels. The labels below are only for our interpretation.



![What the agent sees](figures/what_the_agent_sees.png)



## Main results 

The data comes from 400 episodes. In each episode, a flat arena was constructed with logs, stone, a pool, a cow, and a zombie placed in random locations. A script was used for the agent to visit and interact with these objects in a random order, while we record everything it senses and does. Once it finishes interacting with all the objects, the world resets and the arena is rebuilt.

Each episode is roughly 2 minutes of in-game time, and contains around a dozen events: hitting a log, diving into the pool, fighting the zombie, eating beef, and so on. From 400 episodes, around 4,750 events were collected. Every 5th episode was set aside before training for testing.

After training all the networks, we test the simulator system by presenting it an event from one of the episodes we set aside, like a zombie fight. All the senses in this event are hidden except for one, like sound. From this one sense, the simulator generates the rest of the senses. This process is repeated for each sense for every event in the held out episodes.

To grade the results, a separate classifier was trained on the real representations from the training episodes, each with its label. For example, the vision network's representation of a log, a compressed version of what the agent saw, was labeled "log." Then it was given the representations the simulator recreated for each held out event, and named which category each one belonged to, such as log, stone, water, cow, or zombie. Each guess was checked against what the event actually was. With seven categories, randomly guessing would mean that it would be correct only 14% of the time.


* **From sound alone**, the model is able to imagine the right category for visual appearance 82% of the time, and the right hardness for logs versus stone 75% of the time (chance is 50%).
* **Bodily consequences are also reenacted:** from sound alone, the model is able to imagine its health dropping from a zombie 88% of the time, and the hunger relief from eating beef 88% of the time.

* **The interoceptive signals from a zombie fight alone cause the model to reenact the visual of a zombie 80% of the time.** 


* **Simulations are general, not specific**. Across all the senses, the model reproduces an amalgamation of all events it experienced in a category, rather than the specific event. For example, an imagined zombie fight looks like zombie fights in general, not the one that actually happened.

* **The agent creates categories based on action and bodily consequence, rather than material.** Every event was projected as a point in state space, to see how the agent organizes its experiences. Interestingly, it clustered events around categories like "things you hit", "things you fight", "water you swim in", and "eating" first. Log and stone stay mixed, even at 12 clusters.

* **An unsupervised "harm" cluster** groups zombie attacks with drowning through their shared loss of health. This cluster could possibly be a seed of the abstract concept of "harm" grounded in interoception.


![The convergence zone](figures/convergence_zone_map.png)

Details, tables and caveats: [docs/RESULTS.md](docs/RESULTS.md).

## Pipeline

The code is being cleaned up and will be added soon. The table below describes what each step does.

| Step | Script | What it does |
|---|---|---|
| 1 | `step1_env_check.py` | Checks that Minecraft runs through CraftGround |
| 2 | `step2_collect.py` | Main script used to make the agent visit targets in the arena and record everything it senses and does |
| 2 | `step2_check.py`, `step2_summary.py` | Checks the events of one episode, or summarizes all of them |
| 3 | `step3_patch_sound.py` | Patches CraftGround to report the exact sounds the game plays |
| 3 | `step3_render_audio.py` | Renders in-game sounds as spectrograms |
| 4 | `step4_build_events.py` | Cuts recordings into interaction events using only what the agent itself can sense, such as starting to touch something, entering water, or losing health |
| 4 | `step4_leak_check.py` | Checks that the agent's actions do not reveal the category |
| 5 | `step5_encoders.py` | Trains neural networks for each sense. CNNs for vision and sound, and RNNs for touch, interoception and proprioception |
| 8 | `step8_simulators.py` | Binds the senses through a shared convergence zone; tests reenactment |
| 8 | `step8_report.py`, `step8_map.py` | Creates the visuals and the unsupervised cluster map |



## Requirements

**Hardware**

* GPU: an NVIDIA GPU with CUDA support. Tested on an RTX 2060 (6 GB).
* Disk space: about 20 GB free. The 400 recorded episodes take about 14 GB.

**Software**

* Windows 11. The batch files only run on Windows.
* Minecraft: Java Edition. You need to own it. CraftGround downloads the game itself on first launch.
* Miniconda, for the Python environment.
* Visual Studio (Community or Build Tools) with the Desktop development with C++ workload. CraftGround compiles a small C++ part the first time it runs.
* PyTorch with CUDA, installed separately (see below).

## Running it

These instructions will apply once the code is uploaded.

Setup on Windows, including fixes for common CraftGround build problems, is in [docs/SETUP_WINDOWS.md](docs/SETUP_WINDOWS.md). In short, from the x64 Native Tools Command Prompt for Visual Studio:

```
conda env create -f environment.yml
conda activate pss
pip install torch --index-url https://download.pytorch.org/whl/cu126
python step1_env_check.py
python step3_patch_sound.py
run_all.bat
```

`run_all.bat` runs every step in order, and `run_rest.bat` runs everything after collection. Collecting 400 episodes takes about 1.5 hours, and everything after collection takes under an hour on an RTX 2060.

**Data is not included.** The recordings contain Minecraft game content, which is not redistributed here. The pipeline regenerates everything.

## Status and next steps



* **Lesion tests:** damage one sense's network and see how it affects the simulation. The Perceptual Symbol Systems theory predicts that if touch is damaged, as an example, it would just erase the knowledge of an object's hardness without affecting its visual appearance.
* **Amodal comparison:** answering questions by reading from the convergence zone directly without simulating. Combined with the lesion tests, this shows whether the agent's knowledge depends on being able to simulate the sense it belongs to, for example whether it can still tell that stone is hard once its touch network is damaged.
* **Language:** bind labels to the existing simulators, and see if the agent is able to recreate the visuals of an event from the word alone. While a single object like "log" may be easy, can it simulate a phrase like "fight zombie"?

* **Motivation:** replace the scripted controller with one driven by the body's internal needs, like avoiding pain and relieving hunger, that uses its simulators to predict what each of its actions will lead to. For example, hearing a zombie would cause the simulator to reenact the agent's health dropping, and the agent would move away.

## Acknowledgments

* Lawrence W. Barsalou, *Perceptual symbol systems*, Behavioral and Brain Sciences, 1999.
* [CraftGround](https://github.com/yhs0602/craftground) for the Minecraft environment. `step3_patch_sound.py` edits a local install of it, and CraftGround's own code is not included in this repository.
* Sutter, Daunhawer and Vogt, *Generalized Multimodal ELBO* (MoPoE), whose product of experts idea the simulator follows.

## License

Code: MIT (see [LICENSE](LICENSE)). Minecraft is a trademark of Mojang; this project is not affiliated with Mojang or Microsoft.
