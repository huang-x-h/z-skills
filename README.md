# z-skills

**综合性 AI 技能开发工具包** - 基于 `z-ai-web-dev-sdk` 的模块化 AI 能力集合

`z.ai` 开源的 `Skills` 是一个功能全面的 AI 技能库，提供了从语音识别、大语言模型对话到文档处理、前端设计等全方位的 AI 开发能力。每个技能模块都是独立设计的，可以根据项目需求灵活组合使用。

## 目录

- [模块概览](#模块概览)
- [模块详解](#模块详解)
- [技术架构](#技术架构)

## 模块概览

| 模块 | 功能 | 许可证 | 状态 |
|------|------|--------|------|
| [ASR](#asr-语音识别) | 语音转文字 | MIT | 稳定 |
| [LLM](#llm-大语言模型) | 对话式 AI | MIT | 稳定 |
| [TTS](#tts-语音合成) | 文字转语音 | MIT | 稳定 |
| [VLM](#vlm-视觉语言模型) | 图像理解与分析 | MIT | 稳定 |
| [Canvas Design](#canvas-design-画布设计) | 视觉艺术创建 | 专有 | 稳定 |
| [DOCX](#docx-word-文档处理) | Word 文档操作 | 专有 | 稳定 |
| [PDF](#pdf-文档处理) | PDF 操作工具 | MIT | 稳定 |
| [PPTX](#pptx-powerpoint-处理) | 演示文稿操作 | 专有 | 稳定 |
| [Image Generation](#image-generation-图像生成) | AI 图像生成 | MIT | 稳定 |
| [Video Generation](#video-generation-视频生成) | AI 视频生成 | MIT | 稳定 |
| [Web Reader](#web-reader-网页阅读器) | 网页内容提取 | MIT | 稳定 |
| [Web Search](#web-search-网络搜索) | 网络搜索能力 | MIT | 稳定 |
| [XLSX](#xlsx-excel-电子表格) | 电子表格操作 | 专有 | 稳定 |
| [Frontend Design](#frontend-design-前端设计) | UI/UX 设计实现 | MIT | 稳定 |

## 模块详解

### ASR (语音识别)

**功能**: 将音频文件转换为文字

**特点**:
- 支持 base64 编码音频文件
- 多种音频格式支持
- 高准确率转录

**使用场景**: 音频文件转录、语音输入功能、音频内容分析、会议记录生成

**示例**: [ASR/SKILL.md](ASR/SKILL.md)

```typescript
const asr = new ASRService();
const result = await asr.transcribe({
  file: './audio.wav'
});
```

---

### LLM (大语言模型)

**功能**: 对话式 AI 和文本生成

**特点**:
- 多轮对话支持
- 系统提示定制
- 上下文管理
- 流式响应

**使用场景**: 聊天机器人、AI 助手、内容创作、代码生成、文本分析

**示例**: [LLM/SKILL.md](LLM/SKILL.md)

```typescript
const llm = new LLMService();
const response = await llm.chat({
  prompt: "Explain quantum computing",
  system: "You are a helpful physics tutor"
});
```

---

### TTS (语音合成)

**功能**: 将文字转换为自然语音

**特点**:
- 多种声音选择
- 可调节语速
- 多种音频格式输出
- 单次最多 1024 字符

**使用场景**: 语音助手、有声书创建、语音导航、语音应用

**示例**: [TTS/SKILL.md](TTS/SKILL.md)

```typescript
const tts = new TTSService();
const audio = await tts.synthesize({
  text: "Hello, world!",
  voice: "alloy",
  speed: 1.0
});
```

---

### VLM (视觉语言模型)

**功能**: 图像理解和多模态交互

**特点**:
- 支持图像 URL
- 支持 base64 编码图像
- 图像内容分析
- 视觉问答

**使用场景**: 图像分析、视觉内容理解、多模态 AI 应用、图像标注

**示例**: [VLM/SKILL.md](VLM/SKILL.md)

```typescript
const vlm = new VLMService();
const analysis = await vlm.analyze({
  image: "https://example.com/photo.jpg",
  prompt: "What's in this image?"
});
```

---

### Canvas Design (画布设计)

**功能**: 创建美观的视觉艺术（PNG 和 PDF）

**特点**:
- 设计哲学表达
- 原创视觉设计
- 高质量输出
- 丰富的字体资源

**使用场景**: 海报设计、艺术品创建、营销材料、视觉内容创作

---

### DOCX (Word 文档处理)

**功能**: Word 文档的创建、编辑和分析

**特点**:
- 文档结构保留
- 格式处理
- 评论系统
- 修订跟踪
- 红线工作流程

**使用场景**: 报告生成、文档自动化、合同处理、模板填充

---

### PDF (文档处理)

**功能**: PDF 操作工具包

**特点**:
- 提取文字和表格
- 创建新 PDF
- 合并/分割文档
- 表单处理
- 使用 pypdf、pdfplumber 等 Python 库

**使用场景**: 文档转换、数据提取、表单填写、PDF 报告生成

---

### PPTX (PowerPoint 处理)

**功能**: 演示文稿的创建、编辑和分析

**特点**:
- HTML 到 PowerPoint 转换
- 布局处理
- 注释管理
- 丰富的模板支持

**使用场景**: 演示文稿自动化、报告生成、培训材料创建

---

### Image Generation (图像生成)

**功能**: AI 图像生成

**特点**:
- 从文本描述创建图像
- 多种图像尺寸支持
- Base64 编码输出
- CLI 快速生成工具

**使用场景**: 创意设计、营销素材、内容创作、原型设计

---

### Video Generation (视频生成)

**功能**: AI 视频生成

**特点**:
- 从文本提示生成视频
- 从图像生成视频
- 异步任务管理
- 状态轮询
- 结果检索

**使用场景**: 视频内容创建、营销视频、动画生成、社交媒体内容

---

### Web Reader (网页阅读器)

**功能**: 网页内容提取

**特点**:
- 自动内容提取
- 标题和元数据检索
- HTML 处理
- 发布时间检测
- Markdown 或文本格式输出

**使用场景**: 网页抓取、文章内容提取、页面分析、数据收集

---

### Web Search (网络搜索)

**功能**: 网络搜索能力

**特点**:
- 结构化搜索结果
- URL 和摘要提取
- 元数据检索
- 实时信息获取

**使用场景**: 信息检索、研究辅助、内容发现、数据收集

---

### XLSX (Excel 电子表格)

**功能**: 电子表格创建、编辑和分析

**特点**:
- 零公式错误保证
- 行业标准颜色约定
  - 蓝色 = 输入
  - 黑色 = 公式
  - 绿色 = 内部链接
  - 红色 = 外部链接
- 财务模型颜色编码标准
- 公式重计算

**使用场景**: 财务模型、数据报表、自动化表格、数据分析

---

### Frontend Design (前端设计)

**功能**: 综合性前端设计和 UI/UX 实现

**技术栈**: React、TypeScript、Tailwind CSS

**特点**:
- 完整的设计令牌系统
- 可访问性合规（WCAG）
- 创意执行
- 组件库示例
- 响应式设计

**使用场景**: UI 设计实现、设计系统开发、组件库创建、Web 应用开发
