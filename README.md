# Zan.Gamepad

跨平台零虚接口游戏手柄与二维空间焦点导航包，纯 Zan 实现，提供一跳全局门面 `Gamepad`、标准 Xbox / PlayStation / Switch / Steam Deck 布局识别与图标提示（`GamepadGlyph`）、径向死区归一化、滞回连发方向导航（`NavRepeat`）、二维空间焦点导航器（`FocusNav`）、马达定时震动控制以及无硬件确定性虚拟手柄（`VirtualGamepad`）。

## 命名空间 (`Zan.Gamepad`)

- `Gamepad`：一跳静态门面（`Init`、`Update`、`Shutdown`、`Down`、`Pressed`、`Released`、`NavRepeat`、`LX/LY/RX/RY/LT/RT`、`UsingPad`、`NoteKeyboard`、`Rumble`、`Hint`）。
- `GamepadButton` / `GamepadAxis` / `GamepadLayout` / `GamepadGlyph`：按键位掩码、模拟轴索引、厂商与设备布局识别及提示配色。
- `FocusNav`：即时模式与混排 UI 空间焦点导航器。
- `VirtualGamepad`：无头自测、自动巡演 Bot 与录像回放用内存确定性虚拟手柄。
- `GamepadManager` / `PlatformGamepadBackend`：4 槽位合并与平台原生直连内核（Windows `XInput`、macOS `GameController.framework`、Linux/SteamOS `/dev/input/event*` `evdev` + `FF_RUMBLE`）。
