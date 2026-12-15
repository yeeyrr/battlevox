# Battlevox | v0.6.1

[English](README.md) | [中文](README-zh.md)

Battlevox 是一款开源的单人像素风格（Voxel）第一人称射击游戏（FPS）。游戏包含小队 AI、可破坏的城市环境以及本地进度系统。游戏可以直接在浏览器中运行，打开后无需下载额外游戏文件，也不需要注册账号或进行追踪。

![Battlevox 游戏画面](docs/battlevox.gif)

## 游戏入口

使用支持 WebGL 2 并启用了硬件加速的浏览器打开以下文件：

- **英文版：** [PLAY.html](PLAY.html)
- **中文版：** [PLAY-zh.html](PLAY-zh.html)
- **支持CF的page部署：**只需将对应语言如PLAY-zh.html文件改名为index.html并打包为zip压缩包，通过page部署即可

所有游戏运行所需的内容（包括纹理和音频）都包含在对应的 HTML 文件中。

你也可以使用 Node.js 20 或更高版本运行附带的 Web 服务器：

```sh
node scripts/serve.cjs
```

然后在浏览器中打开 http://127.0.0.1:8787。如果需要使用其他端口，可以设置 `PORT` 环境变量。此服务器仅接受来自本机的连接。

Civic Frontline 模式开始时，双方各有 60 名士兵，玩家默认选择工程兵。Metropolis 模式使用完整城市地图，每个阵营最多支持 500 名士兵。占领并守住据点，消耗敌方阵营的兵力储备，或者在时间结束时以更多的据点控制权取得胜利。

## 操作说明

* **W A S D：** 移动。**Shift：** 冲刺。**Space：** 跳跃或攀越。**C：** 蹲下。
* **鼠标：** 视角控制。**鼠标左键：** 射击。**鼠标右键：** 瞄准。
* **1、2、3：** 主武器、副武器和职业装备。
* **Q 或鼠标滚轮：** 切换武器。**瞄准时按 X 或滚动滚轮：** 调整瞄准镜倍率。
* **R：** 装填弹药。**G：** 破片手榴弹。**4：** 烟雾弹。
* **E：** 使用载具或电梯。**Shift + E：** 乘坐电梯向下。
* **F：** 职业技能。**H：** 自我救助。**V：** 工程兵工具。**Z：** 标记目标。
* **B：** 小队命令。**M 或 T：** 战术地图。**Tab：** 记分板。
* **Escape：** 暂停游戏或关闭菜单。**F2：** 战地实验室。

设置中提供触屏操作，以及按住或切换瞄准模式。工程兵在武器栏第 3 格携带发射器，其他职业则在该位置使用职业技能。职业和副武器的更改会在下一次部署时生效。

战斗期间，部署界面、地图和小队命令仍然可以使用。主菜单和战地实验室会暂停游戏。

## 职业介绍

- **医疗兵（Medic）：** 治疗和复活队友。
- **支援兵（Support）：** 为队友补充弹药。
- **工程兵（Engineer）：** 修理设备并建造掩体。
- **侦察兵（Recon）：** 发现并标记敌方目标。

补给包需要放置在有效的地面上，并且使用者与补给包之间必须有畅通的路径。烟雾会阻挡视线，但子弹和爆炸伤害仍然可以穿透烟雾。

友方基地和没有敌方争夺的友方据点，在玩家最近 6 秒内没有受到攻击的情况下，会自动补充兵力储备。武器仍然需要手动装填弹药。

## 游戏存档

下载文件不包含玩家存档或个人资料。游戏进度会在你游玩时创建，并保存在自己的浏览器中。

经验值（XP）、武器熟练度、任务、勋章以及最近完成的 40 场行动记录都会保存在本地。

使用 **Barracks → Save（兵营 → 保存）** 可以导出备份或恢复检查点。在清除浏览器数据或更改游戏打开方式之前，请先导出存档备份。

## 游戏开发

使用 Bun 1.3.9，并根据锁定文件安装依赖包：

```sh
bun install --frozen-lockfile
bun run dev
```

开发服务器将在 http://127.0.0.1:3000 启动。修改代码后页面会自动重新加载，同时当前对局会重置。

```sh
bun run check
bun run test
bun run test:smoke
bun run build
```

构建产物检查（包括 `test:artifacts:portable`）使用已安装的 `parse5` 开发依赖。便携版游戏编译器本身并不需要这个解析器。

这些命令用于检查源代码、运行测试以及构建可运行的游戏文件。`bun run verify` 可以一次性运行主要检查。`bun run release` 还会生成发布清单，而 `bun run check:release` 用于检查构建结果是否可以复现。

浏览器测试需要执行：

```sh
python3 -m pip install playwright==1.57.0
python3 -m playwright install --with-deps chromium
node scripts/release.cjs --browser --native
```

`PYTHON` 用于指定 Python 可执行文件。`CHROMIUM_PATH` 可以指定其他 Chromium 安装路径。添加 `--require-gpu` 参数可以要求启动时必须支持 WebGL 2。

`bun run benchmark` 用于测量不包含画面渲染的模拟运行时间，并不是 FPS 性能测试。可选的 `bun run test:shaders:egl` 在 Linux 上需要 EGL 和 GLES 库。

源代码位于 `src/` 目录下，按照核心数据、世界生成、模拟系统、渲染、平台支持和 UI 界面进行划分。

构建文件位于：

- `dist/web`
- `dist/standalone`

更多开发资料：

- [参与贡献](CONTRIBUTING.md)
- [项目架构](docs/architecture.md)
- [验证与检查](docs/validation.md)
- [已知限制](docs/known-limitations.md)
- [游戏测试](docs/playtest.md)

## 开源协议

本项目采用 MIT 开源协议，版权归 tegridydev 所有，约为 2026 年。详情请查看 [LICENSE](LICENSE)。

开发依赖包各自保留其原有许可证。游戏运行时不需要额外的运行库。
