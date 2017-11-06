설치 파일은 [Webots 공식 홈페이지](https://www.cyberbotics.com/) 또는 [Resilio Sync](https://www.resilio.com/individuals/)를 이용하여 AIWC에서 제공하는 Share를 통해 다운로드가 가능합니다.

> Resilio Sync AIWC Binary Sync Key
> https://link.resilio.com/#f=webots_binaries&sz=0&t=2&s=DEIREMSM4ZGOIALBXFUTWS77ZKYDPULVYJDHBBJO3OUN54A3OOJA&i=CKWNZFQSPGZYYZATDVATXU7W23MCJPBE3&v=2.5

아래 내용은 Webots 공식 홈페이지의 [Installation Procedure](https://www.cyberbotics.com/doc/guide/installation-procedure) 페이지를 참고하여 작성했습니다.

## Ubuntu

Ubuntu에서는 세가지 방법 중 하나를 이용하여 설치가 가능합니다. Resilio Sync Share를 통해 다운받은 경우, [**tarball 압축 파일로 설치**](https://github.com/aiwc/test_world/wiki/Webots-%EC%84%A4%EC%B9%98-%EB%B0%A9%EB%B2%95#2-tarball-%EC%95%95%EC%B6%95-%ED%8C%8C%EC%9D%BC%EB%A1%9C-%EC%84%A4%EC%B9%98) 항목을 참조하여 설치합니다.

### **1. APT를 사용하여 설치**

APT를 사용해 설치를 하기 위해서는 root 권한이 필요합니다. Cyberbotics의 Repository를 APT 패키지 매니저에 추가합니다.

`apt-add-repository 'deb http://www.cyberbotics.com/debian/ binary-amd64/'`

`apt-get update`

Webots 공식 홈페이지에서 인증 키를 [다운](https://www.cyberbotics.com/Cyberbotics.asc)받고 아래의 명령어를 실행합니다.

`apt-key add /(path to)/Cyberbotics.asc`

`apt-get install webots`


### **2. tarball 압축 파일로 설치**

tar 명령어를 이용하여 원하는 위치에 압축을 해제합니다.

`tar xjf webots-(version)-x86-64.tar.bz2`

압축 해제된 폴더의 'webots' 파일이 Webots Simulator 실행 파일입니다.


### **3. DEB 패키지로 설치**

아래의 명령어를 실행합니다.

`apt-get install /(path to)/webots_(version)_amd64.deb`


## Windows

Windows에서는 exe 파일을 공식 홈페이지나 Resilio Syce Share를 통해 다운받아 실행시켜 설치를 진행합니다.