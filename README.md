# LimbusPrivate

《边狱公司》(Limbus Company) 的单机私服框架：复制进游戏根目录即用，启动时选择**原版**或**私服**。

- 不启用私服时**完全不加载 BepInEx**（doorstop 直接返回，游戏行为等同原版）
- 启用时：BepInEx 控制台正常弹出 → 自动完成服务端与模组的更新/依赖 → 起本地服务端 → 进游戏
- 服务端单用户、无鉴权、SQLite、只支持 DLL 服务端模组；静态数据与资源全部从本机获取

## 仓库

| 仓库 | 说明 |
|---|---|
| `LimbusPrivate`（本仓库） | 主仓库：doorstop fork、托管核心、打包脚本、文档 |
| `UnityDoorstop` fork | 自研启动器底座（条件注入 + 启动页） |
| `Il2CppInterop` fork | 支持 Unity 6000 的 1.5.3（`Class::GetFieldDefaultValue` 签名 + `Il2CppExportResolver`） |
| `OpenLethe` fork | 服务端（从上游 fresh fork） |

发布包形态形似 `BepInExPack`：`winhttp.dll` + `doorstop_config.ini` + `dotnet/` + `BepInEx/`；
服务端与常用模组**不进包**，运行时按需拉取。

## 目录

```
doorstop/       UnityDoorstop fork（启动页 + 注入闸门）
core/           托管核心（依赖解析 / 更新 / 起服）        [进行中]
packaging/      发布包组装脚本                          [待建]
docs/           设计与实施记录
```

## 构建 doorstop

```bat
cd doorstop
build_mingw.bat
```

产物 `doorstop/build/windows/x64/release/winhttp.dll`。需要 MinGW gcc（`E:\software\mingw64`）+ Python 3
（`tools/gen_proxy.py` 生成代理导出，替代上游 xmake/lua 流程）。

## 设计文档

- `docs/00-总体设计.md` — 架构、启动链路、依赖处理、阶段划分
