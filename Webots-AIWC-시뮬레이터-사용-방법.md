AI World Cup의 시뮬레이션은 Webots Robot Simulator 프로그램 상에서 동작합니다. AI 개발을 위한 test_world 사용법은 다음과 같습니다.

### **1. Webots Robot Simulator를 다운받아 설치**

[Webots 공식 홈페이지](https://www.cyberbotics.com/) 또는 [Resilio Sync](https://www.resilio.com/individuals/)를 이용하여 AIWC에서 제공하는 Share를 통해 다운로드가 가능합니다. Windows에서는 exe 파일을 받아 실행, Ubuntu의 경우 [Webots 설치 방법 (Ubuntu)](https://github.com/aiwc/test_world/wiki/Webots-%EC%84%A4%EC%B9%98-%EB%B0%A9%EB%B2%95-(Ubuntu))를 참고해 진행합니다.

> Resilio Sync AIWC Binary Sync Key
> https://link.resilio.com/#f=webots_binaries&sz=0&t=2&s=DEIREMSM4ZGOIALBXFUTWS77ZKYDPULVYJDHBBJO3OUN54A3OOJA&i=CKWNZFQSPGZYYZATDVATXU7W23MCJPBE3&v=2.5


### **2. Webots PRO 라이센스를 대여**

AIWC 시뮬레이션을 사용하기 위해서는 Webots Robot Simulator PRO 라이센스가 필요합니다. [Webots 공식 홈페이지](https://www.cyberbotics.com/)에서 회원가입 후 계정 Email 주소를 [aiwc@rit.kaist.ac.kr](aiwc@rit.kaist.ac.kr)를 통해 PRO 라이센스를 요청하시면 AIWC 라이센스 담당자가 해당 계정을 AIWC에서 보유하고 있는 라이센스 사용 그룹에 추가해 드릴 것입니다.


### **3. Webots로 test_world를 실행**

본 Repository에서 다운받을 수 있는 AIWC 시뮬레이터 파일 중 'test_world.wbt' 파일이 Webots 시뮬레이션 World 파일입니다. Webots에서 'test_world.wbt'를 로드합니다. 시뮬레이션을 진행(Ctrl + 2)하면 Referee 프로그램이 'skeleton-cpp'와 'random_walk' 두 AI 축구
 예제 프로그램을 팀 AI로 실행시켜 경기를 진행하게 됩니다.


### **4. TestReferee에서 AI 축구 프로그램을 지정**

작성한 AI 축구 프로그램을 팀 AI로 사용하려면 Scene Tree(Ctrl + T)의 'TestReferee' Node의 'teamAExecutable' 혹은 'teamBExecutable' Field에 Compile한 프로그램의 Path를 지정하면 Referee가 시뮬레이션 시작 시 해당 프로그램을 실행시킵니다. Relative Path는 'test_world/controllers/supervisor' 폴더 기준입니다.