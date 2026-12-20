# 从思源到花笺便签:把「写完自动盖时间」做成了电脑 + 安卓双端工具

> 2026-12-20

## 缘起

上一篇[《给思源笔记装上自动时间戳》](./siyuan-auto-timestamp.html)里,我用代码片段给思源的每个块右侧加上了自动时间。用了近两个月,效果确实对了,但有个根本问题:**思源是笔记软件,不是便签**。

随手记一条"明天要干嘛",要先开思源、等它加载、点开文档、找到位置……太重了。我想要的是:双击图标或按个快捷键,一个便签小窗直接弹出来,写完一行按一下,行末右边就出现灰色时间,像这样:

```
1.改简历ok                          2026-12-13 21:16
2.投简历                            2026-12-13 21:17
3.报国创ok                          2026-12-13 21:17
```

于是有了这一篇:从微软便笺、开源便签一路调研,最后改造了花笺,还顺手做了一个原生安卓版。

## 第一步:能不能直接改微软便笺?

最早的想法很自然——系统自带便笺最轻,能不能给它加个动作?

结论是不行。微软便笺装机在 `C:\Program Files\WindowsApps\` 下,目录权限是 TrustedInstaller,还有签名校验和商店更新覆盖,改不了程序本身。外挂一个键盘脚本呢?只能插入**纯文本**,做不到"靠右对齐的灰色小字",而且时间会混进正文。

去 GitHub 搜了一圈(仓库、代码、issue),也没有现成方案:

- **kunkel321/Stickies**:AutoHotkey 写的开源便签,功能很多(复选框、闹钟、贴窗口),但没有"换行自动加时间";
- **AutoCorrect2/DateTool**、**elnao/AutoHotKey_Time-stamp**:通用日期/时间插入工具,要手动按热键触发,不是随换行自动加;
- Electron 系便签(zonote 等):旧、重、还是单文本框;
- 其它中文开源便签(WeNote、FloatNote、花笺、StikyNotes 等):没有这个功能,有的还没许可证。

既然没有现成的,就得选一个底子来改。候选三个:

| 项目 | 技术栈 | 优点 | 缺点 |
|---|---|---|---|
| DesktopNote | C# WPF,MIT | 代码小、活跃 | 界面偏工具风,富文本是 RichTextBox |
| StikyNotes | C# WPF,MIT | 主题/热键精致 | 2023 年停更,旧依赖多 |
| **花笺 Floral Notepaper** | **Tauri 2 + React + Rust,MIT** | **5.7k star、持续更新、明暗主题/托盘/全局热键/多窗口/磁贴都有** | Markdown textarea 编辑器,要改编辑器 |

最后选了**花笺**:许可证干净(MIT)、前端是 React + Tailwind(做"右侧灰色时间"这种排版最顺手)、生态功能(托盘、`Ctrl+Space` 呼出小窗、磁贴、多窗口)全是现成的,可以专心改编辑器。

## 第二步:把编辑器改成"条目"

原版花笺整个正文是一个 `<textarea>`,想要"每条右边一个时间"最干净的做法是换成**条目化编辑器**:一条 = 一个自适应高度的 textarea + 右侧一列时间。

核心规则用纯函数实现(`src/features/notes/entries.ts`),方便单测:

```ts
export interface NoteEntry { text: string; time: string | null; }

// Shift+Enter: 结束当前条
export function finishEntryAt(entries, index, now = new Date()) {
  const entry = entries[index];
  if (!entry || entry.text.trim() === "") return { entries, changed: false };   // 空条目不盖
  if (entry.time != null) { /* 已盖过时间: 不覆盖, 焦点移到下一条 */ }
  const stamped = { ...entry, time: formatEntryTime(now) };  // "YYYY-MM-DD HH:mm"
  // 下面已有空草稿就复用,否则插入新草稿
}
```

组件 `EntryEditor.tsx` 负责交互细节:

- 每条一个 `<textarea>` + 右侧 `<span class="entry-time">`,CSS Grid 两列,时间右对齐、灰色等宽小字、`align-items: end`(多行条目时间贴在右下角);
- `onKeyDown` 里:`Enter + Shift` → `preventDefault()` → 盖章 + 新条 + 聚焦;普通 `Enter` 保持 textarea 默认换行;
- **中文输入法**:组合输入期间按键要先放行(`event.nativeEvent.isComposing || event.keyCode === 229`),否则回车选词会变成"结束本条";
- 上下方向键在条首/条尾时跨条移动;空的草稿条上按退格删掉空行回到上一条末尾;
- 输入框高度随内容 textarea 自适应(textarea 先 `height:auto` 再取 `scrollHeight`)。

数据层只加了一个字段,`NoteEntry { text, time }` 存进 `metadata.json` 的 `note.entries`。原来的 `.md` 文件**保持干净**:保存时用空行把各条重新拼回 Markdown(Rust 侧 `entries_to_content`,TS 侧 `entriesToContent`,两边规则对齐);读取时如果发现 `.md` 在应用外被改过、和条目对不上,就以文件为准丢弃过期条目。这正是上一篇的教训:**显示归显示,存储归存储,能不改正文就不改正文。**

顺带做减法:主窗口的 Markdown 格式工具条、撤销/重做按钮、图片粘贴/拖入从编辑区拿掉(预览、分类、搜索这些保留)。既然定位是便签,纯文本条目就够了。

深浅色默认也改成了**深色主题**,配色照搬思源那套(背景 `#1a1917`、正文 `#e5e1da`、时间 `#928f87`),设置里仍可切浅色/跟随系统。

