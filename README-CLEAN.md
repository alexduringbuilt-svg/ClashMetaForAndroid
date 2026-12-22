# CMFA Clean（自编译纯净无 Root 版）

基于官方 [`MetaCubeX/ClashMetaForAndroid`](https://github.com/MetaCubeX/ClashMetaForAndroid) 与官方 [`MetaCubeX/mihomo`](https://github.com/MetaCubeX/mihomo) 源码在 GitHub Actions 上直接编译，仅打入 1 个约 45 行、完全可审计的补丁 [`patches/mihomo-http-freeflow.patch`](patches/mihomo-http-freeflow.patch)。

## 与网上魔改包（Mihomo X / K）的区别

- **零预编译闭源内核**：内核源码与补丁全部公开可审。
- **零高危后门风险**：无 Root CGI `exec.sh`、无 `0.0.0.0:9091` 无密码控制口、无 `flow.mxzu.net` 明文 HTTP 接口。
- **零敏感权限**：不申请无障碍权限、不申请无线调试 ADB 权限、无需 Root 或解 BL 锁。
- **防跳点优化**：模板默认关闭 IPv6、拦截 QUIC（UDP 443）与 STUN（3478/5349/19302），并拒绝未匹配的 UDP 流量防止偷跑通用流量。

## 补丁支持的参数

- `path: "@定向域名"`（如 `@tms.dingtalk.com`、`@gw.alicdn.com`）
- `del-host: true`（同时兼容 `del_host: true`）
- `headers.With-At: "定向域名"`
- `headers.Baidu-Direct: "true"`

## 使用方法

1. 从本仓库 **Releases** 下载 `*-arm64-v8a-release.apk` 并安装（通用机型也可下载 `*-universal-release.apk`）。
2. 同时下载或导入配置文件：
   - **仅本机使用**：[`templates/unicom-freeflow-safe.yaml`](templates/unicom-freeflow-safe.yaml)
   - **给电脑/另一台手机开热点共享**：[`templates/unicom-hotspot-safe.yaml`](templates/unicom-hotspot-safe.yaml)
3. 打开 App →「配置」→「新配置」→「从文件导入」→ 选中 YAML → 保存并选中。
4. 启动后在「代理」页把 **`整机出口`** 切换到你套餐对应的直连组（例如 `百度直连`、`钉钉直连`、`自定义混淆`），优先测速选择延迟低的联通节点。
5. **热点共享步骤**（简易代理版，权限最干净）：
   - 手机导入并启动 `unicom-hotspot-safe.yaml`
   - 打开手机个人热点
   - 在另一台手机/电脑连接该热点，在 Wi-Fi 高级设置里选择「手动代理」：
     - 主机名：开热点手机的网关 IP（安卓常见为 `192.168.43.1`，或查看连接后的「路由器/网关」地址）
     - 端口：`7890`
   - 用完后建议切回 `unicom-freeflow-safe.yaml` 或关闭代理。
6. **强烈建议先小流量实测**：打开中国联通 App 核对扣减的是定向流量还是通用流量，并尽量避免长时间大流量挂机触发风控。
