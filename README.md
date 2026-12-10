G-GTG · 鸿蒙原生 Telegram 客户端
G-GTG（鹰语）是一个基于 HarmonyOS ArkTS/ArkUI 打造的第三方 Telegram 客户端，底层接入 TDLib（TDLight 分支），为鸿蒙设备提供原汁原味的即时通讯体验。
✨ 特性
•
完整 TD 接入 — 封装 TdClient / TdUpdateReceiver，覆盖认证登录、消息收发、聊天列表与文件夹、会话详情等核心链路
•
精致消息渲染 — 文本、剧透（Spoiler）、TGS 动画贴纸、头像调色板、消息气泡与引用样式
•
媒体与文件 — 独立的下载中心与下载管理器，支持图片、文件、贴纸包按需加载
•
代理全支持 — HTTP / SOCKS5 / MTProto 三种模式独立配置与持久化，内置连通性测速（含看门狗超时保护）
•
原生鸿蒙设计 — 玻璃拟态效果（glassEffect）全局联动、自定义全局背景图、无标题栏全手势导航，对齐官方 Telegram 视觉语言
•
系统级能力 — 推送通道（PushAbility）、备份扩展、偏好设置持久化（preferences）
🛠 技术栈
层级
技术
UI
ArkTS / ArkUI（V1 状态管理）
通信
TDLight（td_api）原生桥接
平台
HarmonyOS / OpenHarmony
持久化
preferences / 沙箱文件
📁 结构速览
entry/src/main/ets/
├── td/        # TDLib 客户端封装、更新分发、下载管理
├── chat/      # 会话列表、聊天页、消息渲染、贴纸/剧透
├── auth/      # 登录认证（含国家码）
├── push/      # 系统推送
└── pages/     # 主入口与页面路由
