# 参数文件

调参前后的 Nav2 配置文件放在本目录，供面试展示"我改过什么"：

- `burger.before.yaml` —— 默认参数（膨胀半径 0.5、容差 0.05）
- `burger.after.yaml` —— 调参后（膨胀半径 0.30、容差 0.12）

从虚拟机复制过来：

```bash
cp /opt/ros/humble/share/turtlebot3_navigation2/param/burger.yaml ~/burger.before.yaml
cp ~/nav2_burger.yaml ~/burger.after.yaml
# 再 cp 到本目录
```

关键差异（面试用）：

| 参数 | 调参前 | 调参后 |
|---|---|---|
| inflation_radius | 0.5 | 0.30 |
| xy_goal_tolerance | 0.05 | 0.12 |
| cost_scaling_factor | 5.0 | 5.0 |

注意 `inflation_radius` 在文件里出现两次（全局 + 局部代价地图），两处都要改。
