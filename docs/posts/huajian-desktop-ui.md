# 花笺便签桌面版 UI 优化:把顶栏藏起来,把标题交给第一行

> 2026-12-20

## 缘起

[上一篇](./huajian-notepad.html)把花笺便签的条目化编辑器做出来之后,桌面小窗我每天都在用。用了一阵,界面上的小毛病开始扎眼:

- 左上角「编辑」「打开」两个文字标签占了一整条顶栏,可小窗里 90% 的时间都在写字,这排按钮几乎不点;
- 右上角钉住、关闭两个方形按钮悬停时会出现一块色底,看着像两个突兀的小方块;
- 首行有一个独立的「标题(可选)」输入框,但便签本来就是随手记,谁还会先给一条便签起标题;
- 底栏「0 字 · 已打开 — 清空 — 保存」占着一整行,小窗本来就不高。

于是花了一个晚上,把这些一块块拆掉,换成更安静的样子。

## 第一步:顶栏默认隐藏,鼠标滑到顶部才出现

最直接的想法是整条顶栏默认 `opacity-0`,鼠标移到顶栏区域时立刻显示,移开就隐藏。用户选的是「直接显隐」,不要淡入淡出动画,所以 CSS 只有这几个类:

```tsx
<div className="shrink-0 opacity-0 hover:opacity-100 focus-within:opacity-100">
  <div className="flex items-center justify-between px-3 h-8 cursor-default" onMouseDown={handleDrag}>
    ...
  </div>
  <div className="mx-3 mt-0.5 h-px bg-paper-deep/50" />
</div>
```

几个细节:

- **保留高度**:隐藏时元素仍在文档流里占着约 32px,显隐不会把下面的编辑区顶来顶去;
- **`focus-within`**:键盘 Tab 聚焦到按钮时也会显示,不然纯键盘操作就摸不到关闭/最小化了;
- **触发区就是顶栏自身**:没有另做透明探测条,鼠标进入这条 32px 高的区域就亮;
- 顶栏原来高约 55px,顺手压到约 32px(去掉 `pt-3`,按钮改紧凑行高,分隔线 `mt-0.5`),隐藏时那条「空带」也更短。

## 第二步:「编辑 / 打开」文字标签换成图标

顶栏左边原来是两个文字 tab,选中时底部有一条绿色下划线。改成图标后紧凑多了:

- **新建 / 编辑**:铅笔图标 → 后来改成**加号**(新建的意思更直白);
- **打开**:文件夹图标;
- 选中态只保留绿色(`text-bamboo`),去掉底部下划线;悬停底色 `hover:bg-paper-warm`;
- 保留 `title` tooltip(「新建」「打开」),鼠标停留能看见名字。

顶栏右边依次变成:钉住 → **最小化**(新加)→ 关闭。最小化用的是 Tauri 现成的 `minimizeCurrentWindow()`:

```tsx
<button
  onClick={() => void minimizeCurrentWindow().catch(() => undefined)}
  className="group w-7 h-7 flex items-center justify-center rounded-lg ..."
  title={t("notepad.tooltip.minimize", { defaultValue: "最小化" })}
>
  <svg width="12" height="12" viewBox="0 0 12 12">
    <rect x="1" y="5.5" width="10" height="1" fill="currentColor" rx="0.5" />
  </svg>
</button>
```

## 第三步:去掉「标题(可选)」,第一行就是标题

这个改动最小但最舒服。以前 `NotePad` 里有一个独立的 `title` state、一个 `<input>`、一个 `titleRef`,保存时把 `title` 和 `content` 一起发给后端。改法是**删掉整个 title state**,标题变成从正文推导出来的派生值:

```ts
// 第一行自动作为笔记标题
const title = useMemo(() => (content.split(/\r?\n/, 1)[0] ?? "").trim(), [content]);
```

这样不用改任何存储格式——后端本来就保存 `title` 字段,现在只是由前端在保存时从首行算出来传过去。打开旧笔记、看列表、搜索、磁贴标题都照常工作(磁贴的 `tileTitle` 也自动是首行了)。

