# 记事本 NotePad

Android 本地记事本：Kotlin + AndroidX + SQLite，笔记只存在手机上，不联网、不申请存储权限。

这是《移动软件开发》期中实验的工程。基础代码来自课程示例 [fjnu-cse/NotePad](https://github.com/fjnu-cse/NotePad)，在此基础上完成了两项必做要求——列表显示时间戳、按标题或内容查询笔记，并做了四项附加功能：笔记分类、导出全部笔记、深色主题（界面美化）、偏好设置。另外补了排序与置顶，笔记数量多起来之后这两项用得上。

- 应用名：记事本
- 包名：`com.example.notepad`
- minSdk 24 / targetSdk 37

## 功能

### 笔记列表

列表每条显示标题、正文摘要（两行）、分类（色点 + 名称）和更新时间，时间统一格式化为 `yyyy-MM-dd HH:mm`。标题为空时显示"无标题"。标题栏副标题给出当前列表的笔记条数，没有笔记时页面中间显示一句空状态提示。

点条目进编辑页，右下角悬浮按钮新建笔记，长按条目弹出菜单：置顶 / 取消置顶、分享、删除。

### 搜索

顶部搜索框输入即过滤，标题或正文命中任意一处就保留，清空输入恢复全部。搜索与分类筛选同时生效，例如选中"工作"分类再搜"会议"，只在工作分类里找。

### 编辑

标题单行、正文多行，底部显示字数与最后修改时间。右上角保存；改过内容直接点返回，会先确认是否放弃修改。已有笔记还能从菜单分享（`ACTION_SEND` 纯文本）或删除。

### 分类

四个默认分类：工作、生活、学习、灵感，颜色取自 `colors.xml`。分类管理页可以新增和删除分类，并显示每个分类下的笔记数。删除分类后，原来属于它的笔记归为"未分类"，不会被一起删掉。

### 排序与置顶

支持按修改时间、创建时间、标题三种方式排序，列表菜单与设置页都能切换，选择会记住。置顶不受排序影响：置顶的笔记在任何排序方式下都排在最前，卡片右上角带"置顶"标记。

### 导出

列表菜单里的"导出全部笔记"把所有笔记写成一个 txt：每条带序号、标题、分类和更新时间，后面是正文与分隔线。文件位置由系统文件选择器决定，走 `ActivityResultContracts.CreateDocument`，应用不声明任何存储权限。

### 外观

设置页可以开关深色模式、调节正文字号（12–24sp，默认 16sp，带实时预览）、指定默认排序。深色模式立即生效，下次启动仍然保持。

## 实现说明

### 数据

`NoteDbHelper` 继承 `SQLiteOpenHelper`，数据库 `notepad.db`，当前版本 2（版本 1 没有 `pinned` 列，升级时用 `ALTER TABLE` 补上）。

```sql
CREATE TABLE notes (
    _id         INTEGER PRIMARY KEY AUTOINCREMENT,
    title       TEXT NOT NULL DEFAULT '',
    content     TEXT NOT NULL DEFAULT '',
    category_id INTEGER,
    created_at  INTEGER NOT NULL,
    updated_at  INTEGER NOT NULL,
    pinned      INTEGER NOT NULL DEFAULT 0,
    FOREIGN KEY (category_id) REFERENCES categories(_id) ON DELETE SET NULL
);

CREATE TABLE categories (
    _id   INTEGER PRIMARY KEY AUTOINCREMENT,
    name  TEXT NOT NULL UNIQUE,
    color INTEGER NOT NULL
);

CREATE INDEX idx_notes_updated ON notes(updated_at);
```

`idx_notes_updated` 只对单纯按修改时间排序有用；列表默认排序以 `pinned` 打头，实测会走临时 B 树，真要消除排序开销得换成 `(pinned, updated_at)` 复合索引。分类的笔记数用相关子查询现算，不存冗余字段。

### 查询

列表数据由一条 SQL 取回，`notes` 左连接 `categories` 拿到分类名和颜色，搜索、分类筛选、排序都在数据库里做完，不在内存里二次过滤：

- 搜索：`(title LIKE ? OR content LIKE ?)`，参数是 `%关键字%`
- 分类：`category_id = ?`，与搜索条件用 `AND` 连接
- 排序：固定以 `pinned DESC` 开头，后面接 `updated_at DESC`、`created_at DESC` 或 `title COLLATE NOCASE ASC`

列表页每次条件变化都重新查一遍，没做分页和缓存。几百条笔记的量级下这样最简单，也不会出现列表与数据库不同步的问题。

### 界面

| 界面 | 类 | 主要内容 |
| --- | --- | --- |
| 笔记列表 | `NoteListActivity` | 时间戳、搜索、分类 Chip、排序、置顶、导出 |
| 编辑页 | `NoteEditorActivity` | 标题与正文、分类选择、字数统计、保存、分享、删除 |
| 分类管理 | `CategoryActivity` | 分类增删与笔记数 |
| 设置 | `SettingsActivity` | 深色模式、字号、默认排序 |

- 列表用 `RecyclerView` + `NoteAdapter`，`setHasStableIds(true)`，点击回调里用 `bindingAdapterPosition` 取位置，增删之后不会点到错位的条目。
- 编辑页用 `OnBackPressedCallback` 拦截返回，把当前标题、正文、分类跟打开时逐一比较，只有真的改过才弹"尚未保存"。
- 深色模式通过 `AppCompatDelegate.setDefaultNightMode` 切换，配色在 `values/` 和 `values-night/` 各写一套；偏好值存在 `SharedPreferences`，由 `NoteApp` 在进程启动时应用一次，各界面不用重复处理。
- 主题是 `Theme.Material3.DayNight.NoActionBar`，主色 `#6D4C41`，浅色纸面 `#FDFBF7`，深色纸面 `#17140F`。
- 四个界面都用 `applySystemBarsPadding` 给根布局补系统栏内边距，深色模式下状态栏和内容不会黏在一起。

### 其他

时间格式统一走 `TimeFormat`，列表、编辑页、导出文件共用一个 `SimpleDateFormat`。偏好读写集中在 `Prefs`，字号写入前用 `coerceIn` 限制在 12–24sp。

## 目录结构

```
NotePad/
├── app/src/main/java/com/example/notepad/
│   ├── NoteApp.kt                 启动时应用深色 / 浅色模式
│   ├── data/
│   │   ├── Note.kt                笔记、分类的模型与排序枚举
│   │   ├── NoteDbHelper.kt        建表、查询、增删改
│   │   └── Prefs.kt               深色模式、字号、默认排序
│   ├── ui/
│   │   ├── NoteListActivity.kt    列表、搜索、筛选、排序、导出
│   │   ├── NoteAdapter.kt         笔记卡片适配器
│   │   ├── NoteEditorActivity.kt  编辑页
│   │   ├── CategoryActivity.kt    分类管理
│   │   ├── CategoryAdapter.kt     分类列表适配器
│   │   └── SettingsActivity.kt    设置页
│   └── util/
│       ├── TimeFormat.kt          时间戳格式
│       └── Insets.kt              系统栏内边距
├── app/src/main/res/
│   ├── layout/                    四个界面、笔记与分类列表项
│   ├── menu/                      列表菜单、编辑页菜单
│   ├── drawable/                  矢量图标与形状
│   └── values/、values-night/     文案、配色、样式、主题
├── gradle/libs.versions.toml      依赖与插件版本
└── README.md
```

## 构建与运行

| 项目 | 要求 |
| --- | --- |
| Android Studio | 2026.1 及以上（需支持 AGP 9.3） |
| JDK | 17 及以上，用 Android Studio 自带的 JBR 即可 |
| Android SDK | Platform 37、Build-Tools 36 |
| Gradle | 9.5，工程内 Wrapper 已固定 |
| AGP / Kotlin | 9.3.0 / 2.2.10（AGP 9 内置 Kotlin 支持） |

用 Android Studio 打开工程，等待 Gradle 同步结束，运行 `app` 模块。命令行构建与安装：

```bash
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

依赖仓库按国内网络配置，`settings.gradle.kts` 里的顺序是：

1. 腾讯云 `mirrors.cloud.tencent.com/nexus/repository/maven-public/`，这个地址同时代理 Maven Central 和 Google Maven
2. 阿里云 `maven.aliyun.com/repository/google`、`maven.aliyun.com/repository/public`（以及插件用的 `gradle-plugin`）
3. 官方 `google()`、`mavenCentral()`、`gradlePluginPortal()`，镜像缺包时兜底

Gradle 发行包同样指向 `mirrors.cloud.tencent.com/gradle/gradle-9.5.0-bin.zip`，并保留了官方 SHA-256 校验值，首次同步不需要代理。如果某个依赖在镜像上返回 404，把前两条镜像注释掉、只留官方仓库再同步一次即可。

`local.properties` 里的 `sdk.dir` 是本机 SDK 路径，已被 `.gitignore` 排除，换机器后由 Android Studio 重新生成。

## 数据与权限

- 笔记与分类都保存在本机 `notepad.db`，没有云同步，卸载应用数据一并清除。
- 没有实现 `ContentProvider`：应用不向其他应用分享数据，也不需要跨进程访问。
- 权限清单为空。导出走系统文件选择器返回的 URI，分享交给系统的文本分享面板，都不需要申请权限。

## 已知限制

- SQLite 读写都在主线程。笔记在几百条以内感觉不到卡顿，如果要支撑更大的数据量，应该换 Room 并把查询放进协程。
- 只有纯文本，没有图片、语音、提醒和待办。
- 分类颜色按名称哈希从四个颜色里挑，新建分类时确定，之后不能改。
- 搜索用 `LIKE`，没有分词和全文索引，也不支持拼音首字母。

## 推送到 GitHub

仓库已初始化为 `main` 分支并完成首次提交，本地没有未提交的改动。在 GitHub 新建一个空仓库（不要勾选自动生成 README），然后：

```bash
git remote add origin https://github.com/<用户名>/NotePad.git
git push -u origin main
```

之后的改动按平常流程走：

```bash
git add .
git commit -m "说明这次改了什么"
git push
```

## 参考

- 课程示例：[fjnu-cse/NotePad](https://github.com/fjnu-cse/NotePad)
- [SQLiteOpenHelper](https://developer.android.com/reference/android/database/sqlite/SQLiteOpenHelper)
- [保存数据到本地数据库](https://developer.android.com/training/data-storage/sqlite)