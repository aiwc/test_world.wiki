AI World Cup simulation runs on Webots Robot Simulator. Below explains how to use AI World Cup simulation world for AI development.

- In examples directory, prebuilt C++ executables for Windows (*.exe files) were compiled with Visual Studio 2017's build tools. If the executables are not working, either install runtime library corresponding to Visual Studio 2017 or recompile using cmake and build tool installed in local environment.

### **0. (Python users only) Install required packages**

- In C++ programs, the required libraries are packaged in our repository that C++ users can skip this section.

Two Python packages are required for running Python scripts in examples directory.

1. autobahn (tested with 17.10.1)
2. u-msgpack-python (tested with 2.4.1)
3. twisted (tested with 17.9.0)


### **1. Install Webots Robot Simulator**

Please refer to [How to Install Webots](https://github.com/aiwc/test_world/wiki/Webots-%EC%84%A4%EC%B9%98-%EB%B0%A9%EB%B2%95).

### **2. Run Webots in "Webots Benchmark" mode**

When running Webots, three options are possible: "Registered User", "30 Day Trial", and "Webots Benchmark". AI World Cup simulation uses "Webots Benchmark" option, which allows participants to run AI World Cup simulation without a Webots license. **Please do not modify any files on our simulation system except 'config.json' and sample programs provided in 'examples' directory.** Any modification in other files would invalidate the system and Webots would require a license. If any modification was made by a mistake, please download the system again.

- By default configuration, Webots simulator is set to start the simulation as soon as the world is loaded. Since the configuration file ('config.json') is only read at the beginning of the simulation, it is better to set the default start mode as 'Pause'. Go to Preferences->General and set 'Startup mode' to 'Pause'.

### **3. Run AI World Cup simulation in Webots**

Open 'aiwc.wbt' in 'worlds' directory of AI World Cup simulation. When you 'run'(Ctrl + 2) the simulation, the Referee program begins a game by calling two AI Soccer sample programs as the team AIs.

- For a faster simulation, you can lower the quality of the main view. Go to Preferences->OpenGL and set 'Main 3D view anti-aliasing' to 'off' and check 'Disable shadows' and 'Disable shaders' boxes. Also, instead of 'aiwc.wbt', you can use 'aiwc_simple.wbt' world file where decorative objects (stadium, grass field, etc.) are trimmed off. Visual effects and decorations will not affect the data received by the AI programs.

### **4. You may modify configuration file 'config.json'**

'config.json' file in the root directory of 'test_world' simulation sets some game options and set players. **"executable" and "datapath" paths are the relative paths from the root directory of 'test_world' simulation.**

Fields in "rule" specify the game options (in the official matches, default values will be used):
1. "game_time": the game duration in seconds (default: 300).
2. "deadlock": if set to false, 'Deadlock' rules in [Game Rules](https://github.com/aiwc/test_world/wiki/Game-Rules) are ignored (default: true).
3. "goal_area_foul": if set to false, 'Foul in the Goal Area' rules in [Game Rules](https://github.com/aiwc/test_world/wiki/Game-Rules) are ignored (default: true).
4. "penalty_area_foul": if set to false, 'Foul in the Penalty Area' rules in [Game Rules](https://github.com/aiwc/test_world/wiki/Game-Rules) are ignored (default: true).

Fields in "team_a" and "team_b" specify the AI Soccer players' information:
1. "name": the team's name
2. "executable": the team AI executable path **(this must be specified correctly on both teams to run the simulation)**
3. "datapath": the path where AI can output some files

Fields in "commentator" and "reporter" specify the AI Commentator's and AI Reporter's information, respectively:
1. "name": the commentator/reporter's name
2. "executable": the commentator/reporter AI executable path **(when this field is empty, the simulation runs without the commentator/reporter)**
3. "datapath": the path where AI can output some files **(in v0.5, "datapath" for the commentator/reporter is the relative path from "(test_world root directory)/controllers/supervisor" that "../../" should be added in front of the path to be work as same as "datapath" of AI Soccer players. This will be fixed in the next release)**
