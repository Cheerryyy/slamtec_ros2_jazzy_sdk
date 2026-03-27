# slamware_ros_sdk — ROS2 Jazzy 适配版

Slamtec Slamware 机器人平台的 ROS2 SDK，原始版本基于 **Ubuntu 22.04 / ROS2 Humble / GCC 11**，本仓库已适配 **Ubuntu 24.04 / ROS2 Jazzy / GCC 13**，并修复了若干运行时缺陷。

> 原始 SDK 可从 [Slamtec 官网](https://www.slamtec.com) 下载。
> 所有改动详见 [`src/slamware_ros_sdk/SDK_CHANGES.md`](src/slamware_ros_sdk/SDK_CHANGES.md)。

---

## 主要修改

| 类别 | 内容 |
|------|------|
| Jazzy 编译适配 | C++17、删除硬编码 Humble 路径、更新 rosidl API、抑制第三方头文件警告 |
| TF 树修复 | 消除 `base_link` 双父节点；`laser` 改挂 `base_link` 下并使用静态 TF |
| 速度控制修复 | 首次 cmd_vel 不丢失；action 超时循环报错消除；松键后 600ms 内主动发零速 |
| 编译警告修复 | 消除全部 `-Wall -Wextra -Wpedantic` 警告，实现零警告构建 |

修复后的 TF 树结构：

```
slamware_map
 └─ odom
     └─ base_link
         └─ laser  (static TF)
```

---

## 环境要求

- Ubuntu 24.04
- ROS2 Jazzy
- GCC 13

---

## 编译

```bash
cd ~/slamtec_ros2_ws
source /opt/ros/jazzy/setup.bash
colcon build
source install/setup.bash
```

---

## 运行

**方式一：直接运行（需修改源码中的 IP）**

```bash
ros2 run slamware_ros_sdk slamware_ros_sdk_server_node
```

**方式二：launch 文件（推荐）**

修改 `src/slamware_ros_sdk/launch/slamware_ros_sdk_server_node.xml` 中的 IP 地址：

```xml
<arg name="ip_address" default="192.168.11.1" />
```

然后：

```bash
ros2 launch slamware_ros_sdk slamware_ros_sdk_server_node.xml
```

也可以在不重新编译的情况下临时指定 IP：

```bash
ros2 launch slamware_ros_sdk slamware_ros_sdk_server_node.xml ip_address:=<机器人IP>
```

---

## 日志

日志路径默认为 `~/.ros/log`，可通过 `$ROS_HOME` 环境变量修改。

launch 文件中 node 标签的 `output` 属性控制输出方式：

```xml
<node ... output="screen" />   <!-- 仅输出到终端 -->
<node ... output="log" />      <!-- 仅写入日志文件 -->
<node ... output="both" />     <!-- 同时输出 -->
```
