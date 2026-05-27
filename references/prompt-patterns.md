# 提示词模式库

本参考文档提供常见的提示词模式和模板，供优化时参考使用。

---

## 一、提示词结构公式

### 通用结构
```
[主体描述] + [环境/场景] + [风格/流派] + [光影/氛围] + [构图/视角] + [质量/技术参数] + [平台参数]
```

### 权重递减原则
越靠前的词权重越高。重要元素放在前面，次要细节放在后面。

---

## 二、质量修饰词库

### 分辨率与细节
| 等级 | 英文 | 中文说明 |
|------|------|---------|
| 最高 | `8k resolution, ultra high resolution, extremely detailed` | 8K超高清 |
| 高 | `4k, high resolution, highly detailed, intricate details` | 4K高清 |
| 中 | `detailed, sharp focus, clear` | 清晰细节 |
| 低 | `simple, clean, minimal detail` | 简约 |

### 画质风格
| 风格 | 英文关键词 |
|------|-----------|
| 摄影 | `photograph, photorealistic, RAW photo, DSLR, shot on Canon EOS R5` |
| 电影 | `cinematic, movie still, film grain, anamorphic lens, 35mm film` |
| 渲染 | `3D render, Octane render, Unreal Engine 5, ray tracing, CGI` |
| 插画 | `digital painting, illustration, concept art, artstation trending` |
| 动漫 | `anime style, manga, Studio Ghibli, Makoto Shinkai style` |

### 质量前缀（SD常用）
```
(masterpiece, best quality, ultra-detailed:1.2), (highly detailed:1.1),
professional, award-winning
```

---

## 三、风格关键词库

### 艺术流派
| 流派 | 英文关键词 | 适用场景 |
|------|-----------|---------|
| 印象派 | `impressionism, impressionist painting, Monet style` | 风景、光影 |
| 超现实 | `surrealism, Salvador Dali style, dreamlike, impossible geometry` | 梦幻、创意 |
| 赛博朋克 | `cyberpunk, neon lights, futuristic, dystopian city` | 科幻、未来 |
| 蒸汽朋克 | `steampunk, Victorian era, brass gears, clockwork` | 复古科幻 |
| 极简主义 | `minimalism, clean lines, negative space, Bauhaus` | 现代、简约 |
| 波普艺术 | `pop art, Andy Warhol style, bold colors, halftone` | 活泼、商业 |
| 水墨风 | `Chinese ink painting, sumi-e, brush stroke, wash painting` | 东方美学 |
| 像素风 | `pixel art, 16-bit, retro game, sprite art` | 游戏、复古 |

### 情绪氛围
| 情绪 | 英文关键词 |
|------|-----------|
| 温暖 | `warm, cozy, inviting, golden hour, soft lighting` |
| 冷酷 | `cold, icy, blue tone, frost, winter` |
| 神秘 | `mysterious, foggy, shadows, enigmatic, dark atmosphere` |
| 浪漫 | `romantic, soft pink, dreamy, rose petals, candlelight` |
| 史诗 | `epic, dramatic, grand, majestic, awe-inspiring` |
| 宁静 | `serene, peaceful, tranquil, calm, meditative` |
| 紧张 | `tense, dramatic lighting, high contrast, ominous` |

---

## 四、光影关键词库

### 光源类型
| 类型 | 英文关键词 |
|------|-----------|
| 自然光 | `natural light, sunlight, daylight` |
| 黄金时刻 | `golden hour, warm sunlight, sunset glow` |
| 蓝调时刻 | `blue hour, twilight, dusk` |
| 霓虹光 | `neon lights, neon glow, colorful artificial light` |
| 体积光 | `volumetric lighting, god rays, light beams, Tyndall effect` |
| 环境光 | `ambient light, soft diffused light, overcast` |
| 蜡烛光 | `candlelight, warm flickering light, intimate lighting` |
| 月光 | `moonlight, moonlit, silver light, night scene` |

### 光源方向
| 方向 | 英文关键词 |
|------|-----------|
| 正面光 | `front lighting, flat lighting` |
| 侧面光 | `side lighting, Rembrandt lighting` |
| 逆光 | `backlighting, rim light, silhouette` |
| 顶光 | `top-down lighting, overhead light` |
| 底光 | `underlighting, dramatic uplighting` |

