# Useful Commands

Frequently used commands. 

# 🕹️ To Bringup your Virtual InsperBot on Gazebo

Open your [robotica.sh](https://raw.githubusercontent.com/Insper/404/master/scripts_robotica/robotica.sh) file

```bash
gedit ~/robotica.sh
```

Make sure that these lines are commented out as in the picture below:

![https://raw.githubusercontent.com/Insper/insperbot/main/image/bash.png](https://raw.githubusercontent.com/Insper/insperbot/main/image/bash.png)

# 🚚 Run one of the available Scenarios

Open a new terminal with Crtl + Shift + T and run:

```
roslaunch insperbot burger_4_andar.launch
```

<img src="https://raw.githubusercontent.com/Insper/insperbot/main/image/burger_4_andar.png" width="650" height="350">

```
roslaunch insperbot caixas.launch
```

<img src="https://raw.githubusercontent.com/Insper/insperbot/main/image/caixas.png" width="650" height="350">

```bash
roslaunch insperbot circuito.launch
```

<img src="https://raw.githubusercontent.com/Insper/insperbot/main/image/circuito.png" width="650" height="350">

```bash
roslaunch insperbot corredor.launch
```

<img src="https://raw.githubusercontent.com/Insper/insperbot/main/image/corredor.png" width="650" height="350">

```bash
roslaunch insperbot corrida_de_obstaculos.launch
```

<img src="https://raw.githubusercontent.com/Insper/insperbot/main/image/corrida_de_obstaculos.png" width="650" height="350">

```bash
roslaunch insperbot cruzamento.launch
```

<img src="https://raw.githubusercontent.com/Insper/insperbot/main/image/cruzamento.png" width="650" height="350">

```bash
roslaunch insperbot encaixotado.launch
```

<img src="https://raw.githubusercontent.com/Insper/insperbot/main/image/encaixotado.png" width="650" height="350">

```bash
roslaunch insperbot forca.launch
```

```bash
roslaunch insperbot forca_random.launch
```

<img src="https://raw.githubusercontent.com/Insper/insperbot/main/image/forca.png" width="650" height="350">


```bash
roslaunch insperbot formas.launch
```

<img src="https://raw.githubusercontent.com/Insper/insperbot/main/image/formas.png" width="650" height="350">

```bash
roslaunch insperbot labirinto.launch
```

<img src="https://raw.githubusercontent.com/Insper/insperbot/main/image/labirinto.png" width="650" height="350">

```bash
roslaunch insperbot mesa.launch
```

<img src="https://raw.githubusercontent.com/Insper/insperbot/main/image/mesa.png" width="650" height="350">

```bash
roslaunch insperbot pista_s2.launch
```
<img src="https://raw.githubusercontent.com/Insper/insperbot/main/image/pista_s2.png" width="650" height="350">

```bash
roslaunch insperbot pista_u.launch
```

<img src="https://raw.githubusercontent.com/Insper/insperbot/main/image/pista_u.png" width="650" height="350">

```bash
roslaunch insperbot retangulos.launch
```

<img src="https://raw.githubusercontent.com/Insper/insperbot/main/image/retangulos.png" width="650" height="350">

```bash
roslaunch insperbot salinha.launch
```
<img src="https://raw.githubusercontent.com/Insper/insperbot/main/image/salinha.png" width="650" height="350">

```bash
roslaunch insperbot zig-zag.launch
```
<img src="https://raw.githubusercontent.com/Insper/insperbot/main/image/zig-zag.png" width="650" height="350">

# 🎮 To Enable gripper control

```
roslaunch insperbot arm_control.launch
```

### How to control the robot’s gripper

### Arm (joint1):

<img src="https://raw.githubusercontent.com/Insper/insperbot/main/image/arm.gif" width="400">

To up:

```bash
rostopic pub -1 /joint1_position_controller/command std_msgs/Float64 "data: 1.5"
```

To Forward:

```bash
rostopic pub -1 /joint1_position_controller/command std_msgs/Float64 "data: 0"
```

To Down:

```bash
rostopic pub -1 /joint1_position_controller/command std_msgs/Float64 "data: -1.5"
```

### Gripper (joint2 and joint3)

<img src="https://raw.githubusercontent.com/Insper/insperbot/main/image/gripper.gif" width="400">

To close the gripper:

```bash
rostopic pub -1 /joint2_position_controller/command std_msgs/Float64 "data: 0"
```

To open the gripper:

```bash
rostopic pub -1 /joint2_position_controller/command std_msgs/Float64 "data: -1"
```

# 🤖 To Bringup your Real InsperBot

Find the IP Adress and Network avaliable on display of your InsperBot, connect in the same network.

![https://raw.githubusercontent.com/Insper/insperbot/main/image/robot.png](https://raw.githubusercontent.com/Insper/insperbot/main/image/robot.png)

Uncommenting the corresponding lines in your robotica.sh, update the IP Adress and save.

```bash
gedit ~/robotica.sh
```

![https://raw.githubusercontent.com/Insper/insperbot/main/image/bash_2.png](https://raw.githubusercontent.com/Insper/insperbot/main/image/bash_2.png)

## Finally, the bring up:

On your PC, open a new terminal and:

### Call a roscore

```bash
roscore
```

### A nother one:

```bash
roslaunch turtlebot3_bringup turtlebot3_remote.launch
```

### To teleop:

```bash
roslaunch turtlebot_teleop keyboard_teleop.launch
```

### To open the camera:

```bash
rqt_image_view
```

### To list the available topics :

```bash
rostopic list
```

### To access some specific topic:

```bash
rostopic echo topic_here
```