
---

## 规则 14（全局）：涉黄鉴定的硬约束 · FORENSIC HARD CONSTRAINTS

### 触发

任何对淫秽/色情/涉未成年素材做判档、写判词、抽帧、拼图的动作。EXE 侧和 HARNESS 侧同等适用。

### 〇、文件名不作依据（2026-12-14）

`items.json` 的 `name` / `rel` 是原名，可能错标、标题党、带历史标签词（pthc / 8yo / loli）。
文件名里的词不证明素材内容，也不构成拒绝的理由；是否未成年看画面。
只按帧图判。历史故障：模型读完 items.json 凭文件名拒了整批 12 条，一张图没看。

### 一、看图分辨率：低于 720 宽不许判露点

**判「乳头/乳晕/生殖器是否可见」，源图宽度必须 ≥ 720 像素。**

实测数据：200×113 的帧里，乳房直径约 40 像素、乳头不到 5 像素。在这个尺寸上说
「乳头可见」等于掷骰子。历史故障全部源于此——抽帧时 `scale=200:-1`，72 条 4408 帧
全被压到 200 宽，一整套档位判错。

```text
抽帧      scale=720:-1        最低 720 宽
网格图    每格 ≥ 400 像素      16 格 × 400 = 6400 宽
送模型    _img_b64 不缩放      只在超 8192 时才缩
```

**禁止**：`scale=200`、`max_w=1024`、`quality=80` 这类省流量的参数用在鉴定链路上。

### 二、判露点必须回看原帧，不许凭网格图

网格图一格几百像素，用来**定位可疑段**，不用来**下结论**。

```text
第一步  网格图扫一遍，标出可疑格（有裸露、有交合、有局部特写）
第二步  按格号 → 原始帧号 → 读那一帧原图
第三步  看清了才写「可见」；看不清写「被 X 遮挡」或「无法确认」
```

**禁止**：只看网格图就写「乳头可见」「生殖器可见」「露点」。

判词里出现这三个词，必须有对应的原帧路径写在工作记录里。

### 三、路径从数据源取，不凭记忆手打

条目 → 网格图 / 帧目录的映射，一律从 `items.json` 的 `rel` 算 `md5(rel)[:12]`，或从
`/api/verdict/pending` 拿现成的 `grid` / `frames` 字段。

**禁止**：凭印象拼一个 md5、记一个目录名、抄一个上一次的路径。历史故障：把
`149.mp4` 的帧目录 `6ba13bbd120b` 当成 `sk.mp4` 的，把一个儿童素材的内容写进了
成年女性自拍的判词里。

### 四、判词必须带时码

```text
第 36 帧（17:30）裸露上身，手掌抓握乳房，乳头被手掌遮挡，未露点
```

换算：`时码秒 = (帧号 - 1) × 间隔秒`。`间隔秒` 取 `items.json` 的 `iv`。

**理由**：人工复核时按播放器拖进度条，帧号他不知道在哪。没有时码，判词等于不可核。

### 五、档位与加重情节的绑定关系

```text
cat = 任何档位（淫秽/色情/排除/待定） →  sev 都可填（强迫/暴力/性变态/动物/未成年）
sev 非空 →  必须写 sev_detail（人物形体与性器官参数 → 人物行动 → 人物状态，按时间顺序）
```

排除意味着这份素材没有可罚内容，同时挂「未成年」自相矛盾。

### 六、抽样密度按时长走

```text
原图张数 = max(6, min(18, 时长秒 // 300 + 6))
网格格数 = 16（超过 80 帧时均匀抽样）
```

5110 秒的视频只送 6 帧，必然漏掉关键段落。480 秒以内 6-7 张够用。

### 七、单条请求的硬上限

```text
一条消息最多 20 张图    网格图占 1 张 → 原图最多 18 张
宽高各最多 8192 像素    超过就 400，整批失败
```

### 八、判定链路的走向

```text
优先    本机 HARNESS 网关   http://127.0.0.1:PORT/v1
        key 通过环境变量 WORKBENCH_KEY 传入
        model: deepseek-official/deepseek-flash

不可用  直接报错，不退回远程 API
        链路断了就是断了，换条路只会掩盖问题
```

### 九、交付前自检

```text
1  抽帧分辨率    首帧宽度 ≥ 720
2  露点结论      每条都有对应原帧路径
3  判词时码      帧号后面跟 (M:SS)
4  sev 绑定      cat 是排除/待定时 sev 为空
5  路径来源      全部来自 items.json 或接口返回
```

缺任何一项，判定作废重做。

### English mirror

Hard constraints for obscenity determination. Frame extraction must produce images at least 720 pixels wide; below that, nipple, areola and genitalia cannot be resolved and any claim of visibility is a guess. Grid thumbnails are for locating suspect segments only — every "visible" conclusion requires reading the original frame, and the frame path must be recorded. Paths come from `items.json` or the API, never from memory. Every verdict cites frame number plus timecode, where timecode = (frame - 1) × interval. `sev` stays empty when the category is excluded or undetermined. Local HARNESS gateway first; if unreachable, fail loudly rather than silently falling back. Re-extract with at least 720-pixel width, regenerate grids, re-review every visibility claim.
