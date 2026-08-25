# 蓝色大肥鱼（Blue Whale Maid）

一只蓝发鲸尾女仆风格的 Q 版 Codex 动态宠物，待机时会趴着轻轻吐泡泡。

![动画与方向预览](qa/contact-sheet-extended.png)

## 规格

- 宠物 ID：`blue-whale-maid`
- Sprite 版本：v2
- 图集布局：8 列 × 11 行
- 单帧尺寸：192 × 208 px
- 图集尺寸：1536 × 2288 px
- 动画状态：待机、左右移动、挥手、跳跃、失败、等待、运行、审阅
- 注视方向：16 个方向

## 文件

可直接使用的资源位于 [`final/`](final/)：

- `pet.json`：宠物元数据
- `spritesheet.webp`：运行时精灵图
- `spritesheet-extended.webp`：包含 16 向注视动画的完整精灵图
- `validation-extended.json`：完整精灵图的验证结果

其余目录保存生成提示词、分帧素材、参考图及 QA 产物，便于复现和检查制作过程。

## 验证

完整精灵图已通过尺寸、透明背景、色键残留及单元格内容检查，详细结果见 [`final/validation-extended.json`](final/validation-extended.json)。
