# slamware_ros_sdk 修改说明

原始 SDK 基于 Ubuntu 22.04 / ROS2 Humble / GCC 11 构建。
本文档记录为适配 **Ubuntu 24.04 / ROS2 Jazzy / GCC 13** 以及修复运行时缺陷所做的全部修改。

---

## 一、Jazzy 编译适配

### 1.1 C++ 标准升级

**文件：** `CMakeLists.txt`

Jazzy 的 rclcpp 要求 C++17，原设置 C++14 会导致编译失败。

```cmake
# 修改前
set(CMAKE_CXX_STANDARD 14)
# 修改后
set(CMAKE_CXX_STANDARD 17)
```

### 1.2 删除硬编码 Humble 路径

**文件：** `CMakeLists.txt`

```cmake
# 删除此行
include_directories(~/ros2_humble/ros2-linux/include)
```

### 1.3 更新废弃的 rosidl API

**文件：** `CMakeLists.txt`

`rosidl_target_interfaces` 在 Jazzy 中已废弃，替换为 `rosidl_get_typesupport_target`。

```cmake
# 修改前
rosidl_target_interfaces(slamware_ros_sdk_server_node ${PROJECT_NAME} "rosidl_typesupport_cpp")

# 修改后
rosidl_get_typesupport_target(cpp_typesupport_target_server ${PROJECT_NAME} "rosidl_typesupport_cpp")
target_link_libraries(slamware_ros_sdk_server_node "${cpp_typesupport_target_server}")
```

### 1.4 tf2_geometry_msgs 头文件重命名

**文件：** `src/server/msg_convert.h`

Jazzy 将该头文件从 `.h` 改为 `.hpp`。

```cpp
// 修改前
#include <tf2_geometry_msgs/tf2_geometry_msgs.h>
// 修改后
#include <tf2_geometry_msgs/tf2_geometry_msgs.hpp>
```

### 1.5 第三方 SDK 头文件警告抑制

**文件：** `CMakeLists.txt`

添加 `SYSTEM` 关键字，使 GCC 将 slamware_sdk 头文件视为系统头文件，
不对其产生 `-Wpedantic`、`-Wreorder`、`-Wdeprecated-copy`、`-Wunused-variable` 等警告。

```cmake
# 修改前
target_include_directories(slamware_ros_sdk_server_node PRIVATE ${SLTC_SDK_INC_DIR})
# 修改后
target_include_directories(slamware_ros_sdk_server_node SYSTEM PRIVATE ${SLTC_SDK_INC_DIR})
```

### 1.6 slamware_sdk 包补充 ament_package()

**文件：** `../slamware_sdk/CMakeLists.txt`

colcon 构建时向所有包注入 `CATKIN_INSTALL_INTO_PREFIX_ROOT` 变量，
`ament_package()` 内部消费该变量。缺少此调用会导致每次构建产生 CMake Warning。

```cmake
# 在文件末尾添加
ament_package()
```

---

## 二、TF 树修复

### 2.1 `base_link` 存在两个父节点（根本原因）

**文件：** `src/server/server_workers.cpp` — `ServerRobotPoseWorker::doPerform`

**问题：** 两个 Worker 同时将 `base_link` 作为子节点广播，但父节点不同：

| Worker | 父节点 | 子节点 |
|--------|--------|--------|
| `ServerOdometryWorker` | `odom` | `base_link` |
| `ServerRobotPoseWorker` | `robot_pose` | `base_link` |

tf2 要求每个 frame 只能有唯一父节点，两路广播交替覆盖导致 `base_link` 反复跳动。

**修复：** 删除 `ServerRobotPoseWorker::doPerform` 中全部 `sendTransform` 调用。
该 Worker 的职责仅为发布 `/robot_pose` PoseStamped 话题，不应参与 TF 树。

**修复后 TF 树结构：**
```
slamware_map
 └─ odom          ← ServerOdometryWorker
     └─ base_link ← ServerOdometryWorker（唯一来源）
         └─ laser ← StaticTransformBroadcaster（见 2.5）
```

### 2.2 `pub_accumulate_odometry` 分支缺少 TF 发布

**文件：** `src/server/server_workers.cpp` — `ServerOdometryWorker::doPerform`

**问题：** 当 `pub_accumulate_odometry=true` 时，原代码只读取位姿，没有任何
`sendTransform`，导致 `odom → base_link` 从未发布，`base_link` 不存在于 TF 树中。

**修复：** 在该分支补充 `odom → base_link` TF 发布。

### 2.3 TF 与里程计消息时间戳不一致

**文件：** `src/server/server_workers.cpp`

**问题：** 同一次 `doPerform` 中，TF 时间戳与消息时间戳分别独立采样，
中间夹着阻塞的网络请求，导致两者时间不同，TF 查询失败。

**修复：** 在 `getPose()` 返回后统一采样一次时间戳，TF 与消息共用。

```cpp
odometryPose = pltfm.getPose();
const auto poseStamp = rosNodeHandle()->now();
t.header.stamp           = poseStamp;
msgOdometry.header.stamp = poseStamp;
```

### 2.4 使用独立系统时钟而非节点时钟

**文件：** `src/server/server_workers.cpp`（所有 `doPerform`）

**问题：** `rclcpp::Clock().now()` 每次构造独立时钟，不响应 `/use_sim_time`。

**修复：** 替换为 `rosNodeHandle()->now()`。

