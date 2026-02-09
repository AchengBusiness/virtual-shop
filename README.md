# Cloudflare Pages 测试网站

这是一个超简单的测试网站，用于验证 Cloudflare Pages 部署是否正常。

## 快速部署步骤

### 方法1：通过 GitHub

1. **上传到 GitHub：**
   - 访问：https://github.com/new
   - 创建仓库名：`test-site`
   - 选择 Public（公开）
   - 创建后点击 "uploading an existing file"
   - 上传 `index.html` 文件
   - 提交

2. **在 Cloudflare 部署：**
   - 访问：https://dash.cloudflare.com/
   - Workers & Pages → Create application → Pages → Connect to Git
   - 选择 `test-site` 仓库
   - 配置：
     ```
     Build command: [留空]
     Build output directory: /
     ```
   - 点击 Save and Deploy

3. **完成！**
   - 1-2分钟后访问你的网站
   - 地址：`https://test-site-xxx.pages.dev`

### 方法2：直接上传（最快）

1. **在 Cloudflare：**
   - 访问：https://dash.cloudflare.com/
   - Workers & Pages → Create application → Pages
   - 选择 "Upload assets"

2. **上传文件：**
   - 拖拽 `index.html` 文件
   - 或点击上传

3. **填写项目名：**
   - 输入：`test-site`
   - 点击 Deploy

4. **完成！**
   - 30秒后网站上线

## 文件说明

- `index.html` - 唯一需要的文件
- 纯静态HTML，无需任何配置
- 无需构建步骤
- 无需依赖

## 部署后看到什么

访问网站后会看到：
- 部署成功的提示
- 当前网站信息
- 已启用的功能列表
- 实时时间显示

## 下一步

测试成功后，你可以：
1. 替换为你的实际网站内容
2. 添加更多页面
3. 集成 Cloudflare Functions
4. 绑定自定义域名

## 技术栈

- 纯 HTML + CSS + JavaScript
- 无框架依赖
- 响应式设计
- 支持所有现代浏览器
