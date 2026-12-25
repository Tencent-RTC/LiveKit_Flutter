# TUILiveKit

[![Pub](https://img.shields.io/pub/v/tencent_live_uikit.svg)](https://pub.dev/packages/tencent_live_uikit)
[![API 参考](https://img.shields.io/badge/API-reference-blue.svg)](https://pub.dev/documentation/tencent_live_uikit/latest/)
[![许可证](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

_[English](README.md) | 简体中文_

<img src="https://qcloudimg.tencent-cloud.cn/raw/ec034fc6e4cf42cae579d32f5ab434a1.png" align="left" width="65" height="65">

TUILiveKit 是一个 Flutter 互动直播 UI 组件库，提供完整的主播端、观众端、滑动直播 Feed 和语聊房页面。组件已通过 AtomicXCore 集成视频播放、直播互动和页面流程，应用侧主要负责登录凭证、页面导航和宿主工程配置。

- **视频直播** — 开播准备、预览、直播中、观众观看和直播总结。
- **观众互动** — 评论、点赞、礼物、观众管理、观众连麦和主播连线。
- **直播 Feed** — 上下滑动、房外预览、分页回调和直播间切换。
- **语聊房** — 创建与加入、麦位、连麦、音乐、评论、礼物和总结。
- **通用配置** — 中英文文案、系统权限、屏幕方向和特效 License。

|                               视频主播                               |                               直播观众                               | 直播间切换 | 语聊房 |
|:----------------------------------------------------------------:|:----------------------------------------------------------------:|:----------:|:------:|
|     <img src="https://liteav.sdk.qcloud.com/app/tuikit/download/res/picture/livekit/zh/live_anchor.png" width="200" />      |    <img src="https://liteav.sdk.qcloud.com/app/tuikit/download/res/picture/livekit/zh/live_audience.png" width="200" />     | <img src="https://liteav.sdk.qcloud.com/app/tuikit/download/res/picture/livekit/zh/room_switch.png"  width="200" /> | <img src="https://liteav.sdk.qcloud.com/app/tuikit/download/res/picture/livekit/zh/voice.png"  width="200" /> |


通过以下语句导入公开组件：

```dart
import 'package:tencent_live_uikit/tencent_live_uikit.dart';
```

## 公开入口

| 组件 | 使用场景 | 应用侧需要提供 |
| --- | --- | --- |
| `PusherView` | 完整主播页面 | 唯一的 `liveID`，以及通过 `onExit` 处理页面导航 |
| `PlayerView` | 单个视频直播间 | `LiveInfo`、通过 `PlayerViewController` 控制播放，以及关闭页面导航 |
| `LiveListView` | 可滑动切换的视频直播 Feed | `LiveInfo` 列表、可选的初始直播间和分页数据 |
| `VoiceLoungeView` | 完整语聊房页面 | `liveID`、`VoiceLoungeRole`，以及关闭页面导航 |

`LiveListView` 是全屏 Feed，不是两列直播选择网格。如果产品需要网格或瀑布流选择页，请在应用内自行实现该页面，并在用户选中后打开 `LiveListView`、`PlayerView` 或 `VoiceLoungeView`。

## 目录

- [快速开始](#快速开始)
- [主播端接入](#主播端接入)
- [观众端接入](#观众端接入)
- [接入直播 Feed](#接入直播-feed)
- [接入语聊房](#接入语聊房)
- [常用配置](#常用配置)
- [错误处理与生命周期](#错误处理与生命周期)
- [API 概览](#api-概览)
- [平台配置与上线检查](#平台配置与上线检查)
- [迁移与破坏性变更](#迁移与破坏性变更)
- [示例与相关资源](#示例与相关资源)
- [交流反馈](#交流反馈)
- [许可证](#许可证)

## 快速开始

### 安装

```sh
flutter pub add tencent_live_uikit
```

请使用 [pub.dev](https://pub.dev/packages/tencent_live_uikit) 上发布的包版本。组件及原生依赖通过 pub、CocoaPods 或 Swift Package Manager，以及 Maven 解析。

### 环境要求

- Dart SDK `>=3.6.2 <4.0.0`，Flutter `>=3.27.4`。
- Android `minSdk 21`、`compileSdk 34`。
- iOS 12.0 或更高版本。实际解析的 Flutter、AtomicXCore 和原生依赖版本可能要求更高的部署版本。
- Xcode 15.0 或更高版本；iOS 真机构建需要有效签名。
- 从 [TRTC 控制台](https://console.cloud.tencent.com/trtc/app)获取 `sdkAppID`，并准备应用自己的 `userID` 和服务端生成的 `userSig`。生成方式见 [UserSig 安全鉴权](https://cloud.tencent.com/document/product/647/17275)。
- 开播或连麦功能需要摄像头和麦克风权限。

TUILiveKit 当前声明支持 Android 和 iOS 插件平台，其他平台不在本包的支持接入范围内。

### 配置宿主工程

按接入场景添加所需导入：

```dart
import 'package:atomic_x_core/atomicxcore.dart';
import 'package:flutter/material.dart';
import 'package:tencent_live_uikit/tencent_live_uikit.dart';
```

Flutter 会自动注册插件。当前版本不要求在 `MaterialApp` 中配置 TUILiveKit 专属路由 Observer 或额外的国际化 Delegates。组件内置文案根据系统语言使用中文或英文。

按实际启用的功能声明系统权限。典型 Android Manifest 配置包括：

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
<uses-permission android:name="android.permission.BLUETOOTH" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
```

在 iOS `Info.plist` 中添加用途说明：

```xml
<key>NSCameraUsageDescription</key>
<string>直播视频需要访问摄像头</string>
<key>NSMicrophoneUsageDescription</key>
<string>直播音频需要访问麦克风</string>
```

如果应用需要在连麦期间支持后台音频，请配置 iOS 音频后台模式，并核对相应的 App Store 审核要求。同时需要在 iOS Podfile 中为 `permission_handler_apple` 开启 `PERMISSION_CAMERA=1` 和 `PERMISSION_MICROPHONE=1`，否则运行时权限请求可能直接被拒绝而不显示系统弹窗。

### 登录

打开任何直播组件前请先完成登录。将参数替换为应用账号体系中的真实值，并检查返回结果。

```dart
import 'package:atomic_x_core/atomicxcore.dart';

Future<void> login({
  required int sdkAppID,
  required String userID,
  required String userSig,
}) async {
  final CompletionHandler result = await LoginStore.shared.login(
    sdkAppID: sdkAppID,
    userID: userID,
    userSig: userSig,
  );
  if (!result.isSuccess) {
    throw StateError(
      'Login failed: ${result.errorCode} ${result.errorMessage ?? ''}',
    );
  }
}
```

`userSig` 应由服务端生成，生产客户端不得内置 `SDKSecretKey`。客户端计算签名只适合本地演示。鉴权详情见 [UserSig 生成](https://cloud.tencent.com/document/product/647/17275)。

如果应用需要处理被踢下线或 UserSig 过期，请在登录前监听 `LoginStore.shared.loginEventStream`，并在持有方销毁时取消订阅。

## 主播端接入

将 `PusherView` 作为完整页面使用。组件已经包含准备、倒计时、直播中和总结流程，应用侧不需要为同一页面再次单独调用 `startLive` 或 `endLive`。

```dart
import 'package:flutter/material.dart';
import 'package:tencent_live_uikit/tencent_live_uikit.dart';

class PusherPage extends StatelessWidget {
  const PusherPage({super.key, required this.liveID});

  final String liveID;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.black,
      resizeToAvoidBottomInset: false,
      body: PusherView(
        liveID: liveID,
        onExit: () {
          final NavigatorState navigator = Navigator.of(context);
          if (navigator.canPop()) {
            navigator.pop();
          }
        },
      ),
    );
  }
}
```

通过应用现有的 Flutter 导航打开页面：

```dart
Navigator.of(context).push(
  MaterialPageRoute<void>(
    builder: (BuildContext context) => const PusherPage(
      liveID: 'live_replace_with_a_unique_id',
    ),
  ),
);
```

请按照应用的账号和房间规则生成非空、唯一的 `liveID`。同一场直播的主播和观众必须使用相同的 ID。

`onExit` 是页面导航回调，不是推流错误回调。应用应在其中关闭主播页面，并避免重复触发退出流程。可选参数 `prepareAccessory` 用于在准备阶段添加宿主自有内容，不改变组件的推流生命周期。

## 观众端接入

`PlayerView` 用于展示单个直播间。传入应用自行创建的 `PlayerViewController` 时，需要显式启动播放，并由创建方销毁控制器。如果独立管理的房外预览需要出声，还需要设置播放音量。

```dart
import 'package:atomic_x_core/atomicxcore.dart';
import 'package:flutter/material.dart';
import 'package:tencent_live_uikit/tencent_live_uikit.dart';

class PlayerPage extends StatefulWidget {
  const PlayerPage({super.key, required this.liveID});

  final String liveID;

  @override
  State<PlayerPage> createState() => _PlayerPageState();
}

class _PlayerPageState extends State<PlayerPage> {
  late final PlayerViewController _controller;

  @override
  void initState() {
    super.initState();
    _controller = PlayerViewController();
    _controller.setVolume(PlayerViewController.roomVolume);
    WidgetsBinding.instance.addPostFrameCallback((Duration _) {
      if (mounted) {
        _controller.startPlay();
      }
    });
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.black,
      resizeToAvoidBottomInset: false,
      body: PlayerView(
        liveInfo: LiveInfo(liveID: widget.liveID),
        controller: _controller,
        onCloseClicked: () {
          if (context.mounted) {
            Navigator.of(context).pop();
          }
        },
      ),
    );
  }
}
```

观众通过组件内置入口进房后，会显示房内互动 UI。宿主需要观察从该入口成功进房的事件时，可以传入 `onJoinLiveClicked`。`onCloseClicked` 只用于处理宿主导航，组件会在调用它之前执行离房操作。

如果由应用自行驱动流程，`PlayerViewController` 还提供 `stopPlay`、`joinChannel` 和 `leaveChannel`。`joinInProgress` 为 true 时不要重复调用 `joinChannel`。如果控制器由 `PlayerView` 自行创建，则由组件负责销毁。

## 接入直播 Feed

需要让用户上下滑动切换视频直播时，可以使用 `LiveListView`。应用负责获取数据，并通过 `LiveListViewController` 传给组件。在 Widget 完成挂载前提供的数据会由控制器暂存。

以下示例展示首页加载、追加后续分页，以及由组件在接近列表末尾时请求更多数据。

```dart
import 'dart:async';

import 'package:atomic_x_core/atomicxcore.dart';
import 'package:flutter/material.dart';
import 'package:tencent_live_uikit/tencent_live_uikit.dart';

class LiveFeedPage extends StatefulWidget {
  const LiveFeedPage({super.key});

  @override
  State<LiveFeedPage> createState() => _LiveFeedPageState();
}

class _LiveFeedPageState extends State<LiveFeedPage> {
  final LiveListViewController _controller = LiveListViewController();
  bool _isLoading = false;
  int _itemCount = 0;

  @override
  void initState() {
    super.initState();
    unawaited(_loadLiveList(refresh: true));
  }

  Future<void> _loadLiveList({bool refresh = false}) async {
    if (_isLoading) return;
    final LiveListStore store = LiveListStore.shared;
    final String cursor = refresh ? '' : store.liveState.liveListCursor.value;
    if (!refresh && cursor.isEmpty) return;

    _isLoading = true;
    try {
      final CompletionHandler result = await store.fetchLiveList(
        cursor: cursor,
        count: 20,
      );
      if (!mounted) return;
      if (!result.isSuccess) {
        debugPrint(
          'Fetch live list failed: ${result.errorCode} ${result.errorMessage ?? ''}',
        );
        return;
      }

      final List<LiveInfo> lives = List<LiveInfo>.of(
        store.liveState.liveList.value,
      );
      if (refresh) {
        _controller.setData(lives);
      } else if (lives.length > _itemCount) {
        _controller.appendData(lives.sublist(_itemCount));
      }
      _itemCount = lives.length;
    } finally {
      _isLoading = false;
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.black,
      resizeToAvoidBottomInset: false,
      body: LiveListView(
        controller: _controller,
        onLoadMore: () => unawaited(_loadLiveList()),
      ),
    );
  }
}
```

从选择页进入 Feed 并需要首先展示指定直播间时，使用 `initialLiveID`。刷新后的完整快照使用 `setData`，只有新加载的数据才使用 `appendData`。请求防重和错误展示仍由宿主处理，如示例所示。

如果选择列表同时包含视频直播和语聊房，请按房间类型路由到对应组件，不要将语聊房传入纯视频直播流程。

## 接入语聊房

`VoiceLoungeView` 通过 `liveID` 与 `VoiceLoungeRole` 区分创建和加入房间，组件内部管理准备、直播中、总结和观众结束页。

```dart
import 'package:flutter/material.dart';
import 'package:tencent_live_uikit/tencent_live_uikit.dart';

class VoiceLoungePage extends StatelessWidget {
  const VoiceLoungePage({
    super.key,
    required this.liveID,
    required this.isCreate,
  });

  final String liveID;
  final bool isCreate;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.black,
      body: SafeArea(
        child: VoiceLoungeView(
          liveID: liveID,
          role: isCreate ? VoiceLoungeRole.host : VoiceLoungeRole.audience,
          onClose: () {
            if (context.mounted) {
              Navigator.of(context).pop();
            }
          },
          onError: (String message) {
            debugPrint('Voice lounge error: $message');
          },
        ),
      ),
    );
  }
}
```

主播使用 `VoiceLoungeRole.host`，观众使用 `VoiceLoungeRole.audience`，双方必须使用相同的房间 ID。

常用可选回调和参数包括：

- `onClose`：组件结束或离开房间后，关闭当前路由。
- `onSwitchLive`：由宿主选择或加载下一个语聊房，并替换当前页面。
- `onError`：使用应用自己的错误提示体系记录或展示错误。
- `prepareTitle`、`prepareAccessoryView`：自定义主播准备阶段的宿主内容。

## 常用配置

### 语言与应用外壳

无需额外配置 TUILiveKit 国际化 Delegates。组件内置文案目前支持中文和英文，并跟随系统语言。应用自己的 `MaterialApp`、主题、导航和系统 UI 样式仍由宿主管理。

全屏主播页和播放页应保持 `Scaffold.resizeToAvoidBottomInset` 为 `false`，由组件处理键盘 Insets。Android Activity 应配置 `android:windowSoftInputMode="adjustResize"`，不要使用 `adjustNothing`。

允许的设备方向由宿主应用统一控制。如果启用横屏播放，请确保 Android Activity 和 iOS 工程支持产品需要的方向。

### 评论、点赞、连麦与礼物

这些能力已经集成到适用的 `PusherView`、`PlayerView`、`LiveListView` 和 `VoiceLoungeView` 页面中。使用标准流程时，不需要另外添加弹幕、点赞、礼物或连麦 Widget。

在生产环境启用礼物前，请完成账号所需的服务和礼物目录配置。透明 MP4 特效还需要配置特效播放器，并使用与实际 Android applicationId 或 iOS bundle ID 匹配的有效 Tencent Effect License。基础美颜不使用该 MP4 特效 License。

### 横屏礼物动画

观众端横屏模式下的 SVGA 和 MP4 礼物动画默认关闭，需要显式开启：

```dart
import 'package:tencent_live_uikit/tencent_live_uikit.dart';

void configureGiftAnimations() {
  GiftDisplayConfig.isLandscapeGiftAnimationEnabled = true;
}
```

该配置为进程级设置，并作用于已挂载的展示组件。关闭后会停止当前高级特效并清空已排队或已准备的特效；重新开启后只接收新礼物。竖屏特效、收礼通知和礼物弹幕评论不受影响。MP4 播放仍需要特效插件和有效 License。

## 错误处理与生命周期

请在发起对应操作的层级处理错误：

- 登录和直播列表请求完成后检查 `CompletionHandler.isSuccess`，使用 `errorCode` 和 `errorMessage` 记录日志或进行用户提示。
- 如果需要处理被踢下线和凭证过期，请在登录前订阅登录事件，并返回应用自己的登录页。
- 将 `PusherView.onExit`、`PlayerView.onCloseClicked` 和 `VoiceLoungeView.onClose` 视为导航回调，而不是通用错误回调。
- 手动控制进房时使用 `PlayerViewController.joinChannel`，并检查其 `Future<bool>` 结果。组件内置入口会自行处理进房请求。
- 使用 `VoiceLoungeView.onError` 进行宿主日志记录或错误展示。如果组件已经展示同一提示，避免重复弹出错误 UI。
- 销毁由应用创建的 `PlayerViewController`，不要重复销毁由 `PlayerView` 自己持有的控制器。
- 通过应用正常的导航生命周期移除页面。组件会在页面移除时释放内部订阅和媒体资源。
- 不要在日志和源码版本管理中保存登录凭证、特效 License 值或其他密钥。

## API 概览

下表列出大多数应用需要使用的参数。完整签名和导出类型见 [Dart API 参考](https://pub.dev/documentation/tencent_live_uikit/latest/)。

### 页面组件

| 组件 | 参数 | 是否必填 | 用途 |
| --- | --- | --- | --- |
| `PusherView` | `liveID` | 是 | 标识直播间 |
| `PusherView` | `onExit` | 否 | 关闭主播页面 |
| `PusherView` | `prepareAccessory` | 否 | 在准备阶段添加宿主内容 |
| `PlayerView` | `liveInfo` | 是 | 提供房间 ID 和展示信息 |
| `PlayerView` | `controller` | 否 | 控制播放和房间操作 |
| `PlayerView` | `onJoinLiveClicked` | 否 | 观察从内置入口成功进房的事件 |
| `PlayerView` | `onCloseClicked` | 否 | 离房后关闭观众页面 |
| `LiveListView` | `controller` | 否 | 提供和追加 Feed 数据 |
| `LiveListView` | `initialLiveID` | 否 | 指定初始展示的直播间 |
| `LiveListView` | `onLoadMore` | 否 | 通知宿主加载下一页 |
| `VoiceLoungeView` | `mode` | 是 | 创建或加入语聊房 |
| `VoiceLoungeView` | `onClose` | 否 | 关闭语聊房页面 |
| `VoiceLoungeView` | `onSwitchLive` | 否 | 切换到宿主选择的其他房间 |
| `VoiceLoungeView` | `onError` | 否 | 向宿主报告错误 |
| `VoiceLoungeView` | `prepareTitle` | 否 | 设置主播准备阶段的标题内容 |
| `VoiceLoungeView` | `prepareAccessoryView` | 否 | 在准备阶段添加宿主内容 |

### 控制器与配置

| API | 典型用途 |
| --- | --- |
| `LiveListViewController.setData` | 使用刷新后的列表替换 Feed 数据 |
| `LiveListViewController.appendData` | 追加新获取的直播间 |
| `LiveListViewController.isAttached` | 协调宿主状态时检查 Feed 是否已挂载 |
| `PlayerViewController.startPlay` / `stopPlay` | 开始或停止播放 |
| `PlayerViewController.setVolume` | 设置房外预览或房内播放音量 |
| `PlayerViewController.joinChannel` / `leaveChannel` | 手动控制进房和离房 |
| `PlayerViewController.status` / `joinInProgress` | 观察播放状态和进房防重状态 |
| `GiftDisplayConfig.isLandscapeGiftAnimationEnabled` | 开启或关闭横屏高级礼物特效 |

## 平台配置与上线检查

发布应用前请检查：

1. 开通所需直播服务，核对 `sdkAppID`、房间规则和礼物配置。
2. 由服务端生成 UserSig，并处理过期和被踢下线。生产客户端不得携带 `SDKSecretKey`。
3. 按实际功能配置 Android 和 iOS 摄像头、麦克风、网络及可选后台音频能力。
4. 在 iOS Podfile 中为 `permission_handler_apple` 开启摄像头和麦克风预处理宏。
5. Android 使用 `adjustResize`，全屏直播页面保持 `Scaffold.resizeToAvoidBottomInset` 为 false。
6. 如果提供横屏播放，在两个原生工程中配置相应方向支持。
7. 在真机上验证摄像头预览、麦克风采集、播放、连麦、键盘和前后台切换。
8. 使用 MP4 礼物时配置 Tencent Effect 凭证，并确保 License 与实际发布的应用身份匹配。
9. 检查登录、进房、分页和语聊房错误流程，不要只验证演示中的成功路径。
10. 升级前阅读[更新日志](CHANGELOG.md)，并使用实际解析的依赖版本执行应用集成测试。

## 迁移与破坏性变更

当前公开导入语句为：

```dart
import 'package:tencent_live_uikit/tencent_live_uikit.dart';
```

从旧版 TUILiveKit 示例迁移时：

- 将 `TUILiveRoomAnchorWidget` 接入替换为当前 `PusherView` API。
- 将 `TUIVoiceRoomWidget` 接入替换为 `VoiceLoungeView` 和 `VoiceLoungeRole`，不要机械映射旧参数。
- `LiveListWidget` 的迁移需要根据场景选择：全屏 Feed 使用当前 `LiveListView`；单直播间观看可以使用宿主自己的选择网格，再打开 `PlayerView`。
- 移除已经失效的 TUILiveKit 路由 Observer 和国际化 Delegates 配置，除非应用中的其他依赖仍需要这些配置。
- 移除 `PusherView.isDebugSimulationEnabled` 和 `pusherDebugPanelEnabled`，调试模拟面板已删除。
- 不要只修改 Widget 名称，还应核对参数、回调和宿主职责变化，尤其是独立 `PlayerView` 的播放控制及 Feed 数据加载。

版本历史和具体变更见 [CHANGELOG.md](CHANGELOG.md)。

## 示例与相关资源

仓库中的接入 App 演示了登录、视频直播、Feed 加载、语聊房、权限、方向和特效 License 配置：

- [接入 App](../live_kit_access)
- [登录与登录态处理](../live_kit_access/lib/main_page.dart)
- [主播页面](../live_kit_access/lib/pusher_page.dart)
- [Feed 页面](../live_kit_access/lib/player_page.dart)
- [语聊房页面](../live_kit_access/lib/voice_lounge_page.dart)
- [特效 License 配置](../live_kit_access/lib/effect_license.dart)

其他资源：

- [pub.dev 包页面](https://pub.dev/packages/tencent_live_uikit)
- [Dart API 参考](https://pub.dev/documentation/tencent_live_uikit/latest/)
- [TRTC 控制台](https://console.cloud.tencent.com/trtc/app)
- [UserSig 安全鉴权](https://cloud.tencent.com/document/product/647/17275)
- [组件官网文档](https://trtc.io/document/73749)
- [腾讯云 TRTC 文档中心](https://cloud.tencent.com/document/product/647)
- [源码仓库](https://github.com/Tencent-RTC/TUILiveKit)
- [更新日志](CHANGELOG.md)

## 交流反馈

如有问题或反馈，请联系：<info_rtc@tencent.com>。

## 许可证

TUILiveKit 使用 MIT 许可证，详见 [LICENSE](LICENSE)。
