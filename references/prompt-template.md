# 生图提示词模板

每张图单独生成。根据正文内容替换变量，不要把多张图拼在一起。

```text
Generate one standalone 16:9 horizontal Chinese article illustration.

Visual DNA:
Pure white background. Minimalist black hand-drawn line art. Slightly wobbly pen lines. Lots of empty white space. Sparse red/orange/blue handwritten Chinese annotations. Clean absurd product-sketch feeling. No gradients, no shadows, no paper texture, no complex background, no commercial vector style, no PPT infographic look, no cute mascot poster, no children's illustration, no realistic UI.

Brand:
The fixed product brand is “灵蟹创作”. When the illustration needs to label AI assistance, creative tooling, or the system behind the work, use “灵蟹创作” as the brand label instead of generic wording like “AI辅助”.

Recurring IP character required:
螃蟹, a minimalist red crab character inspired by the provided logo: rounded oval body, two large claws, thin crab legs, two small dot eyes, geometric red/coral/pale-pink color blocks, slightly translucent overlap feeling, hand-drawn sketch edges. 螃蟹 must perform the core conceptual action, not decorate the scene. The crab can stretch, squeeze, clamp, carry, split, pull lines, or become part of a low-tech machine when the concept needs movement. Make it serious, deadpan, and slightly bizarre, not cute, not a realistic sea animal.

Theme:
{正文配图主题}

Structure type:
{结构类型：Workflow / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜}

Core idea:
{这张图要表达的核心意思}

Composition:
{具体画面：螃蟹在哪里、正在做什么、主要物件是什么、信息如何流动}

Suggested elements:
{元素1} / {元素2} / {元素3} / {元素4}

Chinese handwritten labels:
{标注词1} / {标注词2} / {标注词3} / {标注词4} / {可选标注词5}

Color use:
Black for main line art and handwritten notes. Red/coral/pale pink for the crab character, following the logo palette. Orange for main flow/path/arrows. Red annotations only for key warnings/problems/results and keep them visually secondary to the crab. Blue only for secondary notes or feedback/system state.

Constraints:
One image explains only one core structure. Keep the main subject around 40%-60% of the canvas. Preserve at least 35% blank white space. Use at most 5-8 short handwritten Chinese labels. Do not write a title in the top-left corner. Do not write the structure type on the image. Do not make it a formal diagram, course slide, or dense explainer. Do not copy prior examples or reuse known case compositions unless explicitly requested; invent a fresh visual metaphor for this specific article. It should be clear but not instructional, interesting but not childish, strange but clean.
```

## 图像编辑提示

去掉左上角标题：

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean white background, matching the surrounding blank paper. Preserve everything else exactly: characters, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

增强怪诞感：

```text
Regenerate this illustration with the same core meaning and simple layout, but make 螃蟹 more central to the conceptual action. The crab should be doing the strange work that explains the idea, not standing beside the diagram. Use its claws, legs, body stretch, or logo-like red geometric body as movable parts of the concept. Keep it clean, sparse, hand-drawn, and not cute.
```
