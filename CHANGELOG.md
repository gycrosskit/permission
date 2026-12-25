# 更新日志

## HAR 2.0.3（候选）

- HAR 最低版本调整为 HarmonyOS 5.0.2（API 14），目标 API 22 不变。API 14–19 通过应用访问令牌和申请回执判断授权与重试，API 20 及以上保留系统权限状态查询。

## 2.0.1（统一版本候选，未发布）

- Maven 与 Git Pod 补齐至 2.0.1；HAR/OHPM 沿用既有 har-2.0.1，不重新构建或提交。
- Git Pod receiver 与 native-1.0.1 源码完全相同，Native 1.x → 2.0.1 仅统一渠道编号；Maven 2.0 已有枚举/handler ABI 迁移要求继续保留，宿主 Shared framework 仍须按实际依赖重建。
- 保留 dev 的 JDK21 构建配置，源码 JVM 目标不变；候选构建、冻结摘要与公开消费另验，旧标签和历史发行记录保留。

## Native 1.0.1 / HAR 2.0.1

- iOS Git Pod 使用 `native-1.0.1`，HAR/OHPM 使用 `har-2.0.1`；Maven 保留 `2.0.0`，不重发未修改的 KMP 产物。
- Renderer 版本由宿主选择：Pod 声明 `>= 2.29.1, < 3.0`，HAR 声明 `^2.29.1`；范围不代替实际消费验证。
- 旧 Tag/归档/摘要保持不变；发布与精确公开消费状态见对应 Release，设备验收单独记录。

## 2.0.0（待发布）

- 新增宿主能力 key、`PermissionRegistry` / `PermissionHandler` 与可配置的 `requestWithFlow`；旧 `AppPermission` 三方法保留。
- major 迁移：`PermissionStatus` 新增 `UNSUPPORTED`，Android 执行器新增 `RESTRICTED` / `SETTINGS_REQUIRED`；消费者穷举分支需更新。`IosPermissionModuleHandler` 构造参数由 `IosPermissionPlatform` 替换为 `PermissionPlatform`，旧构造 ABI 不保留，须重建宿主 Shared framework。
- Android 一次授权失效后允许再次申请；设置恢复提示基于实际重试的明确拒绝，不由旧历史或空回执推断。桥接取消覆盖扩展查询，真实系统申请屏障仍归原生 owner。
- Maven 与 HAR 配套 `2.0.0`；Swift receiver 源码未变，Git Pod 保留精确 tag `1.0.0`。新版本 SDK 回归、冻结产物、发布与公开消费另验；迁移见[接入指南](docs/接入指南.md#从-100-迁移到-200)。

## 1.0.0（2026-10-26）

- Maven、iOS Pod 与 OHPM 统一版本为 1.0.0；同仓模块使用同版，Kuikly 配套保持 2.29.1。
- 本地源码/产物消费与设备、远程发布验收分别记录；不覆盖旧标签或修改历史发布字节。

## 0.1.8（发布候选，2026-10-08）

等待原生权限请求终态再释放 owner，取消的调用方不再导致下一次请求抢占。HAR 0.1.6 沿用。

## 0.1.7（2026-10-08）

- Android设备策略限制返回RESTRICTED；设置恢复已决定状态不重复请求；整理平台差异。
- 更新功能、测试覆盖与平台差异文档；设备业务验收范围保持明确。

## 0.1.4（待发布）

iOS 定位权限等待被后台取消时，continuation 身份判断与清理排回 Main。补齐 Android 生命周期绑定和共享权限历史的线程合同；Maven 制品与远程消费待验，HAR 保持 `0.1.2`。

## 0.1.3

修复 Kuikly 回调已完成但协程尚未消费时页面销毁的迟交付；iOS 权限查询/申请内部使用主线程，定位 manager 在主线程延迟创建。移除未使用的 Compose 构建依赖，并补齐新 POM 的 Apache-2.0 元数据。

| 渠道 | 本轮版本 | 状态 |
| --- | --- | --- |
| Maven core/Kuikly | 0.1.3 | JitPack 全文件/hash 与 Android/OHOS/三 iOS 编译、Simulator 链接通过 |
| HarmonyOS HAR | 0.1.2 | 源码未变，沿用旧 Release 已验产物；OHPM 仍需核验审核结果 |


历史版本与验证范围见 [Releases](https://github.com/gycrosskit/permission/releases)；真实消费与 Registry 状态见本轮发布验收。
