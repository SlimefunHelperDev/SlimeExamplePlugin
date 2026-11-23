# SlimefunHelper 插件示例

这是一个面向 Minecraft 1.21.11 的 Fabric 插件示例，用于展示 SlimefunHelper 插件入口、运行时配置注册和模块工厂注册。当前代码只提供配置与模块结构示例，没有实现额外的游戏内功能。

## 当前行为

- Fabric 在 `slimefunhelper` 入口点加载 `ExamplePlugin`，插件 ID 为 `slimefunhelperpluginexample`。
- 配置初始化阶段加载 `example_config.yml` 和 `example_config_2.yml`，并将它们标记为自动保存配置、注册到全局配置管理。
- 模块初始化阶段注册名为 `Example` 的模块组。模块组通过工厂创建 `ExampleModule`，以支持模块重载时重新创建实例。
- `ExampleModule` 声明以下布尔配置项：

| 配置文件 | 配置路径 | 默认值 | 当前用途 |
| --- | --- | --- | --- |
| `example_config.yml` | `example-module.enable` | `false` | 示例开关配置；当前没有绑定到模块启停状态。 |
| `example_config_2.yml` | `example-module.option` | `false` | 示例选项；当前没有关联额外行为。 |

模块没有注册事件监听器、快捷键或命令，也没有实现游戏内动作。因此，修改上述配置只会修改并保存配置值，不会改变游戏行为。

插件声明要求 SlimefunHelper 版本不低于 `1.2.1.1`。

## 开发环境

- Minecraft：`1.21.11`
- Java：`21`
- Fabric Loader：`0.18.4`
- Fabric API：`0.141.3+1.21.11`
- SlimefunHelper：[`1.21.11` 分支提交 `d942e9a`](https://github.com/m1919810/SlimefunHelper/commit/d942e9aab12b7c9163d6e06d9567d6c065338ae5)

使用 Gradle Wrapper 构建：

```shell
./gradlew build
```

Windows 可运行：

```powershell
.\gradlew.bat build
```