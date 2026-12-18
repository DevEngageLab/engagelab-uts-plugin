## 1.1.9（2026-12-18）
1. Android SDK 及厂商插件升级至 5.5.5，iOS SDK 升级至 5.5.3。
2. Android 使用 EngageLab Maven 仓库，云端打包需 HBuilderX 4.36 及以上版本。
3. 新增 Android `setThirdConfig(thirdConfig)` 接口，可在 `initPush` 前配置小米、魅族和 OPPO 厂商参数，补充 Demo 和接口说明。
4. 已知 bug 修复。

## 1.1.8（2026-10-27）
1. Android SDK 依赖升级至 5.5.3，iOS SDK 保持 5.4.4。
2. 新增 `requestVivoSubscribeChannel(channelIds)`，请求 vivo 通知渠道订阅；最终结果通过 `onCommandResult` 返回（`cmd = 2013`）。
3. vivo Push SDK 升级至 4.1.7.0_517，补充接口说明及按钮调用示例。
4. 修复 Android UTS 编译时可选采集开关的空值判断与布尔值赋值，保留显式 false 和未传参时的既有行为。

## 1.1.7（2026-09-20）
1. Android SDK 及厂商插件升级至 5.5.1，iOS SDK 保持 5.4.4。
2. 插件 Android 端新增 `requestSubscribeChannel(channelIds)` 小米消息频道订阅接口；结果通过 `addEventCallBack` 注册的 `onCommandResult` 事件返回（小米订阅命令 `cmd = 2012`）。
3. 小米 Push SDK 升级至 7.12.4。
## 1.1.6（2026-09-14）
1. Android SDK 及厂商插件升级至 5.5.0，iOS SDK 保持 5.4.4。
## 1.1.5（2026-09-04）
1. Android SDK 及厂商插件升级至 5.4.4，iOS SDK 保持 5.4.4。
## 1.1.4（2026-08-31）
1. iOS SDK 升级至 5.4.4，Android 主 SDK 保持 5.4.3。
## 1.1.3（2026-08-25）
1. Android 主 SDK 保持 5.4.3，vivo 厂商插件升级至 5.4.3.1，补充桌面角标权限。

## 1.1.2（2026-08-19）
1. Android SDK 升级至 5.4.3。
2. 支持 OPPO 与 vivo 厂商消息角标处理。

## 1.1.1（2026-07-17）
1. update ios sdk 5.4.1 & android sdk 5.4.2
2. 新增 reportCustomDisplay(messageId, platform, platformMessageId)：上报自定义消息展示数据（Android 需 platform/platformMessageId，iOS 仅需 messageId）
3. 新增 reportCustomClick(messageId, platform, platformMessageId)：上报自定义消息点击数据，参数同上
4. android 5.4.2: 新增 onVoipMessage 回调（VoIP 消息，支持小米/OPPO/vivo/荣耀四大厂商通道），已接入插件 wrapper
## 1.1.0（2026-05-28）
1. update ios sdk 5.4.0 & android sdk 5.4.0
2. android 5.4.0: AndroidId 默认不再采集，CollectControl 中 aid 字段已废弃
3. android 5.4.0: 小米厂商 SDK 从 6.0.1 升级至 7.9.2
## 1.0.9（2026-05-15）
adjust support version
## 1.0.8（2026-05-15）
1. Fix the iOS compilation failure issue.
## 1.0.7（2026-01-20）
1. update ios sdk 5.3.0 & android sdk 5.3.0
2. android update setCollectControl api, add aid parameter support
## 1.0.6（2025-10-24）
1. update ios sdk 5.2.0 & android sdk 5.2.0
2. android add setCollectControl api
3. android change minSdkVersion to 23
## 1.0.5（2025-08-08）
1. update ios sdk 5.1.0 & android sdk 5.1.0
2. add setEnableResetOnDeviceChange api
## 1.0.3（2025-03-07）
iOS：
1. add api: getNotiAuth 
2. add PrivacyInfo.xcprivacy file 
3. add onNotificationStatus and onConnectStatus event callback
4. setbadge function add " clean local notification badge count" ability
## 1.0.2（2025-03-05）
update ios version to 4.5.1, and add UTS.entitlements file
## 1.0.1（2025-03-03）
add fcm and huawei dependencies
## 1.0.0（2025-02-28）
1. firset version support push
