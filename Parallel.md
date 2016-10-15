# Running permanent Minecraft process in background

Firstly you have to figure out the folder where `minecraft_py` installed Malmo. This is printed out when you launch the environment with at least INFO logging level. 

```
[2016-10-15 15:53:19,692] Starting Minecraft process: /home/tambet/code/minecraft-py/minecraft_py/Malmo/Minecraft/launchClient.sh -port 10000
```

Then you just have to run the same command in other window.

In your agent code skip the `start_minecraft=True` and it will connect to existing Minecraft instance.

```
import gym
import gym_minecraft

env = gym.make('MinecraftBasic-v0')
env.reset()

done = False
while not done:
        env.render()
        action = env.action_space.sample()
        obs, reward, done, info = env.step(action)

env.close()
```