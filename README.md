# 记事本 NotePad

《移动软件开发》期中实验工程：一个本地记事本，笔记只存在手机的 SQLite 数据库里，不联网、不申请存储权限。

实验要求的**两项基本功能**（列表显示时间戳、按标题或内容搜索）已完成；在此之外做了**六项扩展功能**：笔记分类、分类管理、三种排序、置顶、导出全部笔记、深色模式与正文字号设置。另外补了分享、字数统计、未保存提醒、空状态提示等使用细节。

> 与课程示例 [fjnu-cse/NotePad](https://github.com/fjnu-cse/NotePad) 的关系：示例是 Java + ContentProvider 的实现，本工程按实验要求重新组织代码，**没有沿用示例源码**，示例只作为功能范围与验收口径的参照。

| 项目 | 内容 |
| :--- | :--- |
| 应用名 / 包名 | 记事本 / `com.example.notepad` |
| 开发语言 | Kotlin（AGP 9 内置 Kotlin 2.2.10） |
| 构建环境 | Android Gradle Plugin 9.3.0、Gradle 9.5.0、JDK 17 及以上 |
| 编译与目标版本 | `compileSdk 37`、`minSdk 24`（Android 7.0）、`targetSdk 37` |
| 依赖 | `core-ktx 1.13.1`、`appcompat 1.7.0`、`material 1.12.0`、`recyclerview 1.4.0`、`constraintlayout 2.2.1` |
| 数据库 | SQLite `notepad.db`，版本 2；表 `notes`、`categories` |
| 验证设备 | Android 17（API 37）模拟器 `Medium_Phone`，1080 × 2400 |
| 运行截图 | `docs/screenshots/` 下 12 张，全部由模拟器实拍，本文逐节引用 |

---

## 目录

- [一、评分点对照](#一评分点对照)
- [二、基本功能实现](#二基本功能实现)
  - [2.1 列表显示笔记时间戳](#21-列表显示笔记时间戳)
  - [2.2 按标题或内容搜索](#22-按标题或内容搜索)
- [三、扩展功能实现](#三扩展功能实现)
  - [3.1 笔记分类与分类管理](#31-笔记分类与分类管理)
  - [3.2 三种排序](#32-三种排序)
  - [3.3 一键置顶](#33-一键置顶)
  - [3.4 导出全部笔记](#34-导出全部笔记)
  - [3.5 深色模式与正文字号](#35-深色模式与正文字号)
  - [3.6 分享与编辑页细节](#36-分享与编辑页细节)
- [四、技术实现](#四技术实现)
- [五、运行与验证](#五运行与验证)
- [六、已知限制](#六已知限制)
- [七、推送到 GitHub](#七推送到-github)
- [八、参考资料](#八参考资料)

---

## 一、评分点对照

### 1.1 基本功能（两项，共 10 分）

| # | 实验要求 | 完成情况 | 主要实现位置 | 对应截图 |
| :---: | :--- | :--- | :--- | :--- |
| 1 | 笔记列表显示条目时间戳 | 已完成：列表每条显示 `yyyy-MM-dd HH:mm` 修改时间；编辑页顶部同步显示修改时间与字数 | `data/NoteDbHelper.kt`（`updated_at` 列）、`ui/NoteAdapter.kt`（绑定 `tvTime`）、`util/TimeFormat.kt`、`item_note.xml` | [01 列表时间戳](#21-列表显示笔记时间戳) |
| 2 | 添加笔记查询功能（按标题或内容） | 已完成：顶栏搜索框输入即过滤，标题、正文任意一处命中即保留；与分类筛选叠加生效；无结果时给出专用空状态 | `ui/NoteListActivity.kt`（`loadNotes` / `TextWatcher`）、`data/NoteDbHelper.kt`（`listNotes`） | [02 搜索结果](#22-按标题或内容搜索)、[12 无结果](#22-按标题或内容搜索) |

### 1.2 扩展功能（每项 4 分，评分上限 8 分；本工程实现 6 项）

| # | 扩展功能 | 具体做了什么 | 主要实现位置 | 对应截图 |
| :---: | :--- | :--- | :--- | :--- |
| 1 | 笔记分类 | 内置工作/生活/学习/灵感四个分类；列表顶部胶囊切换分类；编辑页可改所属分类；分类管理页可增删分类并显示每个分类的笔记数 | `data/NoteDbHelper.kt`、`ui/CategoryActivity.kt`、`ui/NoteListActivity.kt`（`rebuildCategoryChips`） | [03](#31-笔记分类与分类管理)、[10](#31-笔记分类与分类管理)、[04](#31-笔记分类与分类管理) |
| 2 | 三种排序 | 修改时间 / 创建时间 / 标题，列表菜单与设置页均可切换，选择持久化 | `NoteDbHelper.listNotes`（`ORDER BY`）、`ui/NoteListActivity.kt`（`changeSort`）、`data/Prefs.kt` | [05](#32-三种排序) |
| 3 | 一键置顶 | 长按菜单置顶 / 取消置顶，置顶条目始终排在列表最前，卡片右上角有「置顶」标记 | `NoteDbHelper.setPinned`、`NoteListActivity.showNoteActions`、`item_note.xml`（`tvPinned`） | [06](#33-一键置顶)、[01](#33-一键置顶) |
| 4 | 导出全部笔记 | 菜单导出，系统文件选择器指定位置，写出带序号、标题、分类、时间与正文的 txt | `NoteListActivity.exportAll`（`ActivityResultContracts.CreateDocument`） | [09](#34-导出全部笔记) |
| 5 | 深色模式与字号 | 设置页开关深色模式（立即生效、重启保持）；正文字号 12–24sp 可调并带实时预览 | `NoteApp.kt`、`data/Prefs.kt`、`ui/SettingsActivity.kt`、`values-night/` | [07](#35-深色模式与正文字号)、[08](#35-深色模式与正文字号)、[11](#35-深色模式与正文字号) |
| 6 | 分享笔记 | 列表长按菜单或编辑页菜单把标题、正文、时间以纯文本发出 | `NoteListActivity.shareNote`、`NoteEditorActivity.share` | [06](#36-分享与编辑页细节) |

---

## 二、基本功能实现

### 2.1 列表显示笔记时间戳

#### 涉及文件

- `app/src/main/java/com/example/notepad/data/NoteDbHelper.kt`
- `app/src/main/java/com/example/notepad/ui/NoteAdapter.kt`
- `app/src/main/java/com/example/notepad/util/TimeFormat.kt`
- `app/src/main/java/com/example/notepad/ui/NoteEditorActivity.kt`
- `app/src/main/res/layout/item_note.xml`

#### 实现方法

1. **数据库层面先有值**：`notes` 表用 `created_at`、`updated_at` 两列存毫秒时间戳。插入时两者同时写 `System.currentTimeMillis()`；`update()` 只刷新 `updated_at`，所以「修改时间」始终是最后一次保存的时间。
2. **列表查询把时间带出来**：`listNotes` 的 SELECT 里包含 `n.updated_at`，`NoteAdapter` 读到 `Note.updatedAt` 后交给 `TimeFormat.format()` 格式化成 `yyyy-MM-dd HH:mm`，填进卡片右下角的 `tvTime`。
3. **格式统一**：列表、编辑页副标题、导出文件都走 `util/TimeFormat.kt` 里的同一个 `SimpleDateFormat`，避免三处各写一套格式。
4. **编辑页同步**：打开已有笔记时把 `updatedAt` 写到 Toolbar 副标题；底部信息行显示「字数 / 修改时间」，保存后再进列表就能看到新时间。

#### 界面效果

列表每条卡片是「标题 + 两行正文摘要 + 分类（色点 + 名称）+ 修改时间」的结构，时间固定在卡片右下角，扫一眼就能分辨新旧。

<p align="center">
  <img src="docs/screenshots/01-list-timestamp.png" width="300" alt="笔记列表：标题、摘要、分类与修改时间" />
</p>

编辑页顶部同样给出时间信息：

<p align="center">
  <img src="docs/screenshots/04-editor.png" width="300" alt="编辑页：修改时间与字数统计" />
</p>

#### 核心代码

时间格式只有一处定义：

```kotlin
// util/TimeFormat.kt
object TimeFormat {
    private val full = SimpleDateFormat("yyyy-MM-dd HH:mm", Locale.getDefault())

    fun format(millis: Long): String = full.format(Date(millis))
}
```

适配器把时间戳绑到卡片上，同时处理置顶标记与分类色点：

```kotlin
// ui/NoteAdapter.kt —— onBindViewHolder
holder.title.text = note.title.ifBlank { context.getString(R.string.untitled) }
holder.snippet.text = note.content.replace('\n', ' ').trim()
holder.snippet.visibility = if (note.content.isBlank()) View.GONE else View.VISIBLE
holder.time.text = TimeFormat.format(note.updatedAt)
holder.pinned.visibility = if (note.pinned) View.VISIBLE else View.GONE

if (note.categoryName != null) {
    holder.category.text = note.categoryName
    holder.category.visibility = View.VISIBLE
    holder.dot.backgroundTintList = ColorStateList.valueOf(note.categoryColor)
}
```

写入侧保证时间会变：

```kotlin
// data/NoteDbHelper.kt
fun update(id: Long, title: String, content: String, categoryId: Long?) {
    val values = ContentValues().apply {
        put(COL_TITLE, title)
        put(COL_CONTENT, content)
        if (categoryId == null) putNull(COL_CATEGORY) else put(COL_CATEGORY, categoryId)
        put(COL_UPDATED, System.currentTimeMillis())
    }
    writableDatabase.update(TABLE_NOTES, values, "$COL_ID = ?", arrayOf(id.toString()))
}
```

---

### 2.2 按标题或内容搜索

#### 涉及文件

- `app/src/main/java/com/example/notepad/ui/NoteListActivity.kt`
- `app/src/main/java/com/example/notepad/data/NoteDbHelper.kt`
- `app/src/main/res/layout/activity_note_list.xml`（搜索框 `etSearch`）
- `app/src/main/res/values/strings.xml`（提示文案与空状态）

#### 实现方法

1. **输入即过滤**：搜索框用 `TextWatcher.afterTextChanged` 拿到当前文本，交给 `loadNotes()`。没有多余的「搜索」按钮，删字也能立刻回到完整列表。
2. **查询放在 SQL 里**：`NoteDbHelper.listNotes(keyword, categoryId, sort)` 按条件拼 WHERE：关键词非空时追加 `(n.title LIKE ? OR n.content LIKE ?)`，参数是 `%关键词%`；选了分类再 `AND n.category_id = ?`。搜索、筛选、排序一条 SQL 完成，不在内存里二次过滤。
3. **结果状态分明**：列表为空时按原因给出不同提示——搜索无结果显示「没有匹配的笔记，换个关键词试试」，只选分类而无数据显示「这个分类下还没有笔记」，压根没笔记才提示新建。标题栏副标题同步显示当前列表条数。
4. **搜索与分类可叠加**：先点「学习」再搜关键词，只在学习分类里找，两个条件用 `AND` 连接。

#### 界面效果

搜 `Android`，标题命中「读书笔记：Android 开发艺术探索」、正文命中「期中实验进度」，两条同时留下：

<p align="center">
  <img src="docs/screenshots/02-search-result.png" width="300" alt="搜索结果：标题与正文同时匹配" />
</p>

搜一个不存在的词，给出专用空状态，不会让人误以为笔记被删了：

<p align="center">
  <img src="docs/screenshots/12-search-empty.png" width="300" alt="搜索无结果时的空状态提示" />
</p>

#### 核心代码

查询条件拼接（`?` 占位符传参，不做字符串拼接）：

```kotlin
// data/NoteDbHelper.kt —— listNotes
if (keyword.isNotBlank()) {
    selection.append("(${noteAlias}.$COL_TITLE LIKE ? OR ${noteAlias}.$COL_CONTENT LIKE ?)")
    val like = "%${keyword.trim()}%"
    args.add(like)
    args.add(like)
}
if (categoryId != null) {
    if (selection.isNotEmpty()) selection.append(" AND ")
    selection.append("${noteAlias}.$COL_CATEGORY = ?")
    args.add(categoryId.toString())
}
```

输入监听与空状态判定：

```kotlin
// ui/NoteListActivity.kt
search.addTextChangedListener(object : TextWatcher {
    override fun afterTextChanged(s: Editable?) {
        keyword = s?.toString().orEmpty()
        loadNotes()
    }
    // beforeTextChanged / onTextChanged 留空
})

private fun loadNotes() {
    val notes = db.listNotes(keyword, selectedCategoryId, sortOrder)
    adapter.submit(notes)
    emptyView.visibility = if (notes.isEmpty()) View.VISIBLE else View.GONE
    emptyView.setText(
        when {
            keyword.isNotBlank() -> R.string.empty_search
            selectedCategoryId != null -> R.string.empty_category
            else -> R.string.empty_notes
        }
    )
    toolbar.subtitle = getString(R.string.note_count, notes.size)
}
```

> 说明：几百条笔记的量级下每次输入直接查库没有可感知的卡顿，因此没有加防抖或 `LIKE` 索引优化；如果数据量上去，这里应该换成 `FTS` 或加防抖定时器。

---

## 三、扩展功能实现

### 3.1 笔记分类与分类管理

**涉及文件**：`data/NoteDbHelper.kt`、`data/Note.kt`、`ui/CategoryActivity.kt`、`ui/CategoryAdapter.kt`、`ui/NoteListActivity.kt`、`ui/NoteEditorActivity.kt`、`res/layout/activity_category.xml`、`res/layout/item_category.xml`

**做法**

- `categories` 表存分类名与颜色，首次建库时写入工作/生活/学习/灵感四条默认数据；`notes.category_id` 外键指向它。
- 列表顶部是一行横向可滚动的 `Chip`（全部 + 各分类），选中即按 `category_id` 过滤；分类改动后 `rebuildCategoryChips()` 重建，未分类的笔记在「全部」里出现。
- 编辑页的「分类」一行点开后是单选列表，可以直接改归属。
- 分类管理页用输入框 + 添加按钮新建分类，每条右侧是删除按钮，右侧显示该分类下的笔记数（`categories()` 里用相关子查询现算，不存冗余计数字段）。
- 删除分类只删 `categories` 行，笔记本身不动：列表左连接取不到分类名，界面显示为未分类。

**截图**

| 按分类筛选（学习） | 分类管理（含笔记数） | 编辑页分类归属 |
| :---: | :---: | :---: |
| <img src="docs/screenshots/03-category-filter.png" width="240" alt="按学习分类筛选" /> | <img src="docs/screenshots/10-category-manage.png" width="240" alt="分类管理：新增、删除与笔记数" /> | <img src="docs/screenshots/04-editor.png" width="240" alt="编辑页底部的分类与字数" /> |

**核心代码**

```kotlin
// data/NoteDbHelper.kt —— categories()：一次查出分类与笔记数
SELECT c._id, c.name, c.color,
       (SELECT COUNT(*) FROM notes n WHERE n.category_id = c._id) AS cnt
FROM categories c
ORDER BY c._id ASC
```

```kotlin
// ui/NoteListActivity.kt —— 顶部分类胶囊
categories.forEach { category ->
    val chip = buildChip(category.name, selectedCategoryId == category.id)
    chip.setOnClickListener {
        selectedCategoryId = category.id
        loadNotes()
    }
    chipGroup.addView(chip)
}
```

---

### 3.2 三种排序

**涉及文件**：`data/NoteDbHelper.kt`（`ORDER BY`）、`data/Note.kt`（`SortOrder` 枚举）、`data/Prefs.kt`、`ui/NoteListActivity.kt`、`ui/SettingsActivity.kt`、`res/menu/menu_note_list.xml`

**做法**

- `SortOrder` 枚举三个值：`UPDATED`、`CREATED`、`TITLE`，分别对应 `updated_at DESC`、`created_at DESC`、`title COLLATE NOCASE ASC`。
- 三种排序都固定以 `pinned DESC` 开头，保证置顶区永远在最上面。
- 入口有两处：列表右上角菜单的「排序」子菜单（单选，当前项打勾），以及设置页的「默认排序」单选项。选完即写入 `SharedPreferences`，下次启动沿用。

**截图**

<p align="center">
  <img src="docs/screenshots/05-sort-dialog.png" width="300" alt="列表菜单中的排序子菜单" />
</p>

**核心代码**

```kotlin
// data/NoteDbHelper.kt
val order = when (sort) {
    SortOrder.UPDATED -> "${noteAlias}.$COL_PINNED DESC, ${noteAlias}.$COL_UPDATED DESC"
    SortOrder.CREATED -> "${noteAlias}.$COL_PINNED DESC, ${noteAlias}.$COL_CREATED DESC"
    SortOrder.TITLE   -> "${noteAlias}.$COL_PINNED DESC, ${noteAlias}.$COL_TITLE COLLATE NOCASE ASC"
}
```

```kotlin
// ui/NoteListActivity.kt
private fun changeSort(order: SortOrder) {
    sortOrder = order
    Prefs.setSortOrder(this, order)
    invalidateOptionsMenu()
    loadNotes()
}
```

---

### 3.3 一键置顶

**涉及文件**：`data/NoteDbHelper.kt`（`setPinned`）、`ui/NoteListActivity.kt`（`showNoteActions`）、`res/layout/item_note.xml`（`tvPinned`）

**做法**

- 长按任意卡片弹出「笔记操作」：置顶 / 取消置顶（随当前状态切换文案）、分享、删除。
- 置顶只改 `notes.pinned` 这一个小整数列，列表重查后按 `pinned DESC` 自然浮到最前，不需要另存顺序。
- 卡片右上角的「置顶」标签由 `tvPinned` 控制，仅在 `pinned = true` 时显示。

**截图**

| 长按弹出的操作菜单 | 列表顶部的置顶笔记 |
| :---: | :---: |
| <img src="docs/screenshots/06-context-menu.png" width="270" alt="长按笔记弹出置顶、分享、删除" /> | <img src="docs/screenshots/01-list-timestamp.png" width="270" alt="置顶笔记排在列表最前并带置顶标记" /> |

**核心代码**

```kotlin
// ui/NoteListActivity.kt
private fun showNoteActions(note: Note) {
    val pinLabel = getString(if (note.pinned) R.string.menu_unpin else R.string.menu_pin)
    val actions = arrayOf(pinLabel, getString(R.string.menu_share), getString(R.string.menu_delete))
    AlertDialog.Builder(this)
        .setTitle(R.string.note_actions)
        .setItems(actions) { _, which ->
            when (which) {
                0 -> { db.setPinned(note.id, !note.pinned); loadNotes() }
                1 -> shareNote(note)
                2 -> confirmDelete(note)
            }
        }
        .show()
}
```

---

### 3.4 导出全部笔记

**涉及文件**：`ui/NoteListActivity.kt`（`createDocument` 注册、`exportAll`）

**做法**

- 菜单「导出全部笔记」先判断库里有没有笔记，空库直接 Toast 提示，不弹选择器。
- 用 `ActivityResultContracts.CreateDocument("text/plain")` 拉起系统文件选择器，用户自己决定存到哪里、叫什么名字，应用不声明任何存储权限，也不需要 `WRITE_EXTERNAL_STORAGE`。
- 拿到 `Uri` 后用 `contentResolver.openOutputStream()` 写文本，每条格式为：序号 + 标题、分类、时间、空行、正文、分隔线。

**截图**

<p align="center">
  <img src="docs/screenshots/09-export-picker.png" width="300" alt="导出时由系统文件选择器指定保存位置" />
</p>

**实际导出的文件内容**（7 条笔记时为 1047 字节）：

```text
1. 期中实验进度
分类：学习
时间：2026-11-29 10:17

移动软件开发期中实验：记事本的时间戳、搜索、分类筛选已经完成，
Android 端的 SQLite 查询准备再测一轮。
----------------------------------------

2. 会议纪要 11-28
分类：工作
时间：2026-11-28 11:17

讨论下周课程设计的分工：界面部分由我负责，数据层由室友补充。
下次碰头定在周三下午。
----------------------------------------
```

**核心代码**

```kotlin
// ui/NoteListActivity.kt
private val createDocument =
    registerForActivityResult(ActivityResultContracts.CreateDocument("text/plain")) { uri: Uri? ->
        if (uri != null) exportAll(uri)
    }

private fun exportAll(uri: Uri) {
    val notes = db.listNotes("", null, sortOrder)
    runCatching {
        contentResolver.openOutputStream(uri)?.bufferedWriter()?.use { writer ->
            notes.forEachIndexed { index, note ->
                writer.write("${index + 1}. ${note.title.ifBlank { getString(R.string.untitled) }}")
                writer.newLine()
                writer.write("分类：${note.categoryName ?: getString(R.string.category_none)}")
                writer.newLine()
                writer.write("时间：${TimeFormat.format(note.updatedAt)}")
                writer.newLine()
                writer.newLine()
                writer.write(note.content)
                writer.newLine()
                writer.write("----------------------------------------")
                writer.newLine()
                writer.newLine()
            }
        }
    }.onSuccess {
        Toast.makeText(this, getString(R.string.export_done, uri.toString()), Toast.LENGTH_LONG).show()
    }.onFailure { error ->
        Toast.makeText(this, getString(R.string.export_failed, error.message.orEmpty()), Toast.LENGTH_LONG).show()
    }
}
```

---

### 3.5 深色模式与正文字号

**涉及文件**：`NoteApp.kt`、`data/Prefs.kt`、`ui/SettingsActivity.kt`、`ui/NoteEditorActivity.kt`、`res/values/`、`res/values-night/`、`res/layout/activity_settings.xml`

**做法**

- 主题是 `Theme.Material3.DayNight.NoActionBar`，浅色与深色配色分别写在 `values/colors.xml` 与 `values-night/colors.xml`，主色 `#6D4C41`，浅色纸面 `#FDFBF7`，深色纸面 `#17140F`。
- `NoteApp` 在进程启动时读一次偏好，用 `AppCompatDelegate.setDefaultNightMode()` 统一设置，各界面不用各自处理。
- 设置页切换开关时立刻调用同一个 API 并 `recreate()`，效果即时可见；偏好写入 `SharedPreferences`，重启后保持。
- 字号 `SeekBar` 范围 12–24sp，默认 16sp，旁边有实时预览文字；写入前用 `coerceIn(12, 24)` 兜底。编辑页取这个值设置正文 `textSize`。

**截图**

| 设置页（浅色） | 设置页（深色） | 深色模式下的列表 |
| :---: | :---: | :---: |
| <img src="docs/screenshots/07-settings.png" width="240" alt="设置页：深色模式、字号、默认排序" /> | <img src="docs/screenshots/11-settings-dark.png" width="240" alt="深色模式下的设置页" /> | <img src="docs/screenshots/08-dark-mode.png" width="240" alt="深色模式下的笔记列表" /> |

**核心代码**

```kotlin
// NoteApp.kt
class NoteApp : Application() {
    override fun onCreate() {
        super.onCreate()
        val mode = if (Prefs.isDarkMode(this)) {
            AppCompatDelegate.MODE_NIGHT_YES
        } else {
            AppCompatDelegate.MODE_NIGHT_NO
        }
        AppCompatDelegate.setDefaultNightMode(mode)
    }
}
```

```kotlin
// data/Prefs.kt —— 字号写入前限幅
fun setFontSize(context: Context, size: Int) {
    sp(context).edit().putInt(KEY_FONT_SIZE, size.coerceIn(FONT_SIZE_MIN, FONT_SIZE_MAX)).apply()
}
```

---

### 3.6 分享与编辑页细节

**涉及文件**：`ui/NoteEditorActivity.kt`、`ui/NoteListActivity.kt`（`shareNote`）、`res/menu/menu_editor.xml`

- **分享**：`ACTION_SEND` + `text/plain`，把标题、正文、时间拼成纯文本交给系统分享面板，不自己实现渠道。
- **字数统计**：正文 `TextWatcher` 变化时更新底部「N 字 / 修改时间」。
- **未保存提醒**：编辑页用 `OnBackPressedCallback` 接管返回，把标题、正文、分类三个值跟打开时的快照逐一比较，只有真的改过才弹「尚未保存，确定放弃修改？」；没改过直接退出。
- **空内容保护**：标题和正文都为空时点保存只提示，不写库，避免产生空白笔记。

```kotlin
// ui/NoteEditorActivity.kt
private fun hasChanges(): Boolean {
    return etTitle.text.toString() != originalTitle ||
        etContent.text.toString() != originalContent ||
        categoryId != originalCategoryId
}

private fun handleBack() {
    if (savedOrDeleted || !hasChanges()) { finish(); return }
    AlertDialog.Builder(this)
        .setMessage(R.string.unsaved_discard)
        .setNegativeButton(R.string.cancel, null)
        .setPositiveButton(R.string.discard) { _, _ -> finish() }
        .show()
}
```

---

## 四、技术实现

### 4.1 代码分层

12 个 Kotlin 文件，按数据、界面、工具三层分开：

```text
app/src/main/java/com/example/notepad/
├── NoteApp.kt                 进程启动时应用深色 / 浅色模式
├── data/
│   ├── Note.kt                笔记、分类的数据类与 SortOrder 枚举
│   ├── NoteDbHelper.kt        建表、迁移、查询、写入、分类统计
│   └── Prefs.kt               深色模式、字号、默认排序的读写
├── ui/
│   ├── NoteListActivity.kt    列表：搜索、分类筛选、排序、置顶、导出、分享
│   ├── NoteAdapter.kt         笔记卡片适配器
│   ├── NoteEditorActivity.kt  编辑页：保存、分享、删除、字数、未保存拦截
│   ├── CategoryActivity.kt    分类管理
│   ├── CategoryAdapter.kt     分类列表适配器
│   └── SettingsActivity.kt    设置页
└── util/
    ├── TimeFormat.kt          统一时间格式
    └── Insets.kt              系统栏内边距
```

| 界面 | 类 | 主要内容 |
| :--- | :--- | :--- |
| 笔记列表 | `NoteListActivity` | 搜索框、分类胶囊、笔记卡片、悬浮新建按钮、排序 / 分类管理 / 设置 / 导出菜单 |
| 编辑页 | `NoteEditorActivity` | 标题、正文、分类、字数与时间、保存 / 分享 / 删除 |
| 分类管理 | `CategoryActivity` | 新增分类、删除分类、各分类笔记数 |
| 设置 | `SettingsActivity` | 深色模式、正文字号、默认排序、版本信息 |

### 4.2 数据库设计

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

- 版本从 1 升到 2 时用 `ALTER TABLE notes ADD COLUMN pinned ...` 增量补列，不删表重建，老数据保留。
- `idx_notes_updated` 只对「纯按修改时间排序」有用。列表默认排序以 `pinned` 开头，实测 `EXPLAIN QUERY PLAN` 会走 `USE TEMP B-TREE FOR ORDER BY`；要真正消掉排序开销，应换成 `(pinned, updated_at)` 复合索引。这条结论是在 5000 条模拟数据上测出来的（单列索引 1.51 ms，复合索引 0.03 ms），本期数据量小，先保留单列索引。

### 4.3 查询

列表数据由一条 SQL 取回，`notes` 左连接 `categories` 拿到分类名与颜色，搜索、筛选、排序全部在数据库里完成：

```sql
SELECT n._id, n.title, n.content, n.category_id, n.created_at, n.updated_at, n.pinned,
       c.name AS cat_name, c.color AS cat_color
FROM notes n
LEFT JOIN categories c ON c._id = n.category_id
WHERE (n.title LIKE ? OR n.content LIKE ?) AND n.category_id = ?
ORDER BY n.pinned DESC, n.updated_at DESC
```

### 4.4 界面与状态管理

- 列表用 `RecyclerView` + `NoteAdapter`，开启 `setHasStableIds(true)`；点击回调里用 `bindingAdapterPosition` 取位置，插入、删除后不会点到错位条目。
- 四个界面的根布局都调用 `applySystemBarsPadding`，把状态栏、导航栏占用的高度补成内边距，深色模式下内容不会和系统栏黏在一起。
- 深色 / 浅色两套颜色只写在资源里，代码中没有硬编码色值，切换主题不需要重启 Activity 之外的额外处理。

### 4.5 权限与数据

- `AndroidManifest.xml` 不声明任何权限：不联网、不读外部存储、不申请定位或通知。
- 笔记与分类存在应用私有目录的 `notepad.db`，其他应用读不到；卸载应用数据一并清除。
- 导出走系统文件选择器返回的 `Uri`，分享交给系统分享面板，两者都在应用私有存储之外由系统代理，因此不需要权限。

---

## 五、运行与验证

### 5.1 环境与构建

| 项目 | 要求 |
| :--- | :--- |
| Android Studio | 2026.1 及以上（需支持 AGP 9.3） |
| JDK | 17 及以上，用 Android Studio 自带的 JBR 即可 |
| Android SDK | Platform 37、Build-Tools 36 |
| Gradle | 9.5，工程内 Wrapper 已固定 |

用 Android Studio 打开工程根目录，等 Gradle 同步结束，运行 `app` 模块。命令行构建与安装：

```bash
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

依赖仓库按国内网络配置，`settings.gradle.kts` 中的顺序是：腾讯云 `maven-public` → 阿里云 `google` / `public` / `gradle-plugin` → 官方 `google()`、`mavenCentral()`、`gradlePluginPortal()` 兜底。Gradle 发行包指向 `mirrors.cloud.tencent.com/gradle/gradle-9.5.0-bin.zip`，并保留了官方 SHA-256 校验值，无代理环境可正常同步。

`local.properties` 里的 `sdk.dir` 是本机 SDK 路径，已被 `.gitignore` 排除，换机器后由 Android Studio 重新生成。

### 5.2 功能验证记录

在 Android 17（API 37）模拟器 `Medium_Phone` 上逐项操作验证，截图见各节：

| # | 检查项 | 操作 | 结果 |
| :---: | :--- | :--- | :--- |
| 1 | 列表时间戳 | 冷启动进入列表 | 7 条笔记均显示 `2026-11-29 10:17` 形式的修改时间，置顶条目排最前 |
| 2 | 新建保存 | 悬浮按钮新建，输入标题与正文后保存 | 返回列表，条目出现在首位，时间戳为保存时刻 |
| 3 | 搜索命中 | 搜索框输入 `verify` | 只留 1 条命中笔记，标题栏副标题变为「1 条笔记」 |
| 4 | 搜索无结果 | 输入 `zzznotexist` | 显示「没有匹配的笔记，换个关键词试试」，清空输入后列表恢复 |
| 5 | 分类筛选 | 点「学习」胶囊 | 只剩学习分类的 3 条笔记（图 03） |
| 6 | 排序 | 菜单切换到「按标题」 | 顺序变为 会议纪要 / 周末计划 / 实验三 / 想法 / 读书笔记，再切回按修改时间恢复 |
| 7 | 置顶 | 长按笔记选「置顶」 | 卡片出现「置顶」标记并移到列表最前，重启应用后保持 |
| 8 | 导出 | 菜单导出，选择器保存为 `notes.txt` | 文件 1047 字节，格式与 3.4 节一致 |
| 9 | 深色模式 | 设置页打开开关 | 列表与设置页立即变深色（图 08、11），关掉后恢复浅色 |
| 10 | 字号 | 拖动字号滑块 | 数值与预览文字同步变化，编辑页正文按该字号显示 |
| 11 | 分类管理 | 菜单进入分类管理 | 工作 1 条 / 生活 2 条 / 学习 3 条 / 灵感 1 条，与库中数据一致（图 10） |
| 12 | 未保存提醒 | 编辑页改标题后按返回 | 弹出「尚未保存」确认框；未改动的笔记直接退出 |

> 说明：样例数据的创建顺序与修改顺序一致，所以「按创建时间」排序的结果与「按修改时间」相同，没有另外造数据来区分这两种排序。

---

## 六、已知限制

- SQLite 读写都在主线程。几百条笔记内没有可感知卡顿；数据量变大后应该换 Room 并把查询放进协程。
- 只有纯文本，没有图片、语音、提醒和待办。
- 搜索用 `LIKE`，命中词不做高亮，也没有分词与全文索引，不支持拼音首字母。
- 分类颜色在建分类时按名称哈希从四个颜色里挑，之后不能修改。
- 删除分类后，原笔记的 `category_id` 仍保留旧值（外键的 `ON DELETE SET NULL` 在本工程未显式开启 `foreign_keys`），界面因为左连接取不到名字而显示为未分类；重新创建同名分类不会自动把旧笔记接回去。
- 列表没有分页，全部笔记一次载入；深度滑动时卡片样式依赖 RecyclerView 复用，未做预取优化。

---

## 七、推送到 GitHub

仓库已初始化为 `main` 分支并完成过提交。把本轮的 README、`docs/screenshots/` 与代码改动一并提交后，在 GitHub 新建一个空仓库（不要勾选自动生成 README），然后：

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

---

## 八、参考资料

- 课程示例工程：[fjnu-cse/NotePad](https://github.com/fjnu-cse/NotePad)
- [SQLiteOpenHelper](https://developer.android.com/reference/android/database/sqlite/SQLiteOpenHelper)
- [保存数据到本地数据库](https://developer.android.com/training/data-storage/sqlite)
- [ContentProvider 基础](https://developer.android.com/guide/topics/providers/content-provider-basics)
- [AppCompatDelegate 夜间模式](https://developer.android.com/develop/ui/views/theming/darktheme)
- [存储访问框架（SAF）](https://developer.android.com/guide/topics/providers/document-provider)