## 第三步:大小窗口两个入口

自用了一段时间,新的痛点来了:我平时要从大窗口里挑笔记,但随手记时只想要小窗。于是加了启动参数 `--quick`:

- 大窗口快捷方式:`floral-notepaper.exe` → 正常主界面;
- 小窗口快捷方式:`floral-notepaper.exe --quick` → **不显示主窗口**,直接弹"快捷便签"小窗,并自动打开**上次编辑的那篇笔记**(没有笔记就空白新建)。

实现上:

- `open_quick_note_window()`:小窗固定用标签 `notepad-quick`(不进预热窗口池);已有窗口时唤醒 + `emit("notepad:open-last")`,没有时用最近笔记的 `noteId` 建窗;
- 前端 NotePad 收到 `notepad:open-last`:如果当前有未保存修改先保存,再 `listNotes()[0]` 加载最近编辑的笔记;
- 单实例回调按参数分流:带 `--quick` 走小窗,否则唤出主窗口;
- 点小窗的 X 时先保存再真正关窗,程序留在托盘,下次双击快捷方式按最近笔记重新打开。

## 踩得最狠的一个坑:`localhost 拒绝连接`

桌面版做完测试全过,发到桌面快捷方式一启动——弹出来的是 Edge 的"**localhost 拒绝连接**"。

原因:我图省事用了 `cargo build --release` 直接编 Rust,但那产出的是**开发模式**的 exe。Tauri 2 只有在传入 `custom-protocol` 特性(由 Tauri CLI 自动加)时才会把前端资源内嵌进二进制;否则用的是 `tauri.conf.json` 里的 `devUrl: http://localhost:1420`。我之前测试时 Vite 开发服务器恰好还开着,所以一切正常;服务器一关就翻车。

正确做法:

```bash
# 先重新打前端,再走 Tauri CLI 正式构建(不要直接用 cargo build!)
npx tsc --noEmit && npx vite build
npx tauri build --no-bundle -c '{"build":{"beforeBuildCommand":""}}'
# 产物 src-tauri/target/release/floral-notepaper.exe(约 31MB,已内嵌前端)
```

教训:**验证产物时一定要在"干净环境"里试**——关掉所有开发服务器再双击。开发机上的偶然正常会掩盖构建配置错误。

## 第四步:顺手做了个原生安卓版

电脑版用顺手之后,需求自然延伸:手机上也要一个同样效果的。和电脑不同,手机上不需要多窗口/分类/同步,就想开一个列表随手记。

一开始想找开源安卓便签来改,翻了几个发现它们都是单个 `EditText` + 富文本,改成"每条右侧时间"的工作量不比写一个小。加上需求已经明确:

- 单篇记录列表;底部输入框 +「记下」按钮(手机没有 Shift+Enter);
- 新的条目右侧灰色时间;点条目可改字(时间不变),长按删除;
- 数据纯本地、不同步、不要备份。

于是直接用**纯原生 Java** 写了一个单 Activity 的 App:

- **零第三方依赖**:不用 AndroidX、不用 Gradle,界面全部代码构建(LinearLayout + TextView + EditText + AlertDialog),配色沿用桌面版深色主题;
- 数据:`filesDir/entries.json`,一个 JSON 数组 `[{ text, time }]`,每次改动立即写入;
- `EntryStore`(存取 + 时间格式化)和界面分开,可以在电脑 JVM 上直接跑单测——19 项测试覆盖中文、多行、引号/反斜杠/emoji、改字保时间、删除、损坏文件兜底。

