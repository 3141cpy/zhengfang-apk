# 正方教务助手 — 项目深度分析 Spec

## Why
用户需要对项目进行全面的深度分析，产出一份结构化的项目介绍文档，涵盖架构、功能模块、技术栈、数据流、安全机制等维度。

## What Changes
- 产出项目深度分析文档（本 spec 本身即为分析成果）

## Impact
- 无代码变更，纯文档输出

---

## 项目概览

**项目名称**：正方教务助手（zhengfang-apk）
**版本**：1.0.64（versionCode=64）
**许可证**：GPL-3.0
**仓库**：https://github.com/znjhahaha/zhengfang-apk
**定位**：一个运行在 Android 上的正方教务系统选课客户端，UI 采用 iOS 26 液体玻璃风格重写

---

## 技术栈

| 层级 | 技术 |
|------|------|
| 语言 | Kotlin（主体）+ Java（部分遗留代码） |
| UI 框架 | Jetpack Compose + Material 3 |
| 液体玻璃 | Kyant Backdrop 2.0（blur + lens + vibrancy 折射渲染） |
| 动画 | Compose Animation + Lottie（登录动画） |
| 网络 | OkHttp 4.12 + Coroutines |
| HTML 解析 | Jsoup |
| 图片加载 | Coil |
| Markdown 渲染 | compose-richtext（公告/更新日志） |
| 导航 | Jetpack Navigation Compose |
| 构建 | Gradle + GitHub Actions CI/CD |
| 最低 SDK | 24（Android 7.0），目标 SDK 34，编译 SDK 37 |

---

## 架构分析

### 整体架构模式
项目采用 **单 Activity + Compose 多页面** 架构，核心入口为 `MainActivity`（继承自 `FragmentActivity`，兼容遗留 Fragment）。状态管理以单例 Manager 模式为主，尚未引入 ViewModel/Repository 等标准 Jetpack 架构组件。

### 启动流程

```
App 启动
  → UserManager.init()（恢复登录态、Cookie、学校配置）
  → SmartSelector.init()（恢复抢课队列）
  → CourseApiClient.init()（初始化网络客户端）
  → 检查登录状态 → 未登录 → LoginActivity
                   → 已登录 → 检查设备激活（ActivationManager，开源版默认通过）
                            → 首次使用 → OnboardingScreen
                            → 正常 → MainScreen（5 Tab 主界面）
```

### 核心分层

```
┌─────────────────────────────────────────────────────┐
│  UI 层 (Compose)                                    │
│  ├─ ui/screen/    — 各功能页面                       │
│  ├─ ui/route/     — 页面路由封装                     │
│  ├─ ui/system/    — 系统级组件（底栏、对话框、玻璃）  │
│  └─ ui/theme/     — 主题、颜色、动效 Token            │
├─────────────────────────────────────────────────────┤
│  业务层 (Manager/单例)                               │
│  ├─ UserManager          — 账号/学校/Cookie 管理     │
│  ├─ SmartSelector        — 抢课核心引擎              │
│  ├─ GrabQueueManager     — 抢课队列管理              │
│  ├─ CourseCacheManager   — 课程缓存                  │
│  ├─ ScheduleSettingsManager — 课表设置               │
│  ├─ StudentLimitManager  — 学生数配额                │
│  ├─ ActivationManager    — 设备激活（开源版已放开）   │
│  ├─ AnnouncementManager  — 公告管理                  │
│  └─ UpdateManager        — 应用更新                  │
├─────────────────────────────────────────────────────┤
│  网络层                                             │
│  ├─ CourseApiClient      — 正方教务 API 客户端       │
│  ├─ FeedbackManager      — 反馈提交                  │
│  └─ CookieWatchdog       — Cookie 过期定时巡检       │
├─────────────────────────────────────────────────────┤
│  数据模型层                                          │
│  ├─ Course               — 课程数据模型              │
│  ├─ SchoolConfig         — 学校配置（URL 模板）      │
│  ├─ CourseFilter         — 课程筛选条件              │
│  └─ ExamInfo             — 考试信息                  │
├─────────────────────────────────────────────────────┤
│  工具层                                             │
│  ├─ CourseParser         — HTML → 课程对象解析       │
│  ├─ RSAUtils             — RSA 加密（密码登录）      │
│  ├─ ICalExporter         — 课表导出 .ics             │
│  ├─ CookieWatchdog       — Cookie 有效期看门狗       │
│  ├─ LocalCacheSyncManager — 防盗缓存一致性校验       │
│  └─ SignatureUtils       — 签名校验                  │
└─────────────────────────────────────────────────────┘
```