---

## 五、构图关键词库

| 构图方式 | 英文关键词 |
|---------|-----------|
| 三分法 | `rule of thirds, off-center composition` |
| 对称 | `symmetrical composition, centered, balanced` |
| 引导线 | `leading lines, vanishing point, perspective lines` |
| 框架构图 | `frame within frame, natural framing` |
| 对角线 | `diagonal composition, dynamic angle` |
| 极简构图 | `negative space, minimalist composition, isolated subject` |

### 景别
| 景别 | 英文关键词 |
|------|-----------|
| 特写 | `close-up, macro, detailed shot` |
| 近景 | `medium close-up, portrait shot` |
| 中景 | `medium shot, waist-up` |
| 全景 | `full shot, wide shot` |
| 远景 | `wide angle, panoramic, bird's eye view` |

### 景深
| 景深 | 英文关键词 |
|------|-----------|
| 浅景深 | `shallow depth of field, bokeh, blurred background, f/1.8` |
| 深景深 | `deep depth of field, everything in focus, f/16` |

---

## 六、Midjourney 参数速查

### 基础参数
| 参数 | 说明 | 示例 |
|------|------|------|
| `--ar` | 画幅比例 | `--ar 16:9`, `--ar 3:4`, `--ar 9:16` |
| `--s` | 风格化程度 (0-1000) | `--s 250` (低), `--s 750` (高) |
| `--q` | 画质 (0.25/0.5/1) | `--q 1` (标准), `--q 2` (高清) |
| `--v` | 模型版本 | `--v 6.1`, `--v 6` |
| `--niji` | 动漫模型 | `--niji 6` |
| `--style raw` | 减少AI美化 | `--style raw` |
| `--no` | 负面提示词 | `--no text, watermark, blur` |
| `--c` | 混沌度 (0-100) | `--c 20` |

### 风格化建议
- 写实摄影：`--s 100-250 --style raw`
- 艺术创作：`--s 400-750`
- 动漫风格：`--niji 6 --s 250`
- 创意实验：`--c 30-50`

---

## 七、Stable Diffusion 提示词语法

### 权重控制
```
(keyword:1.5)        # 增加权重
(keyword:0.5)        # 降低权重
((keyword))          # 1.1倍权重
(((keyword)))        # 1.21倍权重
[keyword]            # 降低权重
```

### 常用负面提示词
```
(worst quality, low quality:1.4), (deformed, distorted, disfigured:1.3),
poorly drawn, bad anatomy, wrong anatomy, extra limb, missing limb,
floating limbs, (mutated hands and fingers:1.4), disconnected limbs,
mutation, mutated, ugly, disgusting, blurry, amputation, watermark,
text, signature, logo
```

### 采样器推荐
| 采样器 | 特点 | 适用场景 |
|--------|------|---------|
| `DPM++ 2M Karras` | 速度快、质量高 | 通用 |
| `Euler a` | 创意性强 | 艺术创作 |
| `DPM++ SDE Karras` | 细节丰富 | 写实 |
| `DDIM` | 稳定 | img2img |

---

## 八、常见场景模板

### 人物肖像
```
[年龄] [性别] [ ethnicity ] [特征描述], [表情] [姿态],
wearing [服装描述], [发型描述],
[背景/环境], [光影], [风格], [质量词]
```

### 风景摄影
```
[地点类型] [时间/季节], [天气], [自然元素],
[光影效果], [氛围词], [构图],
photograph, shot on [相机型号], [镜头描述], [质量词]
```

### 产品展示
```
[产品名称] [材质/颜色], [状态描述],
placed on [台面/背景], [道具/装饰],
studio lighting, softbox, product photography,
commercial photography, [质量词]
```

### 室内设计
```
[房间类型] interior design, [风格描述],
[家具描述], [材质描述], [色彩方案],
natural light, [视角], architectural photography,
[质量词]
```

### 游戏概念图
```
[场景/角色概念], [风格描述],
[环境细节], [氛围效果],
concept art, digital painting, artstation trending,
[质量词]
```
