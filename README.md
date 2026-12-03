# ROS2 Cartographer + Nav2 建图导航项目

基于 TurtleBot3 burger 的仿真项目：用 Cartographer 建图，用 Nav2 实现自主导航与绕障。

> 面试看点：完整的「建图 → 存图 → 定位 → 规划 → 绕障」链路，含可复现命令、真实踩坑记录和调参过程。

---

## 1. 环境版本

| 组件 | 版本 |
|---|---|
| 操作系统 | Ubuntu 22.04（虚拟机） |
| ROS | ROS2 Humble |
| 仿真 | Gazebo |
| 机器人 | TurtleBot3 burger |
| 建图 | Cartographer |
| 导航 | Nav2 |

---

## 2. 启动命令

先设环境变量（新终端必做）：

```bash
echo "export TURTLEBOT3_MODEL=burger" >> ~/.bashrc
source ~/.bashrc
```

**建图存图**（四个终端，前三个保持运行）：

```bash
# 终端1：仿真场景
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py

# 终端2：建图节点（全程别关）
ros2 launch turtlebot3_cartographer cartographer.launch.py use_sim_time:=True

# 终端3：遥控扫图
ros2 run turtlebot3_teleop teleop_keyboard

# 终端4：扫完后存图（此时终端2必须还在跑）
ros2 run nav2_map_server map_saver_cli -f ~/my_map
```

**自主导航**（三个终端）：

```bash
# 终端1：仿真场景
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py

# 终端2：导航栈（map 用刚存的图，params_file 指向调参副本）
ros2 launch turtlebot3_navigation2 navigation2.launch.py use_sim_time:=True map:=$HOME/my_map.yaml params_file:=$HOME/nav2_burger.yaml

# 终端3：RViz 里用鼠标操作，不用敲命令
```

RViz 操作顺序：先点 **2D Pose Estimate** 设初始位姿（小车不知道自己在哪会原地打转）→ 再点 **Nav2 Goal** 设目标点 → 观察绿色路径和小车移动。

---

## 3. 踩坑与解决

| 现象 | 原因 | 解决 |
|---|---|---|
| apt 安装全是 404 | 软件索引过期，指向已被镜像替换的旧版本包 | 先 `sudo apt update` 刷新索引，再安装；不要急着换源 |
| launch 报 `TURTLEBOT3_MODEL` 未设置 | 环境变量没写进 `.bashrc`，新终端没继承 | 写入 `~/.bashrc` 并 `source`，用 `echo $TURTLEBOT3_MODEL` 验证输出 `burger` |
| 找不到 `empty_world.launch.py` | apt 包版本与手册文件名不一致 | 用 `dpkg -L ros-humble-turtlebot3-gazebo \| grep -i launch` 列出实际文件，按真实名字启动 |
| 找不到地图配置文件 | 配置文件名与手册不一致 | 用 `dpkg -L ros-humble-turtlebot3-cartographer \| grep -i lua` 查，实际叫 `turtlebot3_lds_2d.lua` |
| 导航 `Feedback: aborted` | 目标点落在膨胀层高代价区 / 定位发散 | 先在空地设 1 米内近目标：能成功说明规划控制正常，是目标点位置问题；再核对初始位姿与地图 |

---

## 4. 调参记录

| 参数 | 默认值 | 最终值 | 为什么 |
|---|---|---|---|
| `inflation_radius` | 0.5 | **0.30** | 0.5 时膨胀层把窄道堵死、目标 aborted；0.25 时车轮蹭墙；0.30 路径离墙约一个车身宽，能绕障 |
| `xy_goal_tolerance` | 0.05 | **0.12** | 0.05 太小，到点后反复微调、`repeated rotating` 刷屏、任务超时；0.12 到点即停 |
| `cost_scaling_factor` | 5.0 | 5.0 | 与膨胀半径配套，一次只改一个参数，故保持默认 |

改参数用正则替换，兼容任意旧值：

```bash
sed -i -E 's/(inflation_radius:)[[:space:]]*[0-9.]+/\1 0.30/g' ~/nav2_burger.yaml
sed -i -E 's/(xy_goal_tolerance:)[[:space:]]*[0-9.]+/\1 0.12/g' ~/nav2_burger.yaml
```

> 坑：`inflation_radius` 在配置里出现两次（全局 + 局部代价地图），`sed` 结尾的 `g` 让两处一起改，否则会出现「全局路径正常但小车实际走时贴墙」。

---

## 5. 效果图

系统架构图（[`docs/architecture.svg`](docs/architecture.svg)）：

![系统架构图](docs/architecture.svg)

地图文件见 [`maps/`](maps/)（`my_map.pgm` + `my_map.yaml`），调参前后的配置文件见 [`params/`](params/)。

---

## 项目结构

```
ros2-nav2-cartographer-demo/
├── README.md
├── maps/              # my_map.pgm + my_map.yaml
├── params/            # 调参前后的 burger.yaml
└── docs/
    └── architecture.svg   # 系统架构图
```