### 没有 Android Studio,怎么编出 APK?

本机没装 Android Studio。做法是把 Android SDK 命令行工具下到工作区里,然后手动走一遍 `aapt2 → javac → d8 → zipalign → apksigner`:

```bash
aapt2 compile --dir res -o build/res.zip
aapt2 link -o build/unsigned.apk -I $ANDROID_SDK_ROOT/platforms/android-34/android.jar \
  --manifest AndroidManifest.xml -R build/res.zip --java build/gen --auto-add-overlay
javac --release 11 -cp android.jar -d build/classes src/.../MainActivity.java ...
# jar → d8 转 dex → 塞进 APK → zipalign → apksigner 签名(自签调试证书)
```

过程里的坑:

- `sdkmanager` 下载速度只有 1.6 MB/s 还会断,大文件(模拟器 456MB、系统镜像 1.56GB)改用 `curl` 直连 `dl.google.com` 能到 7-9 MB/s;
- 手动装系统镜像时,`avdmanager` 不认,得在镜像目录里补一个 `package.xml`(`sysImgDetailsType` 的本地包描述),它才认成已安装;
- 编出来的 APK 只有 162 KB,`apksigner verify` 的 v1/v2/v3 签名都通过,且不声明任何权限。

## 第五步:装个模拟器来测

为了让"安卓版"真的能用,在 P 盘装了一套 Android SDK Emulator + Android 14 镜像:

- Windows 上模拟器要硬件加速:本机开了 HypervisorPlatform(WHPX),`emulator -accel-check` 显示可用;
- 用 `emulator -avd huajian -no-window ...` 无头启动(约 60 秒开机),然后**全程用 adb 操作**:
  - `uiautomator dump` 取控件坐标;
  - `input tap` / `input text` / `input swipe`(长按)模拟操作;
  - `exec-out screencap -p` 截图看结果;
- 完整跑通:输入→点「记下」→右侧出现灰色时间、杀掉 App 重启数据仍在、点条目改字时间不变、长按删除。测完 `pm clear` 清空测试数据。

后来又按使用体验修了三处:

- **去掉黑框日志**:直接启动 `emulator.exe` 会带一个满屏英文日志的黑色控制台窗口,改成桌面快捷方式用 `powershell -WindowStyle Hidden` 调启动脚本,`Start-Process ... -WindowStyle Hidden` 启动模拟器,控制台窗口彻底隐藏;
- **窗口看不全**:默认窗口 746×1630 比屏幕还高,且 `-scale` 参数和 `emulator-user.ini` 里的 `window.scale` 都不生效;最后在启动脚本里用 Win32 `MoveWindow` 把它缩放到屏幕内居中(约 632×1380),侧边工具条也一起挪过来;
- **全英文**:`adb root` 后 `setprop persist.sys.locale zh-CN` + `settings put system system_locales zh-CN`,重启模拟器,系统界面中文、Gboard 自动切成中文拼音键盘(空格键显示"拼音",打字直接空格选词)。

## 开源与下载

项目已经开源,桌面版和安卓版都在一个仓库里:

- 仓库:<https://github.com/66ou66/huajian-notepad>
- Releases 有编译好的 `huajian-notepad-desktop-v1.0.0-windows-x64.exe` 和 `huajian-notepad-android-v1.0.0.apk`

桌面前端(EntryEditor、entries 逻辑、主窗口/小窗接入)与安卓原生版(Java)源码、以及不用 Gradle 的 `build_apk.py` 都在里面。桌面版基于 MIT 协议的花笺改造,原项目版权声明已保留。

## 总结

- **选底子先看许可证和活跃度**。花笺 MIT + 持续更新 + 技术栈顺手,省掉了大半功夫;反过来如果选了停更、依赖旧的项目,光修构建就得花一天。
- **构建产物要在干净环境验证**。`cargo build --release` 出的开发模式 exe,因为测试时 Vite 还开着,差点把"localhost 拒绝连接"当成别的问题查。
- **有时重写比改造快**。安卓版 400 多行 Java 写一个更小、更可控的,比啃别人的编辑器划算。
- **验证可以自动化**。adb + 无头模拟器能覆盖完整交互,不用每次都人工盯着屏幕点。
- 仍然保留上一篇的结论:**显示和存储分开**,时间放在条目的元数据里,正文 `.md` 保持干净。

遗留:桌面版 `--quick` 小窗偶尔会弹 `failed to acquire webview reference`(Tauri IPC 层的报错),暂时还没定位到根因,查到再补一篇。
