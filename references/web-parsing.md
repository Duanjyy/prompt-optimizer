# 网页解析指南

本参考文档提供网站反向解析时的分析框架和技术指南。

---

## 一、分析流程总览

```
URL输入 → 页面获取 → 全局感知 → 设计系统提取 → 组件分析 → 布局分析 → 文档生成
```

### 分析顺序
1. **页面获取**：使用web工具获取网页内容
2. **全局感知**：整体风格、行业类型、设计语言
3. **颜色系统**：提取完整色彩方案
4. **字体系统**：字体族、字号层级、字重
5. **间距系统**：间距规律、栅格系统
6. **组件规范**：按钮、卡片、导航等组件样式
7. **布局模式**：页面结构、响应式断点
8. **交互特征**：动画、过渡、悬停效果
9. **文档输出**：生成design.md并保存

---

## 二、颜色系统提取

### 提取方法
1. 从CSS变量中提取（`:root` 或 `body` 中的 `--color-*` 变量）
2. 从Tailwind类名推断（`bg-blue-500` → `#3B82F6`）
3. 从内联样式中提取
4. 从图片和图标中推断品牌色

### 颜色分类标准

| 类别 | 说明 | 提取来源 |
|------|------|---------|
| **Primary** | 品牌主色，CTA按钮、链接 | 按钮、链接、强调元素 |
| **Primary Hover** | 主色悬停态 | CSS :hover 状态 |
| **Secondary** | 辅助色，次要操作 | 次要按钮、标签 |
| **Background** | 页面背景色 | body/html background |
| **Surface** | 卡片、面板背景 | 卡片、弹窗背景 |
| **Text Primary** | 主文字颜色 | 标题、正文 |
| **Text Secondary** | 辅助文字颜色 | 描述、时间戳 |
| **Border** | 边框颜色 | 分割线、卡片边框 |
| **Success** | 成功状态色 | 成功提示、确认按钮 |
| **Warning** | 警告状态色 | 警告提示 |
| **Error** | 错误状态色 | 错误提示、删除按钮 |

### 常见设计系统色值参考

#### Tailwind CSS 色板
| 名称 | 50 | 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800 | 900 |
|------|----|----|----|----|----|----|----|----|----|-----|
| Slate | #F8FAFC | #F1F5F9 | #E2E8F0 | #CBD5E1 | #94A3B8 | #64748B | #475569 | #334155 | #1E293B | #0F172A |
| Gray | #F9FAFB | #F3F4F6 | #E5E7EB | #D1D5DB | #9CA3AF | #6B7280 | #4B5563 | #374151 | #1F2937 | #111827 |
| Blue | #EFF6FF | #DBEAFE | #BFDBFE | #93C5FD | #60A5FA | #3B82F6 | #2563EB | #1D4ED8 | #1E40AF | #1E3A8A |
| Indigo | #EEF2FF | #E0E7FF | #C7D2FE | #A5B4FC | #818CF8 | #6366F1 | #4F46E5 | #4338CA | #3730A3 | #312E81 |
| Purple | #FAF5FF | #F3E8FF | #E9D5FF | #D8B4FE | #C084FC | #A855F7 | #9333EA | #7E22CE | #6B21A8 | #581C87 |
| Green | #F0FDF4 | #DCFCE7 | #BBF7D0 | #86EFAC | #4ADE80 | #22C55E | #16A34A | #15803D | #166534 | #14532D |
| Red | #FEF2F2 | #FEE2E2 | #FECACA | #FCA5A5 | #F87171 | #EF4444 | #DC2626 | #B91C1C | #991B1B | #7F1D1D |

#### Material Design 色板
| 名称 | 50 | 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800 | 900 |
|------|----|----|----|----|----|----|----|----|----|-----|
| Blue | #E3F2FD | #BBDEFB | #90CAF9 | #64B5F6 | #42A5F5 | #2196F3 | #1E88E5 | #1976D2 | #1565C0 | #0D47A1 |
| Pink | #FCE4EC | #F8BBD0 | #F48FB1 | #F06292 | #EC407A | #E91E63 | #D81B60 | #C2185B | #AD1457 | #880E4F |
| Teal | #E0F2F1 | #B2DFDB | #80CBC4 | #4DB6AC | #26A69A | #009688 | #00897B | #00796B | #00695C | #004D40 |

---

## 三、字体系统提取

### 提取方法
1. 从CSS `font-family` 属性提取
2. 从 `@import` 或 `<link>` 标签识别Google Fonts
3. 从Tailwind类名推断（`font-sans` → Inter/system-ui）
4. 从浏览器开发者工具的Computed Styles获取

### 字体分类

| 类别 | 常见字体 | 适用场景 |
|------|---------|---------|
| **无衬线** | Inter, Roboto, Open Sans, Poppins, system-ui | 正文、UI、现代网站 |
| **衬线** | Playfair Display, Merriweather, Lora, Georgia | 标题、编辑、传统网站 |
| **等宽** | JetBrains Mono, Fira Code, Source Code Pro | 代码、技术文档 |
| **展示** | Space Grotesk, Clash Display, Satoshi | 品牌标题、Hero区 |

