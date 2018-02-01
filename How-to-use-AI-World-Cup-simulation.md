AI World Cup simulation runs on Webots Robot Simulator. Below explains how to use 'test_world' simulation world for AI development.

### **1. Install Webots Robot Simulator**

Please refer to [How to Install Webots](https://github.com/aiwc/test_world/wiki/Webots-%EC%84%A4%EC%B9%98-%EB%B0%A9%EB%B2%95).


### **2. Borrow our Webots PRO License**

To run AI World Cup simulation, Webots Robot Simulator PRO license is required. Join [Webots Official Website](https://www.cyberbotics.com/) and send your account email address to [aiwc@rit.kaist.ac.kr](aiwc@rit.kaist.ac.kr) to borrow our PRO license until the AI World Cup main rounds end. We will add your account to our AI World Cup user group.


### **3. Run test_world in Webots**

Run Webots and open either 'aiwc_linux.wbt' or 'aiwc_windows.wbt' based on your operating system in 'worlds' directory of AI World Cup simulator release. When you 'run (ctrl + 2)' the simulation, the Referee program begins a game using two AI Soccer sample programs as the team AIs.


### **4. Set which program to use at Referee node**

작성한 AI 축구 프로그램을 팀 AI로 사용하려면 Scene Tree(Ctrl + T)의 'Referee' Node의 'teamAExecutable' 혹은 'teamBExecutable' Field에 Compile한 프로그램의 Path를 지정하면 Referee가 시뮬레이션 시작 시 해당 프로그램을 실행시킵니다. Relative Path는 'test_world/controllers/supervisor' 폴더 기준입니다.

P.S. Webots Simulator는 설치 시 Default로 Webots 실행 시 시뮬레이션 진행 모드가 되도록 설정되어 있습니다. 시뮬레이션을 시작하기 전에 프로그램 Path 설정 등을 하기 위해 Preferences->General 탭에서 'Startup mode'를 'Pause'로 해 두면 Webots 실행 시 시뮬레이션이 자동으로 시작하지 않습니다.

P.S. 시뮬레이션 속도 향상을 위해 사람이 보는 Main View 화면의 화질을 낮출 수 있습니다. Preferences->OpenGL 탭에서 'Main 3D view anti-aliaing'을 'Off'로 설정하고, 같은 탭의 'Disable shadows', 'Disable shaders' 박스에 체크하면 시뮬레이션 속도가 향상됩니다.