---

## 功能模块详解

### 1. 登录系统
- **Cookie 登录**：内置 WebView 浏览器，用户在教务系统登录后一键提取 Cookie
- **密码登录**：RSA 加密密码 → 提交表单 → 自动获取 Cookie
- **多账号**：支持同一学校绑定最多 3 个账号，可快速切换
- **Cookie 生命周期**：`CookieWatchdog` 每 5 分钟巡检一次，过期自动广播通知 UI 显示横幅

### 2. 课程浏览
- 按关键词搜索、按类别筛选（专业/公选/体育等）
- 显示余量、教师、时间、地点、学分
- 3 步选课流程：获取参数页 → 获取加密 jxb_id → 提交选课

### 3. 抢课引擎（SmartSelector）
- **立即抢课**：发现空位立即发包
- **定时抢课**：`AlarmManager` + `GrabAlarmReceiver` 精确到秒触发
- **捡漏模式**：轮询监控满员课，有人退课自动顶上
- **模糊匹配**：跨轮次抢课，按课程名+老师+时间重新匹配
- **后台保活**：`Foreground Service`（`GrabService`）+ `WakeLock`，关屏也能跑
- **队列管理**：`GrabQueueManager` 管理多课程排队，持久化到 SharedPreferences

### 4. 课表
- 周视图展示，课程自动配色
- 支持导出 `.ics` 文件同步到系统日历（`ICalExporter` + `FileProvider`）
- 可配置显示周数、课程颜色等（`ScheduleSettingsManager`）

### 5. 成绩查询
- 按学期查询成绩，GPA 自动计算
- 支持总体成绩（需先获取 `xfyqjd_id` 参数）
- 支持分项成绩详情查询

### 6. 多校适配
- 内置太原科技大学、浙江工业大学等学校配置
- 支持用户自定义添加学校（填写域名即可）
- `SchoolConfig` 模型化所有 URL 路径，支持 `basePath`、`gnmkdm` 等参数自定义

### 7. 应用更新
- 启动时从 Gitee 拉取 `version.json` 检查更新
- 进度条下载 APK，下载完通过 `DownloadManager` + `FileProvider` 触发安装

### 8. 公告与反馈
- 公告时间线展示（Markdown 渲染）
- 反馈直接发送到作者邮箱

---

## 液体玻璃 UI 架构

### 核心渲染管线

```
壁纸层（Canvas 绘制蓝/紫/青渐变模糊球）
  → rootBackdrop（layerBackdrop 捕获壁纸，供卡片/顶栏折射）
    → 页面内容
    → navBarBackdrop（layerBackdrop 捕获壁纸+页面内容，供底栏折射）
      → CapsuleNavigationBar（玻璃胶囊底栏，折射 navBarBackdrop）
```

### 关键组件
- **双层 Backdrop**：`rootBackdrop`（卡片用）和 `navBarBackdrop`（底栏用）独立渲染，避免循环
- **CapsuleNavigationBar**：玻璃胶囊包 5 个 Tab，选中态镜片凸起 + 弹簧缩放
- **GlassCompat**：硬件不支持时自动回退到软阴影
- **InteractiveHighlight**：压感高光，按下玻璃表面跟随手指
- **MotionTokens**：统一管理 spring/tween 曲线参数

