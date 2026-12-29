# 地偶 Q 版贴纸 · idol-chibi

<p align="center">
  <img src="references/group.png" width="720" alt="蓝帽、黑框眼镜、黄蝴蝶结和红格纹四位偶像并排探头">
</p>

把一张真人照画成日系 Q 版贴纸，也能把几位偶像画成同一套周边。这个 Codex Skill 最初用来做「我真的只推一个」红包封面。四个人都有星光大眼睛和桃粉腮红，缩到聊天气泡那么小，也能靠刘海、眼镜和发饰认出各自是谁。

## 安装

在 Codex 对话里发送下面这句话即可。生成图片需要当前环境支持图像生成或编辑，仓库里包含画风说明和三张参考图。

```text
$skill-installer 请从 https://github.com/XiuMingLin/idol-chibi 安装这个 Skill。SKILL.md 在仓库根目录，路径用 .，安装名用 idol-chibi。
```

<details>
<summary>也可以用 Git 手动安装</summary>

如果使用默认的 Codex 目录，在终端运行对应命令。已自定义 `CODEX_HOME` 时，把目标目录换成该目录下的 `skills/idol-chibi`。

**Windows PowerShell**

```powershell
git clone https://github.com/XiuMingLin/idol-chibi.git "$HOME/.codex/skills/idol-chibi"
```

**macOS / Linux**

```bash
git clone https://github.com/XiuMingLin/idol-chibi.git "${CODEX_HOME:-$HOME/.codex}/skills/idol-chibi"
```

安装后应能在 `idol-chibi` 目录下直接看到 `SKILL.md`、`agents/` 和 `references/`。请保留整个目录，生成时会用到参考图。

</details>

## 第一张贴纸

安装后新开一个 Codex 对话，上传一张能看清发型和服装的照片，再发送下面的提示词。

```text
$idol-chibi 把照片里的人画成一张 Q 版半身贴纸。保留她的发型、发饰和衣服，沿用照片里的手势，导出透明背景 PNG。
```

<p align="center">
  <img src="references/stage.png" width="560" alt="四张舞台半身贴纸，分别展示扶眼镜、握麦、托腮和握拳动作">
</p>

照片决定画谁，内置样张决定怎么画。只上传一位偶像时，默认只画这一位。想保留小细节，可以说「别把右边的蝴蝶发夹画到左边」或「保留黑发顶和浅金刘海的分界」。

## 更多用法

### 一人两张探头表情

```text
$idol-chibi 让她从聊天气泡后面探头，两只小手搭在边缘。分别导出睁眼和笑眯眼两张透明 PNG。只改眼睛，头、手和眼镜的位置都保持一致。
```

<p align="center">
  <img src="references/peek.png" width="680" alt="四位偶像的探头表情，上排睁眼，下排闭眼微笑">
</p>

这里得到的是两张静态素材。要做眨眼动图，可以再指定动画时长和输出格式。

### 多人统一画风

按想要的顺序上传照片。如果前两张是同一个人，先说明哪张用于发型、哪张用于服装。

```text
$idol-chibi 把这三位按上传顺序从左到右排好，画成一起探头的合照。统一头身比和描边，分别保留每个人的发型、配饰和应援色。再单独导出每人一张透明 PNG。
```

### 给已有作品加人

```text
$idol-chibi 第一张是已经画好的组合，第二张是新成员的照片。把她加到最右边，沿用原图的眼睛、上色和贴纸边。原有成员保持原样，空间不够就向右扩图。
```

### 做一套拍立得小像

```text
$idol-chibi 用同一套打歌服画三张拍立得小像，动作分别是比心、托腮和挥手。保留标志性的发饰，白色相框下边留空，方便我自己签字。
```

想调整眼睛、线条或贴纸边缘，可以查看 [画风说明与提示词模板](SKILL.md)。只需要提示词时，在请求末尾加上「只给我提示词，先不出图」即可。
