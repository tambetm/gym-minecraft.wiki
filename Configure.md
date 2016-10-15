# Configuration options

These are parameters to `env.configure()` method. While it is possible to call `env.configure()` several times, giving only one parameter each time, it is safer to include all parameters in one call.

## Technical

* **start_minecraft = None** - if True, start Minecraft process automatically. Default False.
* **client_pool = None** - list of Minecraft instances to connect to. The arguments should be list of tuples in form [('127.0.0.1', 10000), ('127.0.0.1', 10001)]. The agent tries all addresses in sequence and uses first free instance. Default is empty, which means [('127.0.0.1', 10000)].
* **max_retries = 3** - how many times to retry initialization of mission (in `env.reset()`) before giving up. Default is 3.
* **step_sleep = 0** - how long to sleep between making action and waiting for observation. Default value 0 seems sensible. NB! `gym-minecraft` always waits for at least one Minecraft tick to occur and ignores video frames sent in meantime.

## Observations
* **videoResolution = None** - resolution for video frames as tuple (width, height). Default is to use video resolution from XML.
* **videoWithDepth = None** - if True, then use video with depth component. Default is to use settings from XML.
* **observeRecentCommands = None** - if True, then recent commands are included in `info` part of observation.
* **observeHotBar = None** - if True, then hotbar state is included in `info` part of observation.
* **observeFullInventory = None** - if True, then inventory state is included in `info` part of observation.
* **observeGrid = None** - include agent surroundings as grid in `info` part of observation. The value should be tuple of (x1, y1, z1, x2, y2, z2), where the curresponding elements are shifts from agent's current location. The corresponding element in `info` is named "grid".
* **observeDistance = None** - include distance to particular point in `info` part of observation. The value should be (x, y, z), i.e. the coordinates of destination. The corresponding element in `info` is named "dist".
* **observeChat = None** - if True, then chat messages are included in `info` part of observation.

## Actions

* **allowContinuousMovement = None** - if True, then allow all continuous movement commands. If list, then allow particular commands listed in this list.
* **allowDiscreteMovement = None** - if True, then allow all discrete movement commands. If list, then allow particular commands listed in this list.
* **allowAbsoluteMovement = None** - if True, then allow all absolute movement commands. If list, then allow particular commands listed in this list. Not supported yet.

By default all actions from XML file are allowed. If any of the above configuration options is used, then XML settings are discarded and only chosen commands are allowed.

## Recording

These mirror `MissionRecordSpec` methods, see [their documentation](http://microsoft.github.io/malmo/0.17.0/Documentation/structmalmo_1_1_mission_record_spec.html).

* **recordDestination = None**
* **recordObservations = None**
* **recordRewards = None**
* **recordCommands = None**
* **recordMP4 = None**

## Other

* **gameMode = None** - either `survival` (default), `spectator` or `creative`. Haven't found much use for these yet.
* **forceWorldReset = None** - if True, then create a new random world at each `env.reset()`. Only meaningful for some worlds, i.e. MinecraftDefaultFlat1-v0, MinecraftTrickyArena1-v0, etc.