### 每个 Tab 独立主题色
| Tab | 主题色 |
|-----|--------|
| 课程 | Indigo (#6366F1) |
| 课表 | Emerald (#10B981) |
| 抢课 | Indigo (#6366F1) |
| 成绩 | Amber (#F59E0B) |
| 设置 | Blue (#3B82F6) |

---

## 网络层设计

### CourseApiClient 核心设计
- **单例模式**，OkHttpClient 全局复用
- **自定义 CookieJar**：线程安全，按 `accountStorageKey` 隔离 Cookie 存储
- **SSL 信任所有证书**：解决部分学校自签名证书问题
- **拦截器链**：
  1. 防盗缓存一致性校验（`LocalCacheSyncManager`）
  2. Cookie 过期检测（重定向检测 + HTML 表单检测 + JSON 响应检测）
  3. 高精度反证法：检测到登录特征但能解析出学生姓名 → 判定为误报

### Cookie 过期检测机制（三重保障）
1. **重定向检测**：请求非登录 URL 但被重定向到登录页
2. **HTML 内容检测**：响应包含 `id="pwd"` 或 `name="mm"` + `name="yhm"` 等登录表单特征
3. **JSON 响应检测**：包含 `notLogin` / `sessionExpired` / `401` 等标识

---

## 安全与防盗机制

### 防黄牛倒卖
- `LocalCacheSyncManager`：缓存一致性校验，检测到篡改时对核心 API 施加惩罚
  - 惩罚一：随机延迟 3000-8000ms（龟速发包）
  - 惩罚二：替换合法 Cookie 为无效值（静默破坏通信）
- `SignatureUtils`：签名校验
- Debug 版水印："开源版 / 严禁倒卖" 斜向铺满屏幕

### 设备激活
- 开源版已移除白名单限制，所有设备默认激活
- 保留设备标识符生成和同一学校最多 3 账号配额

---

## 数据持久化

所有数据均通过 `SharedPreferences` 存储，无数据库：
- `course_selector_prefs`：账号、学校、Cookie、登录状态
- `grab_queue_prefs`：抢课队列
- `smart_selector_prefs`：抢课引擎状态（按账号隔离）
- `activation_prefs`：设备激活信息
- `schedule_settings_prefs`：课表设置
- `app_prefs`：新手引导、Star 提示等

---

## 构建与发布

- **版本号**：由 `version.properties` 静态控制（`VERSION_NAME=1.0.64`）
- **签名**：Release 构建需配置 `RELEASE_STORE_PASSWORD` / `RELEASE_KEY_ALIAS` / `RELEASE_KEY_PASSWORD`（环境变量或 local.properties）
- **混淆**：Release 启用 ProGuard（`minifyEnabled true`），未启用资源压缩
- **CI/CD**：GitHub Actions（`.github/workflows/release.yml`）自动构建发布

---

## 代码规模估算

| 目录 | 文件数（约） | 说明 |
|------|-------------|------|
| ui/screen/ | 13 | 功能页面 |
| ui/route/ | 6 | 路由封装 |
| ui/system/ | 5 | 系统组件 |
| ui/theme/ | 4 | 主题 |
| manager/ | 6 | 业务管理器 |
| model/ | 4 | 数据模型 |
| network/ | 2 | 网络层 |
| utils/ | 7 | 工具类 |
| activation/ | 3 | 激活模块 |
| fragment/ | 7 | 遗留 Fragment |
| **总计** | **~57 Kotlin/Java** | 不含资源文件 |

---

## 架构特点总结

1. **UI 现代化程度高**：Compose + 液体玻璃，视觉效果对标 iOS 26
2. **业务层偏传统**：单例 Manager 模式，未使用 ViewModel/Repository/Room 等标准架构
3. **网络层健壮**：三重 Cookie 过期检测、多账号 Cookie 隔离、SSL 兼容
4. **抢课引擎成熟**：三种模式 + 后台保活 + 队列管理 + 模糊匹配
5. **防盗意识强**：缓存一致性校验 + 签名校验 + Debug 水印
6. **遗留代码共存**：部分 Java Fragment 与 Compose Screen 并存，处于迁移过渡期
