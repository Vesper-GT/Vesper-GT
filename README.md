# Vesper-GT

I make small 3D worlds you can take offline. One starts with a pencil stroke, the other with a bicycle bell.

我喜欢把画笔、车铃这些日常小东西，做成能在浏览器里玩的 3D 作品。两款都可以下载成一个 HTML 文件，断网后继续玩。

| [Sketch Isles · 一笔群岛](https://vesper-gt.github.io/sketch-isles/) | [Puddle Ride · 奶蛙兜风记](https://vesper-gt.github.io/puddle-ride/) |
| --- | --- |
| [![A floatplane over your island](https://raw.githubusercontent.com/Vesper-GT/sketch-isles/main/media/flight.jpg)](https://vesper-gt.github.io/sketch-isles/) | [![A frog and a duck cycling by the sea](https://raw.githubusercontent.com/Vesper-GT/puddle-ride/main/media/ride.jpg)](https://vesper-gt.github.io/puddle-ride/) |
| Draw an island, fly your route and send a playable postcard. <br><br>画一座岛，按空格起飞。按 **N** 看极光。 | Ring the bell and listen for the duck. Pause anywhere for a photo. <br><br>按空格听小鸭接话。按 **C** 换个机位。 |
| **[Fly · 试飞](https://vesper-gt.github.io/sketch-isles/)**　[Source · 源码](https://github.com/Vesper-GT/sketch-isles) | **[Ride · 兜风](https://vesper-gt.github.io/puddle-ride/)**　[Source · 源码](https://github.com/Vesper-GT/puddle-ride) |

### Under the hood · 代码里有什么

- [From pen strokes to terrain](https://github.com/Vesper-GT/sketch-isles/blob/main/src/land.js) · 画笔和橡皮怎样决定海岸线和山脊
- [An autopilot above the ridges](https://github.com/Vesper-GT/sketch-isles/blob/main/src/flying.js) · 飞机怎样沿笔迹规划高度
- [A bicycle in motion](https://github.com/Vesper-GT/puddle-ride/blob/main/src/bike.js) · 车轮、脚踏和链条怎样同步运动
- [Sound without samples](https://github.com/Vesper-GT/puddle-ride/blob/main/src/audio.js) · 用 Web Audio 合成铃声、鸭叫和配乐

Found a bug? Tell me what you tried and which browser you used in [Sketch Isles Issues](https://github.com/Vesper-GT/sketch-isles/issues) or [Puddle Ride Issues](https://github.com/Vesper-GT/puddle-ride/issues). 欢迎用中文反馈。
