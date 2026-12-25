# @gycrosskit/permission-native

> 私有 OHPM 候选 `2.0.3`，Maven 与 iOS Git Pod 沿用 `2.0.1`。发布与精确消费状态见对应发布回执。

鸿蒙包通过私有 OHPM 发布，使用前核对精确版本 Jenkins 回执与 Registry 安装结果。

相机、麦克风和前台定位权限状态与申请。HAR 目标 API 22，最低兼容 API 14。

已公开导出 GycPermission / GycPermissionStatus / GycPermissionHandler；既有渠道历史状态见根 README。Android 运行时权限执行器属于 Maven permission-core，不在本 HAR。

```sh
ohpm install @gycrosskit/permission-native@2.0.3
```

```typescript
import { GycPermissionService } from '@gycrosskit/permission-native';
const service = new GycPermissionService();
const status = await service.request(context, 'CAMERA');
```

宿主提供 UIAbilityContext、权限声明和申请时机。状态为 NOT_DETERMINED/GRANTED/LIMITED/DENIED/RESTRICTED/UNSUPPORTED。扩展能力 key 通过 `new GycPermissionService(handlers)` 注册，未注册返回 UNSUPPORTED，不能覆盖内置 key；每页 receiver 可用无参宿主子类 `super(service)` 注入，具体 API 见接入指南的“宿主扩展能力”。Kuikly 注册 GycPermissionModule，页面结束时 Kotlin PermissionModule.dispose()；不提供后台定位或设置页跳转。

### HarmonyOS 旧版权限判断

API 20 及以上直接读取系统状态。API 14–19 只能查到是否授权，粗略定位已授权而精确定位未授权时仍返回 `LIMITED`。未授权且本进程没有拒绝记录时返回 `NOT_DETERMINED`，允许说明用途后申请。系统回执为拒绝且复查仍未授权时返回 `DENIED`，即使系统未再次弹窗，也允许宿主在重试时提供手动检查设置的入口。旧系统无法据此准确区分用户拒绝与策略限制，不保证设置可恢复。无效申请不会记为拒绝。

各页面共享本进程的拒绝记录。设置返回时重新检查真实授权，授权后清除记录。重启后首次使用可能再次说明并尝试申请。宿主扩展能力仍由其 handler 判断。

[完整接入指南](https://github.com/gycrosskit/permission/blob/main/docs/接入指南.md) · [开发与验证](https://github.com/gycrosskit/permission/blob/main/docs/开发与验证.md) · [版本](https://github.com/gycrosskit/permission/releases) · [问题反馈](https://github.com/gycrosskit/permission/issues)。

Apache-2.0，见 [LICENSE](LICENSE)。
