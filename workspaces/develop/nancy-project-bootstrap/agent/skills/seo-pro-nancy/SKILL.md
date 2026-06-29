# Skill: 中英教育网站 (Nancy) 全面 SEO 策略

## 简介
基于 Nancy 老师 10+ 年教学口碑，将“品牌效应”最大化转为搜索引擎流量的专业策略。

## 🎯 核心策略 (Know-how)

### 1. 技术底座 (Technical SEO)
- **动态 Sitemap**: 每上架一个播客，自动更新根目录下 `sitemap.xml`。
- ** Robots.txt 策略**: 在测试阶段（Grand Opening 前）对全文进行 `Disallow: /` 屏蔽，防止垃圾流量污染。

### 2. 内容层 (Content SEO)
- **视频省流 SEO**: 嵌套 YouTube 视频时，必须在 HTML 中提供详细的文本摘要和关键词，确保搜索引擎能“读懂”视频内容。
- **双语 TDK**: 所有页面 Meta Tag 必须包含三语切换逻辑。

## 🛠 自动化脚本 (Scripts)
本 Skill 携带一段 Python 脚本，用于自动检测页面内的图片是否缺失 `alt` 属性（Nancy 曾担心的图片信任问题）。

## ⚠️ 风险审计
- **缓存雪崩**: 提醒用户在更换头像/课程封面时，通过 S3 强行刷新 CDN 缓存。