### 字号层级参考

| 层级 | 常见范围 | Tailwind | 说明 |
|------|---------|----------|------|
| **Display** | 48-72px | `text-5xl` ~ `text-7xl` | 首屏大标题 |
| **H1** | 36-48px | `text-4xl` ~ `text-5xl` | 页面主标题 |
| **H2** | 28-36px | `text-3xl` ~ `text-4xl` | 区块标题 |
| **H3** | 20-28px | `text-xl` ~ `text-2xl` | 子标题 |
| **H4** | 16-20px | `text-lg` ~ `text-xl` | 小标题 |
| **Body** | 14-18px | `text-sm` ~ `text-base` | 正文 |
| **Small** | 12-14px | `text-xs` ~ `text-sm` | 辅助文字 |
| **Caption** | 10-12px | `text-[10px]` ~ `text-xs` | 标签、脚注 |

### 字重参考

| 字重 | 数值 | Tailwind | 用途 |
|------|------|----------|------|
| Thin | 100 | `font-thin` | 装饰性文字 |
| Light | 300 | `font-light` | 辅助文字 |
| Regular | 400 | `font-normal` | 正文 |
| Medium | 500 | `font-medium` | 按钮、标签 |
| Semibold | 600 | `font-semibold` | 小标题、强调 |
| Bold | 700 | `font-bold` | 标题 |
| Extrabold | 800 | `font-extrabold` | 大标题 |
| Black | 900 | `font-black` | 展示文字 |

---

## 四、间距系统提取

### 提取方法
1. 分析组件的 `padding` 和 `margin` 值
2. 识别间距的数学规律（4px/8px/12px/16px/24px/32px/48px/64px）
3. 检查是否使用Tailwind间距系统

### 常见间距系统

#### 4px基准系统
```
4px, 8px, 12px, 16px, 20px, 24px, 32px, 40px, 48px, 64px, 80px, 96px, 128px
```

#### 8px基准系统
```
8px, 16px, 24px, 32px, 40px, 48px, 64px, 80px, 96px, 120px
```

#### Tailwind间距映射
| Tailwind | px | rem |
|----------|-----|-----|
| `p-1` | 4px | 0.25rem |
| `p-2` | 8px | 0.5rem |
| `p-3` | 12px | 0.75rem |
| `p-4` | 16px | 1rem |
| `p-5` | 20px | 1.25rem |
| `p-6` | 24px | 1.5rem |
| `p-8` | 32px | 2rem |
| `p-10` | 40px | 2.5rem |
| `p-12` | 48px | 3rem |
| `p-16` | 64px | 4rem |
| `p-20` | 80px | 5rem |
| `p-24` | 96px | 6rem |

### 容器规范参考

| 属性 | 常见值 | 说明 |
|------|--------|------|
| **max-width** | 1200px / 1280px / 1440px | 最大内容宽度 |
| **padding (mobile)** | 16px / 20px | 移动端内边距 |
| **padding (tablet)** | 24px / 32px | 平板内边距 |
| **padding (desktop)** | 32px / 48px | 桌面内边距 |
| **section-gap** | 64px / 80px / 96px | 区块间距 |

---

## 五、组件规范提取

### 通用组件分析要点

#### 按钮 (Button)
```css
/* 分析要点 */
- 尺寸: padding, height, font-size
- 颜色: background, color, border
- 圆角: border-radius
- 字重: font-weight
- 过渡: transition
- 悬停: hover 状态变化
- 禁用: disabled 状态
```

#### 卡片 (Card)
```css
/* 分析要点 */
- 背景: background
- 圆角: border-radius
- 内边距: padding
- 边框: border
- 阴影: box-shadow
- 悬停: hover 效果（提升/阴影变化）
```

#### 导航栏 (Navbar)
```css
/* 分析要点 */
- 高度: height / padding
- 背景: background (透明/固定/毛玻璃)
- 布局: flex 布局方式
- Logo: 大小和位置
- 链接: 间距、颜色、悬停效果
- CTA按钮: 样式和位置
- 移动端: 汉堡菜单行为
```

#### 输入框 (Input)
```css
/* 分析要点 */
- 尺寸: height, padding
- 边框: border (颜色、宽度)
- 圆角: border-radius
- 聚焦: focus 状态 (边框颜色、阴影)
- 占位符: placeholder 颜色
```

### 阴影系统参考

| 等级 | CSS | Tailwind | 用途 |
|------|-----|----------|------|
| **无** | `none` | `shadow-none` | 扁平设计 |
| **小** | `0 1px 2px rgba(0,0,0,0.05)` | `shadow-sm` | 微妙层次 |
| **中** | `0 4px 6px rgba(0,0,0,0.07)` | `shadow` | 卡片 |
| **大** | `0 10px 15px rgba(0,0,0,0.1)` | `shadow-lg` | 弹窗 |
| **特大** | `0 20px 25px rgba(0,0,0,0.1)` | `shadow-xl` | 模态框 |

