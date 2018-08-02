# Vision_visp package 설치
```bash
sudo apt-get install ros-kinetic-vision-visp
``` 
[참고](http://wiki.ros.org/vision_visp)

# Visual Servoing test
Turtlebot 모델과 visp_auto_tracker를 이용한 예제
[참고](https://github.com/PamirGhimire/visualServoing_ROSProject)

* Turtlebot_Gazebo - `sudo apt-get install ros-kinetic-turtlebot_gazebo`
* qr.world 수정 : 모든 indigo -> kinetic 으로 변경
* gazeboResorces 폴더 내에 있는 marker0 폴더를 gazebo model 폴더로 복사
* PoseBased package를 src폴더로 복사한 후 빌드 (catkin_make)   
* CmakeLists.txt 파일 수정 - `add_executable(qr_pbvs scripts/qr_pbvs.cpp)`
* 실행   
  * Launch   
     ```bash
     roslaunch project_vs gazebo_qr
     ```   
    (package : gazebo, visp_auto_tracker, qt_pbvs, keyboard_op)   
  * Navigation 모드   
     ```bash
     rostopic pub /nav_status std_msgs/String "data: navdone"
     ``` 