# README

## 1. 构建与运行容器

```
bash复制编辑# 构建并启动（后台运行）
sudo docker compose up -d

# 查看运行容器
sudo docker ps

# 进入容器
sudo docker exec -it <container_name> /bin/bash

# 停止容器
sudo docker stop <container_name>

# 删除容器
sudo docker rm <container_name>
```

------

## 2. 常用 Docker 镜像命令

```
bash复制编辑sudo docker images                      # 查看镜像
sudo docker build -t <image_name>:<tag> . # 构建镜像
sudo docker rmi <image_name_or_id>       # 删除镜像
sudo docker image prune                  # 清理未使用镜像
```

------

## 3. ROS 2 基本操作（容器内）

```
bash复制编辑source /opt/ros/foxy/setup.bash
source /ros_ws/install/setup.bash
colcon build
ros2 pkg list | grep <package>
```

------

## 4. 设备示例

**Faulhaber 电机**

```
bash复制编辑ros2 run faulhaber_motor_controller motor_controller_node
ros2 topic pub /cmd_vel geometry_msgs/msg/Twist \
"{linear: {x: 50.0}, angular: {z: 0.0}}" --once
```

**Leptrino 力/力矩传感器**

```
bash复制编辑ros2 launch leptrino_force_torque leptrino.launch.py
ros2 topic echo force_torque
python3 /ros_ws/src/data_manipulation/data_to_csv.py 10 30
```