顺带删掉了 `titleRef`、`titleValueRef`、`setTitle` 等一整套残留,`saveNote` 里的「内容是否变化」判断也简化成只比 `content`。

## 第四步:底栏的来回——先去掉,再恢复

底栏「字数 · 状态 / 清空 / 保存」最初被我去掉了,顶栏中间放了个「字数 · 状态」显示,保存靠 `Ctrl+S` 和 Enter。用了没多久发现不行:没有「清空」和「保存」按钮,手点不到,不习惯;顶栏中间那行字在隐藏栏里也看不到。

所以又整条恢复了原样:

- 底栏左侧 `字数 · 状态`(如 `0 字 · 已保存`),右侧「清空」「保存」按钮;
- 顶栏中间那个状态去掉,避免两处重复;
- 其他改动(无标题框、加号、隐藏顶栏、最小化)全部保留。

## 第五步:Enter 换行并保存

小窗里现在按 `Enter` 是**在光标处换行,并立即保存**;`Shift+Enter` 仍然保留原来的「结束本条并盖时间戳」。实现上有个坑:直接 `onSave()` 会把**换行前的旧内容**存进去。做法是先把换行写进 `entries` 交给 React,再用一个 ref 标记「这次输入后要保存」,等 `entries` 的 `useEffect` 触发时再调 `onSave`:

```tsx
useEffect(() => {
  if (!saveAfterInputRef.current) return;
  saveAfterInputRef.current = false;
  onSave?.();
}, [entries, onSave]);
```

`onKeyDown` 里手动按光标位置拼出换行后的文本(并把光标挪到 `start + 1`),因为走 `preventDefault()` 后浏览器不会再帮我们插换行:

```tsx
if (event.key === "Enter" && !event.shiftKey && onSave) {
  event.preventDefault();
  const textarea = event.currentTarget;
  const start = textarea.selectionStart;
  const end = textarea.selectionEnd;
  const current = entriesRef.current[index];
  if (current) {
    const nextValue = `${current.text.slice(0, start)}\n${current.text.slice(end)}`;
    const next = entriesRef.current.map((entry, itemIndex) =>
      itemIndex === index ? { ...entry, text: nextValue } : entry,
    );
    entriesRef.current = next;
    pendingFocusRef.current = { index, caret: start + 1 };
    saveAfterInputRef.current = true;
    onChange(next);
  }
  return;
}
```

主窗口的 `EntryEditor` 没有传 `onSave`,所以 Enter 在主窗口里仍然只是换行,不受影响。

## 一个反复踩的坑:改了前端 ≠ 更新了桌面版

改完 UI 后用户反馈「打开桌面快捷方式还是不变」。原因不是代码没生效,而是**桌面快捷方式指向的 `floral-notepaper.exe` 还是旧的**:在源码目录跑 `npm run build` 只更新了 `dist/`,没有把前端重新打进 Tauri 的 exe。正确流程必须是:

```bash
npm run lint && npm test && npm run build
npx tauri build --no-bundle
# 产物 src-tauri/target/release/floral-notepaper.exe
# 把它复制覆盖到桌面快捷方式指向的目录,再 cmp 校验
```

这跟上篇的「不要直接 `cargo build --release`」是同一类教训:**验证要对着用户真正打开的那个产物**。

## 小结

- **隐藏不等于删除**:`opacity-0` 加 `hover:opacity-100` + `focus-within` 就够了,保留占位避免内容跳动,也不需要 JS 监听鼠标;
- **派生状态比多一份 state 省心**:标题从正文第一行算出来,不用改存储、不用同步两处状态;
- **按用户实际手感迭代**:底栏去掉又恢复、Enter 从保存改回换行再改成换行+保存,都是用了之后才知道;
- **前端构建产物要进 exe 才算发布了桌面版**。

桌面版代码已同步到 [huajian-notepad](https://github.com/66ou66/huajian-notepad) 仓库的 `desktop/` 目录,新 exe 也更新到了 Releases。
