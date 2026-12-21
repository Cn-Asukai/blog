# 博客使用与写作指南

本仓库基于 **Astro Theme Pure** 搭建，已完成主要界面汉化与预置内容清理。

---

## 常用命令

```powershell
bun dev        # 启动本地开发预览（默认 http://localhost:4321）
bun pure new   # 快速新建一篇博客文章
bun run build  # 类型检查 + 生产构建
bun preview    # 本地预览构建产物
```

> **提示**：如果你删除了大量文章或文档后遇到旧图片/旧集合报错，清理缓存目录后重新运行即可：
>
> ```powershell
> Remove-Item -Path .astro,.vercel,dist,node_modules\.astro,node_modules\.vite -Recurse -Force -ErrorAction SilentlyContinue
> bun run build
> ```

---

## 1. 新建博客文章（`/blog`）

方式一：使用命令快速生成模板：

```powershell
bun pure new
```

方式二：直接在 `src/content/blog/` 下新建 `.md` / `.mdx` 文件（若文章包含本地配图，建议建文件夹 `src/content/blog/文章slug/index.md` 并将图片放在同目录下）。

Frontmatter 字段定义见 `src/content.config.ts`：

```markdown
---
title: 文章标题（最多 60 字，必填）
description: 文章摘要（最多 160 字，必填）
publishDate: 2026-12-21
updatedDate: 2026-12-21 # 可选
tags:
  - 随笔
  - 技术
draft: false # 设为 true 时仅本地预览可见，构建时忽略
pin: false # 可选：置顶文章
---

正文内容写在这里。
```

> **关于标签与归档**：`/tags` 和 `/archives` 会根据已发布文章的 `tags` 与 `publishDate` 自动生成，无需手动维护。

---

## 2. 新建文档（`/docs`）

1. 在 `src/content/docs/<分类目录>/` 下新建 `.md` 或 `.mdx` 文件，例如 `src/content/docs/setup/my-guide.md`。
2. 文件开头填写 Frontmatter：

```markdown
---
title: 文档标题（最多 60 字，必填）
description: 文档简介（最多 160 字，必填）
order: 1 # 排序权重，数字越小越靠前（默认 999）
draft: false # 可选
---

文档正文内容。
```

3. **文档分类目录**：当前支持的分类定义在 `src/pages/docs/DocsContents.astro` 中的 `docCategories`：
   - `setup`：基础配置
   - `integrations`：功能集成
   - `advanced`：进阶指南

   如需新增或修改分类名称，直接编辑 `src/pages/docs/DocsContents.astro` 的 `docCategories` 对象即可。

---

## 3. 新增项目（`/projects`）

编辑 `src/pages/projects/index.astro`，在 `projects` 数组中添加项目对象：

```ts
const projects = [
  {
    name: '项目名称',
    description: '一句话简介',
    // image: 'cover.png', // 可选：将封面图放入 src/assets/projects/ 后填写文件名
    links: [
      { type: 'github', href: 'https://github.com/Cn-Asukai/blog' },
      { type: 'site', href: 'https://your-site.com' }
      // type 支持：'github' | 'site' | 'doc' | 'release'
    ]
  }
]
```

---

## 4. 新增友链（`/links`）

编辑 `public/links.json`，向对应分组的 `link_list` 数组中添加对象：

- `cf-links`：朋友们（普通友链）
- `inactive-links`：暂时失联的站点
- `special-links`：特别链接

```json
{
  "name": "朋友站名",
  "intro": "一句话简介",
  "link": "https://example.com/",
  "avatar": "https://example.com/avatar.png"
}
```

> 本站友链展示信息（名称、简介、链接、头像）可在 `src/site.config.ts` 的 `integ.links.applyTip` 中修改。

---

## 5. 常用站点配置位置

| 配置项 | 文件路径 |
| :--- | :--- |
| 站名、作者、导航菜单、页脚、随机一言 | `src/site.config.ts` |
| 站点域名（`site`）与部署适配器（Vercel / 静态） | `astro.config.ts` |
| 首页个人简介、技能标签 | `src/pages/index.astro` |
| 关于页内容与建站时间线 | `src/pages/about/index.astro` |
| 站点声明正文（隐私政策/版权/免责） | `src/pages/terms/*.md` |
