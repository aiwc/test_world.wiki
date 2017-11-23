AI World Cup의 시뮬레이션은 Webots Robot Simulator 프로그램 상에서 동작합니다. AI 개발을 위한 test_world 사용법은 다음과 같습니다.

### **1. Webots Robot Simulator를 설치**

[Webots 설치 방법](https://github.com/aiwc/test_world/wiki/Webots-%EC%84%A4%EC%B9%98-%EB%B0%A9%EB%B2%95) 페이지를 참고해 설치를 진행합니다.

### **2. Webots PRO 라이센스를 대여**

AIWC 시뮬레이션을 사용하기 위해서는 Webots Robot Simulator PRO 라이센스가 필요합니다. [Webots 공식 홈페이지](https://www.cyberbotics.com/)에서 회원가입 후 계정 Email 주소를 [aiwc@rit.kaist.ac.kr](aiwc@rit.kaist.ac.kr)를 통해 PRO 라이센스를 요청하시면 AIWC 라이센스 담당자가 해당 계정을 AIWC에서 보유하고 있는 라이센스 사용 그룹에 추가해 드릴 것입니다.


### **3. Webots로 test_world를 실행**

본 Repository에서 다운받을 수 있는 AIWC 시뮬레이터 파일 중 'aiwc_linux.wbt'와 ‘aiwc_windows.wbt’ 파일이 Webots 시뮬레이션 World 파일입니다. Webots에서 OS에 맞는 ‘.wbt’ 파일을 로드합니다. 시뮬레이션을 진행(Ctrl + 2)하면 Referee 프로그램이 'skeleton-cpp'와 'random_walk' 두 AI 축구
 예제 프로그램을 팀 AI로 실행시켜 경기를 진행하게 됩니다.


### **4. TestReferee에서 AI 축구 프로그램을 지정**

작성한 AI 축구 프로그램을 팀 AI로 사용하려면 Scene Tree(Ctrl + T)의 'TestReferee' Node의 'teamAExecutable' 혹은 'teamBExecutable' Field에 Compile한 프로그램의 Path를 지정하면 Referee가 시뮬레이션 시작 시 해당 프로그램을 실행시킵니다. Relative Path는 'test_world/controllers/supervisor' 폴더 기준입니다.

P.S. Webots Simulator는 설치 시 Default로 Webots 실행 시 시뮬레이션 진행 모드가 되도록 설정되어 있습니다. 시뮬레이션을 시작하기 전에 프로그램 Path 설정 등을 하기 위해 Preferences->General 탭에서 'Startup mode'를 'Pause'로 해 두면 Webots 실행 시 시뮬레이션이 자동으로 시작하지 않습니다.

P.S. 시뮬레이션 속도 향상을 위해 사람이 보는 Main View 화면의 화질을 낮출 수 있습니다. Preferences->OpenGL 탭에서 'Main 3D view anti-aliaing'을 'Off'로 설정하고, 같은 탭의 'Disable shadows', 'Disable shaders' 박스에 체크하면 시뮬레이션 속도가 향상됩니다.