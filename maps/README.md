# 地图文件

建图完成后，把这两个文件放在本目录：

- `my_map.pgm` —— 地图图片
- `my_map.yaml` —— 地图元信息（分辨率 resolution、原点 origin）

生成命令（Cartographer 建图节点运行时执行）：

```bash
ros2 run nav2_map_server map_saver_cli -f ~/my_map
cp ~/my_map.pgm ~/my_map.yaml /path/to/ros2-nav2-cartographer-demo/maps/
```

导航启动时用 `map:=$HOME/my_map.yaml` 指向这里的文件。