### 2.5 `laser` TF：`map → laser` 改为 `base_link → laser` 静态变换

**文件：** `src/server/server_workers.cpp` — `ServerLaserScanWorker::doPerform`

**问题（位置错误）：** 原代码将激光在地图中的绝对位姿发布为 `map → laser`，
激光成为地图的直接子节点，与机器人本体完全脱离。

**问题（类型错误）：** 激光固定安装，挂载偏移不变，却每次扫描都往动态
`/tf` 重复发布，浪费带宽且语义不正确。

**修复：** 改用 `StaticTransformBroadcaster` 发布 `base_link → laser` 到 `/tf_static`，
首次获取数据后发布一次，之后不再重发。

### 2.6 TransformBroadcaster 绑定在错误的节点上

**文件：** `src/server/slamware_ros_sdk_server.cpp`

**问题：** 程序只 spin `nh_`，但 `TransformBroadcaster` 绑定在 `*this` 上，
导致广播器时钟上下文与所有 publisher 相互隔离。

**修复：** 将 `TransformBroadcaster` 和 `StaticTransformBroadcaster` 均绑定到 `nh_`。

```cpp
tfBrdcstr_       = std::make_unique<tf2_ros::TransformBroadcaster>(nh_);
staticTfBrdcstr_ = std::make_unique<tf2_ros::StaticTransformBroadcaster>(nh_);
```

---

## 三、速度控制修复

### 3.1 首次 cmd_vel 速度丢失 + action 超时循环报错

**文件：** `src/server/slamware_ros_sdk_server.cpp` — `msgCbRobotControl_`

**问题：** 原代码使用 if/else 结构，第一次 cmd_vel 只创建 action 并 return，
速度指令丢失；第二次才发速度，但此时 action 可能已超时进入终态，
`setVelocity` 抛出 `OperationFailException`，随即重置 action，进入循环，
表现为：每次开始控制时连续报错数秒后才能正常移动。

**修复：** 改为先检测并重建终态 action，再始终尝试调用 `setVelocity()`。
`WaitingForStart` 时失败静默忽略，其他异常才打印并重置。

### 3.2 `setVelocity` 在 `WaitingForStart` 状态抛出异常

**文件：** `src/server/slamware_ros_sdk_server.cpp`

**问题：** `velocityControl()` 返回时 action 处于 `WaitingForStart`（等待机器人
确认进入速度控制模式），立即调用 `setVelocity()` 会抛出 `OperationFailException`。

**修复：** 捕获异常后检查 `getStatus()`，若为 `WaitingForStart` 则静默忽略，
不重置 action，等待下次 cmd_vel 重试。

### 3.3 松键后机器人滑行 1-2 秒（速度看门狗）

**文件：** `src/server/slamware_ros_sdk_server.cpp`、`slamware_ros_sdk_server.h`

**问题：** `teleop_twist_keyboard` 松键后停止发布 cmd_vel，不主动发零速；
机器人端依赖速度控制 action 的 keepalive 超时（约 1-2s）才停止，导致明显滑行。

**修复：** 在 work loop 中加入看门狗：

- 新增 `std::atomic<int64_t> lastCmdVelNs_` 成员，**仅在 `setVelocity` 成功后计时**
  （避免 `WaitingForStart` 阶段误触发导致起步顿挫）
- work loop 每轮检查：若 action Running 且距上次成功超过 **600ms**，
  主动调用 `setVelocity(0, 0, 0)`

超时设为 600ms 的原因：Linux 默认按键重复初始延迟约 500ms，若超时过短
（如 200ms）会在初始按键空窗期误触发，造成起步顿挫。

---

## 四、编译警告修复

**文件：** `src/server/server_workers.cpp`、`src/server/slamware_ros_sdk_server.cpp`

| 警告类型 | 位置 | 修复方式 |
|---------|------|---------|
| `-Wunused-but-set-variable` | `reinitWorkLoop`（`robotSpeed`、`imuRawData`） | 直接调用函数，不保存返回值 |
| `-Wunused-variable` | `ServerLaserScanWorker::doPerform`（`tfBrdcst`） | 删除（laser TF 已改用 static broadcaster） |
| `-Wsign-compare` | `compensateAndfillRangesInMsg_`、`fillOriginalRangesInMsg_` | 循环变量 `int` 改为 `size_t` |
| `-Wunused-parameter` | 多处回调函数的 `pltfm`、`req`、`resp` 参数 | `[[maybe_unused]]` 标注 |

---

## 五、涉及文件汇总

| 文件 | 修改类别 |
|------|---------|
| `CMakeLists.txt` | Jazzy 适配（C++17、删路径、rosidl API、SYSTEM 头文件） |
| `../slamware_sdk/CMakeLists.txt` | 补充 `ament_package()` |
| `src/server/msg_convert.h` | tf2_geometry_msgs 头文件重命名 |
| `src/server/slamware_ros_sdk_server.h` | 新增 `StaticTransformBroadcaster`、`lastCmdVelNs_` 成员 |
| `src/server/slamware_ros_sdk_server.cpp` | TF broadcaster 绑定修复；速度控制逻辑重写；速度看门狗 |
| `src/server/server_worker_base.h/.cpp` | 新增 `staticTfBroadcaster()` 访问器 |
| `src/server/server_workers.h` | 新增 `staticLaserTfPublished_` 标志 |
| `src/server/server_workers.cpp` | TF 树修复；时间戳统一；编译警告修复 |