### 圆角系统参考

| 等级 | CSS | Tailwind | 用途 |
|------|-----|----------|------|
| **无** | `0` | `rounded-none` | 全角按钮 |
| **小** | `4px` | `rounded-sm` | 输入框 |
| **中** | `8px` | `rounded-lg` | 卡片、按钮 |
| **大** | `12px` | `rounded-xl` | 大卡片 |
| **全** | `9999px` | `rounded-full` | 头像、胶囊按钮 |

---

## 六、布局分析

### 常见布局模式

| 布局类型 | 特征 | 适用场景 |
|---------|------|---------|
| **单列居中** | 内容居中，max-width限制 | 博客、文档 |
| **双栏** | 左侧内容+右侧边栏 | 博客、文档站 |
| **三栏** | 左导航+中内容+右侧栏 | 管理后台 |
| **网格** | CSS Grid等宽/不等宽列 | 产品展示、图库 |
| **Hero+Features** | 大Banner+功能卡片 | SaaS落地页 |
| **Dashboard** | 数据卡片+图表+表格 | 数据面板 |

### 响应式断点参考

| 框架 | Mobile | Tablet | Desktop | Wide |
|------|--------|--------|---------|------|
| **Tailwind** | < 640px | 640-1024px | 1024-1280px | > 1280px |
| **Bootstrap** | < 576px | 576-768px | 768-992px | > 1200px |
| **Material** | < 600px | 600-960px | 960-1280px | > 1280px |
| **Ant Design** | < 576px | 576-768px | 768-992px | > 1200px |

### 布局变化规则
- **Mobile → Tablet**: 单列→双列，汉堡菜单→侧边栏
- **Tablet → Desktop**: 双列→多列，完整导航显示
- **Desktop → Wide**: 内容居中，增加侧边栏或扩大间距

---

## 七、交互特征分析

### 常见交互模式

| 交互类型 | 分析要点 | CSS关键词 |
|---------|---------|----------|
| **悬停效果** | 颜色变化、位移、阴影增强 | `:hover`, `transition` |
| **过渡动画** | 过渡时间、缓动函数 | `transition: all 0.3s ease` |
| **加载动画** | 骨架屏、旋转图标、进度条 | `@keyframes`, `animation` |
| **滚动效果** | 视差滚动、渐入动画 | `scroll-event`, `intersection observer` |
| **暗色模式** | 颜色切换方案 | `@media (prefers-color-scheme)` |
| **毛玻璃** | 背景模糊效果 | `backdrop-filter: blur()` |

### 缓动函数参考

| 名称 | CSS | 特点 |
|------|-----|------|
| 线性 | `linear` | 匀速 |
| 缓入 | `ease-in` | 慢→快 |
| 缓出 | `ease-out` | 快→慢 |
| 缓入缓出 | `ease-in-out` | 慢→快→慢 |
| 弹性 | `cubic-bezier(0.68, -0.55, 0.27, 1.55)` | 回弹效果 |

---

## 八、行业风格识别

### 常见行业设计特征

| 行业 | 典型特征 | 常见色彩 |
|------|---------|---------|
| **SaaS** | 简洁、功能导向、深色/浅色双主题 | 蓝紫系、渐变 |
| **电商** | 产品图突出、CTA醒目、信任标识 | 红橙系（促销）、蓝系（信任） |
| **金融** | 专业、稳重、数据可视化 | 蓝色系、深色系 |
| **教育** | 友好、清晰、层次分明 | 绿色系、蓝色系 |
| **医疗** | 清洁、信任、专业 | 蓝色系、白色系 |
| **游戏** | 沉浸、动感、暗色调 | 紫色系、红色系、渐变 |
| **餐饮** | 温暖、食欲感、高品质 | 暖色系、棕色系 |
| **科技** | 未来感、极简、深色主题 | 蓝色系、紫色系、渐变 |

---

## 九、design.md 生成规范

### 文件结构
```markdown
# [网站名称] 设计系统文档

## 1. 概览
- 网站URL
- 整体风格描述
- 设计语言
- 主题模式

## 2. 颜色系统
- 颜色Token表格
- 渐变方案
- 透明度规范

## 3. 字体系统
- 字体族定义
- 字号层级
- 字重使用
- 行高和字间距

## 4. 间距系统
- 基础单位
- 间距Token
- 容器规范

## 5. 组件规范
- 按钮样式
- 卡片样式
- 表单样式
- 导航样式
- 其他组件

## 6. 布局系统
- 栅格系统
- 响应式断点
- 页面结构

## 7. 交互规范
- 过渡动画
- 悬停效果
- 加载状态

## 8. 图标和图片
- 图标风格
- 图片规格
- 占位图规范

## 9. AI复刻提示词
- 编程助手提示词
- 设计工具提示词
```

### 保存规则
- **文件名**: `design.md`
- **保存位置**: 项目根目录
- **编码**: UTF-8
- **格式**: 标准Markdown，支持表格和代码块
