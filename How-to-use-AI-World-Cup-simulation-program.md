AI World Cup simulation runs on Webots Robot Simulator. Below explains how to use 'test_world' simulation world for AI development.

### **1. Install Webots Robot Simulator**

Please refer to [How to Install Webots](https://github.com/aiwc/test_world/wiki/Webots-%EC%84%A4%EC%B9%98-%EB%B0%A9%EB%B2%95).


### **2. Borrow our Webots PRO License**

To run AI World Cup simulation, Webots Robot Simulator PRO license is required. Join [Webots Official Website](https://www.cyberbotics.com/) and send your account email address to [aiwc@rit.kaist.ac.kr](aiwc@rit.kaist.ac.kr) to borrow our PRO license until the AI World Cup main rounds end. We will add your account to our AI World Cup user group.


### **3. Run test_world in Webots**

Run Webots and open either 'aiwc_linux.wbt' or 'aiwc_windows.wbt' based on your operating system in 'worlds' directory of AI World Cup simulator release. When you 'run (ctrl + 2)' the simulation, the Referee program begins a game by calling two AI Soccer sample programs as the team AIs.


### **4. Set which program to be called by the Referee program**

To use the executable AI program you developed, go to the scene tree (ctrl + t) and set either 'teamAexecutable' or 'teamBExecutable' field in 'Referee' node to your executable path. The referee program's current working directory is 'testworld/controllers/supervisor' that the relative path should be set accordingly.


P.S. By default configuration, Webots simulator is set to start the simulation as soon as the world is loaded. Since the field values (i.e. executable paths, etc.) should be managed before starting the simulation, go to Preferences->General and set 'Startup mode' to 'Pause'.

P.S. For faster simulation, you can lower the quality of the main view. Go to Preferences->OpenGL and set 'Main 3D view anti-aliasing' to 'off' and check 'Disable shadows' and 'Disable shaders' boxes.