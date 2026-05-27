# 图像分析指南

本参考文档提供图片反向提取提示词时的分析框架和技术指南。

---

## 一、分析流程总览

```
图片输入 → 全局感知 → 分维度深度分析 → 特征整合 → 提示词生成
```

### 分析顺序
1. **第一眼感知**（0.5秒）：整体印象、风格直觉
2. **主体识别**：核心内容是什么
3. **环境分析**：场景、背景、氛围
4. **风格判断**：艺术流派、表现手法
5. **技术分析**：光影、构图、色彩、画质
6. **细节补充**：特殊效果、后期处理

---

## 二、主体识别框架

### 人物分析清单
| 维度 | 分析要点 | 提示词关键词示例 |
|------|---------|----------------|
| **性别年龄** | 男/女/中性，儿童/青年/中年/老年 | `young woman`, `elderly man` |
| **面部特征** | 脸型、眼睛、眉毛、嘴唇、肤色 | `almond eyes`, `full lips`, `fair skin` |
| **发型** | 长短、颜色、造型、质感 | `long flowing black hair`, `pixie cut` |
| **表情** | 喜怒哀乐、眼神方向 | `gentle smile`, `intense gaze` |
| **姿态** | 站/坐/卧、手势、动作 | `standing confidently`, `hand on hip` |
| **服装** | 类型、材质、颜色、风格 | `wearing a red silk dress` |
| **配饰** | 首饰、帽子、眼镜、道具 | `gold necklace`, `round glasses` |

### 物体分析清单
| 维度 | 分析要点 | 提示词关键词示例 |
|------|---------|----------------|
| **类型** | 物品类别 | `vintage camera`, `sports car` |
| **材质** | 金属/木质/玻璃/布料等 | `brushed aluminum`, `oak wood` |
| **状态** | 新旧、完整、使用痕迹 | `weathered`, `brand new`, `scratched` |
| **颜色** | 主色、纹理色 | `matte black`, `cherry red` |
| **细节** | 纹理、图案、文字 | `intricate engraving`, `geometric pattern` |

### 场景分析清单
| 维度 | 分析要点 | 提示词关键词示例 |
|------|---------|----------------|
| **类型** | 室内/室外/自然/城市 | `modern office interior`, `misty forest` |
| **时间** | 白天/黄昏/夜晚/黎明 | `golden hour`, `midnight`, `dawn` |
| **天气** | 晴/阴/雨/雪/雾 | `rainy day`, `foggy morning`, `snowfall` |
| **地理** | 地域特征、地标 | `Tokyo street`, `Mediterranean coast` |
| **氛围** | 整体感觉 | `serene`, `bustling`, `mysterious` |

---

## 三、风格识别指南

### 按表现媒介分类

#### 摄影类
| 子风格 | 特征 | 关键词 |
|--------|------|--------|
| 人像摄影 | 浅景深、柔焦背景、自然光 | `portrait photography, shallow depth of field` |
| 风景摄影 | 广角、深景深、黄金时刻 | `landscape photography, wide angle, golden hour` |
| 街拍 | 真实感、动态、城市环境 | `street photography, candid, urban` |
| 商业摄影 | 精致布光、干净背景、产品突出 | `commercial photography, studio lighting` |
| 时尚摄影 | 高级感、创意构图、戏剧光 | `fashion photography, editorial, vogue style` |
| 美食摄影 | 微距、暖光、道具搭配 | `food photography, overhead shot, warm lighting` |

#### 数字艺术类
| 子风格 | 特征 | 关键词 |
|--------|------|--------|
| 概念艺术 | 想象力丰富、细节精致 | `concept art, digital painting, artstation` |
| 动漫/漫画 | 大眼睛、简化线条、鲜明色彩 | `anime, manga, cel shading` |
| 3D渲染 | 体积感强、材质真实、光影精确 | `3D render, Octane render, Unreal Engine` |
| 像素艺术 | 像素化、复古游戏感 | `pixel art, 16-bit, retro game` |
| 扁平插画 | 无阴影、几何形状、矢量感 | `flat illustration, vector art, geometric` |
| 油画风格 | 笔触可见、色彩丰富、质感厚 | `oil painting, impasto technique, canvas texture` |

#### 传统艺术类
| 子风格 | 特征 | 关键词 |
|--------|------|--------|
| 水彩 | 透明感、水渍边缘、柔和 | `watercolor painting, wet on wet, translucent` |
| 素描 | 线条为主、明暗对比、黑白 | `pencil sketch, charcoal drawing, graphite` |
| 版画 | 高对比、锐利边缘、纹理 | `woodcut print, linocut, high contrast` |
| 国画/水墨 | 写意、留白、墨色层次 | `Chinese ink painting, sumi-e, xuan paper` |

### 按视觉风格分类

| 风格 | 特征 | 关键词 |
|------|------|--------|
| 写实 | 接近真实照片 | `photorealistic, hyperrealistic, lifelike` |
| 赛博朋克 | 霓虹、暗色调、科技感 | `cyberpunk, neon lights, futuristic, dystopian` |
| 蒸汽朋克 | 黄铜、齿轮、维多利亚 | `steampunk, brass, clockwork, Victorian` |
| 梦幻 | 柔和、发光、超现实 | `dreamy, ethereal, fantasy, soft glow` |
| 复古/怀旧 | 褪色、颗粒感、旧时光 | `vintage, retro, nostalgic, film grain, sepia` |
| 极简 | 简洁、留白、几何 | `minimalist, clean, simple, negative space` |
| 暗黑 | 深色调、高对比、哥特 | `dark, gothic, moody, high contrast, shadows` |
| 柔和/粉彩 | 低饱和、粉色系、温柔 | `pastel colors, soft, gentle, muted tones` |

