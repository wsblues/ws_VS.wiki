# Vision_visp package 설치
`sudo apt-get install ros-kinetic-vision-visp`

# Visual Servoing test
Turtlebot 모델과 visp_auto_tracker를 이용한 예제
[참고](https://github.com/PamirGhimire/visualServoing_ROSProject)
* PoseBased package만 빌드
* 실행   
  * Launch   
`roslaunch project_vs gazebo_qr`   
 package : gazebo, visp_auto_tracker, qt_pbvs, keyboard_op   
  * Navigation 모드   
`rostopic pub /nav_status std_msgs/String "data: navdone"` 