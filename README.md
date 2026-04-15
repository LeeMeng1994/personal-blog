# 个人博客

一个纯前端实现的个人博客网站，单 HTML 文件，无需后端，可直接部署到 GitHub Pages。

## 设计特色

- 📖 **文学杂志风** - 米白底色 + 衬线字体，典雅阅读体验
- 📝 **单页应用** - 一个 HTML 文件包含所有功能
- 📱 **响应式布局** - 适配手机、平板、桌面
- 🎨 **简约设计** - 无冗余元素，专注内容阅读

## 页面结构

```
personal-blog/
└── index.html          # 完整博客（含4个页面）
```

### 包含页面

1. **首页** - 博客介绍、最新文章推荐
2. **随笔列表** - 所有文章列表，支持分类筛选
3. **文章详情** - 完整文章内容展示
4. **关于/联系** - 博主介绍和联系方式

## 内置文章

共 6 篇示例文章：
- 春日随笔
- 关于写作这件事
- 技术随想
- 读书笔记
- 生活感悟
- 旅行日记

## 技术实现

- **纯 HTML/CSS/JS** - 无框架依赖
- **CSS Grid/Flexbox** - 现代布局
- **原生 JavaScript** - 路由切换、数据渲染
- **LocalStorage** - 文章数据存储

## 部署方式

### GitHub Pages（推荐）
1. Fork 或上传本仓库
2. 进入 Settings → Pages
3. Source 选择 Deploy from a branch
4. Branch 选择 master / (root)
5. 访问 `https://你的用户名.github.io/personal-blog/`

### 直接打开
双击 `index.html` 即可在浏览器中预览。

## 自定义内容

编辑 `index.html` 中的 `blogData` 对象：

```javascript
const blogData = {
  title: "你的博客名称",
  author: "你的名字",
  articles: [
    // 添加你的文章
  ]
};
```

## License

MIT