---

## 四、色彩分析指南

### 色彩情绪对照表

| 色调 | 情绪感受 | 常见场景 |
|------|---------|---------|
| **暖色系** (红/橙/黄) | 温暖、活力、激情 | 日落、火焰、秋天 |
| **冷色系** (蓝/紫/青) | 冷静、科技、忧郁 | 夜空、海洋、科技 |
| **中性色** (灰/白/黑) | 高级、沉稳、专业 | 商务、建筑、极简 |
| **高饱和** | 活力、年轻、大胆 | 广告、时尚、波普 |
| **低饱和** | 优雅、复古、沉稳 | 复古风、文艺、胶片 |
| **互补色** | 对比强烈、视觉冲击 | 赛博朋克、波普艺术 |
| **类似色** | 和谐、统一、舒适 | 自然风景、柔和插画 |

### 色彩提取方法
1. 识别画面中占比最大的3-5种颜色
2. 判断主色调（dominant color）
3. 识别配色方案类型（互补/类似/单色/分裂互补）
4. 提取具体色值（如可识别）
5. 描述色彩情绪和氛围

---

## 五、光影分析指南

### 光影特征识别

| 特征 | 如何识别 | 提示词表达 |
|------|---------|-----------|
| **硬光** | 锐利阴影边缘、高对比 | `hard lighting, sharp shadows, high contrast` |
| **软光** | 柔和过渡、无明显阴影 | `soft lighting, diffused light, gentle shadows` |
| **体积光** | 可见光束、丁达尔效应 | `volumetric lighting, god rays, light shafts` |
| **边缘光** | 主体轮廓发光 | `rim lighting, backlight, edge light, hair light` |
| **环境光遮蔽** | 角落和缝隙变暗 | `ambient occlusion, contact shadows` |
| **次表面散射** | 半透明物体透光 | `subsurface scattering, translucent` |
| **焦散** | 光线折射产生的光斑 | `caustics, light patterns, refracted light` |

### 光影氛围组合

| 氛围 | 光影特征 | 提示词 |
|------|---------|--------|
| 电影感 | 侧光/逆光、高对比、色温差异 | `cinematic lighting, dramatic shadows, color grading` |
| 梦幻感 | 柔光、发光、低对比 | `soft ethereal lighting, glow effect, dreamy atmosphere` |
| 神秘感 | 低调光、阴影主导、局部照明 | `low key lighting, chiaroscuro, dramatic spot light` |
| 明亮感 | 高调光、均匀照明、无阴影 | `high key lighting, bright, evenly lit, airy` |

---

## 六、构图分析指南

### 视角识别

| 视角 | 特征 | 提示词 |
|------|------|--------|
| 平视 | 与主体等高，自然视角 | `eye-level shot, straight-on angle` |
| 俯视 | 从上往下看 | `high angle shot, looking down, top-down view` |
| 仰视 | 从下往上看 | `low angle shot, looking up, worm's eye view` |
| 鸟瞰 | 正上方俯瞰 | `bird's eye view, aerial view, top-down` |
| 虫视 | 极低角度 | `worm's eye view, ground level, extreme low angle` |
| 荷兰角 | 倾斜构图 | `Dutch angle, tilted frame, canted angle` |

### 构图法则识别

| 法则 | 特征 | 提示词 |
|------|------|--------|
| 三分法 | 主体在交叉点 | `rule of thirds composition, off-center` |
| 居中对称 | 主体在正中 | `centered composition, symmetrical, balanced` |
| 引导线 | 线条引导视线 | `leading lines, converging lines, vanishing point` |
| 框架构图 | 前景元素形成框架 | `frame within frame, natural framing` |
| 对角线 | 对角线元素 | `diagonal composition, dynamic diagonal` |
| 黄金螺旋 | 螺旋式构图 | `golden ratio, Fibonacci spiral composition` |

---

## 七、特殊效果识别

| 效果 | 特征 | 提示词 |
|------|------|--------|
| **景深虚化** | 背景模糊、主体清晰 | `bokeh, shallow depth of field, blurred background` |
| **运动模糊** | 运动物体模糊 | `motion blur, long exposure, panning shot` |
| **颗粒感** | 胶片质感 | `film grain, noise texture, ISO grain` |
| **色差** | 边缘彩色偏移 | `chromatic aberration, lens distortion` |
| **光晕** | 光源周围发光 | `lens flare, glow, bloom effect` |
| **双重曝光** | 两个画面叠加 | `double exposure, superimposed` |
| **故障艺术** | 数字失真效果 | `glitch art, digital distortion, pixel sorting` |
| **长曝光** | 光轨、水面丝滑 | `long exposure, light trails, silky water` |

---

## 八、多图批量分析规则

### 汇总表格模板

| 图片 | 主体 | 风格 | 主色调 | 光影 | 构图 |
|------|------|------|--------|------|------|
| 图1 | [描述] | [风格] | [颜色] | [光影] | [构图] |
| 图2 | [描述] | [风格] | [颜色] | [光影] | [构图] |
| 图3 | [描述] | [风格] | [颜色] | [光影] | [构图] |

### 合并提示词规则
当多张图片风格相似时，提取共同特征生成合并提示词：
1. 列出所有图片的共同元素
2. 合并相似的风格描述（取最精确的）
3. 保留每张图片的独特细节作为可选项
4. 标注哪些元素是固定的、哪些是可变的
