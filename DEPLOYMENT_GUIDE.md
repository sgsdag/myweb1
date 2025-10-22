# GitHub Pages 部署指南

## 🚀 解决404错误的完整步骤

### 1. 检查仓库设置

1. **进入你的GitHub仓库** (`sgsdag/myweb1`)
2. 点击 **Settings** 标签
3. 在左侧菜单中找到 **Pages**
4. 在 **Source** 部分选择：
   - **GitHub Actions** (推荐) 或
   - **Deploy from a branch** → 选择 `main` 分支 → 选择 `/ (root)` 文件夹

### 2. 确保文件结构正确

你的仓库应该包含以下文件：
```
myweb1/
├── index.html          # 主页面文件
├── README.md           # 项目说明
├── _config.yml         # Jekyll配置
├── .gitignore          # Git忽略文件
└── .github/
    └── workflows/
        └── deploy.yml  # 自动部署配置
```

### 3. 提交所有文件到GitHub

```bash
# 在本地项目目录中执行
git add .
git commit -m "添加个人网站文件"
git push origin main
```

### 4. 等待部署完成

1. 进入仓库的 **Actions** 标签
2. 查看部署状态，等待显示 ✅ 绿色勾号
3. 部署完成后，访问：`https://sgsdag.github.io/myweb1/`

### 5. 常见问题解决

#### 问题1：仍然显示404
**解决方案：**
- 确保 `index.html` 在仓库根目录
- 检查文件名大小写（GitHub Pages区分大小写）
- 等待5-10分钟让缓存更新

#### 问题2：页面显示但样式丢失
**解决方案：**
- 检查Tailwind CSS CDN链接是否正常
- 确保网络连接正常

#### 问题3：自定义域名问题
**解决方案：**
- 在仓库根目录创建 `CNAME` 文件
- 内容为你的域名，如：`yourdomain.com`

### 6. 验证部署

访问以下URL确认部署成功：
- `https://sgsdag.github.io/myweb1/`
- 检查所有链接是否正常工作
- 测试移动端显示效果

### 7. 自定义设置

#### 修改网站信息
编辑 `index.html` 文件中的以下内容：
- 第15行：`<title>我的个人主页</title>`
- 第16行：`<meta name="description" content="...">`
- 第25行：`我的名字` (替换为你的真实姓名)
- 第30行：`我的名字` (导航栏显示)
- 第40行：`我的名字` (主页标题)
- 第42行：自我介绍文字

#### 更新社交链接
修改社交链接区块中的URL：
- 小红书链接
- 抖音链接  
- GitHub链接
- 邮箱地址

### 8. 高级配置

#### 使用自定义域名
1. 在仓库根目录创建 `CNAME` 文件
2. 内容为你的域名：`yourdomain.com`
3. 在域名服务商设置CNAME记录指向 `sgsdag.github.io`

#### 启用HTTPS
GitHub Pages自动提供HTTPS，在设置中勾选"Enforce HTTPS"

## 📞 需要帮助？

如果仍然遇到问题，请检查：
1. 仓库是否为公开仓库
2. GitHub Pages功能是否已启用
3. 文件是否已正确提交到main分支
4. 等待足够时间让部署完成（最多10分钟）

## 🎉 完成！

部署成功后，你的个人网站就可以通过 `https://sgsdag.github.io/myweb1/` 访问了！

