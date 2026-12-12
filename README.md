# photo-watercolor-reveal

照片变水彩手绘显影视频特效复刻技能（WorkBuddy Skill）。

画面结构：上下 5:5 分屏——上半部分原图全程静止，下半部分在米白水彩纸画布（#EFE9DC）上，同一场景以手绘水彩方式逐步"显影"成画，约 2.1 秒完成并定格。

## 结构

```
photo-watercolor-reveal/
├── SKILL.md                      # 技能主文件：工作流程 + 硬性规则
└── references/
    ├── effect-spec.md            # 逐帧核对的效果规格（尺寸/颜色/时间轴/文案排版）
    └── prompt-templates.md       # 图生视频主提示词 + 可变参数表 + 变体调整
```

## 用法

把 `photo-watercolor-reveal/` 放入 WorkBuddy 技能目录：

- 用户级：`~/.workbuddy/skills/photo-watercolor-reveal/`

之后对话中提到"照片变水彩显影 / 手绘显影 / photo to watercolor"等即可自动触发：分析参考视频 → 生成复刻提示词 → 接入像塑（DYEH）AI 图生视频工作流制作并抽帧比对。

## 提示词核心要点

- 原图全程完全静止（无镜头运动/缩放/变形）
- 显影按画家作画逻辑：大色块水洗 → 勾线 → 填色变饱和，禁止整体淡入与粒子转场
- 画布大面积留白，物体居中下部，带柔和手绘投影
- 左上角两行文案 + 橙色短横线，全程静止
