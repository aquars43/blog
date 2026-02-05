# Mizuki 博客 Vercel 部署指南

## 🚀 快速部署步骤

### 方法一：通过 GitHub 部署（推荐）

#### 1. 将项目上传到 GitHub

如果你还没有将项目上传到 GitHub：

```bash
# 初始化 Git 仓库（如果还没有）
git init

# 添加所有文件
git add .

# 提交
git commit -m "Initial commit"

# 在 GitHub 上创建新仓库后，关联远程仓库
git remote add origin https://github.com/你的用户名/你的仓库名.git

# 推送到 GitHub
git push -u origin main
```

#### 2. 注册/登录 Vercel

1. 访问 [https://vercel.com](https://vercel.com)
2. 点击 **Sign Up** 或 **Log In**
3. 选择 **Continue with GitHub**（用 GitHub 账号登录最方便）

#### 3. 导入项目

1. 登录后，点击 **Add New...** → **Project**
2. 在 **Import Git Repository** 页面，找到你的 GitHub 仓库
3. 点击 **Import**

#### 4. 配置项目

Vercel 会自动检测到这是 Astro 项目，配置如下：

- **Framework Preset**: Astro（自动检测）
- **Build Command**: `pnpm build`（已在 vercel.json 中配置）
- **Output Directory**: `dist`（已在 vercel.json 中配置）
- **Install Command**: `pnpm install`（已在 vercel.json 中配置）

**环境变量（可选）**：
如果你需要配置环境变量（如 Umami 统计），点击 **Environment Variables** 添加：
- `UMAMI_API_KEY`: 你的 Umami API 密钥（如果使用）

#### 5. 部署

1. 点击 **Deploy** 按钮
2. 等待 2-5 分钟，Vercel 会自动构建和部署
3. 部署成功后，你会看到一个类似 `https://your-project.vercel.app` 的网址

#### 6. 更新站点配置

部署成功后，你需要更新项目中的站点 URL：

1. 复制 Vercel 给你的域名（例如：`https://mizuki-blog.vercel.app`）
2. 在本地项目中打开 `src/config.ts`
3. 修改 `siteURL` 为你的 Vercel 域名：

```typescript
export const siteConfig: SiteConfig = {
  title: "Mizuki",
  subtitle: "One demo website",
  siteURL: "https://your-project.vercel.app/", // 改成你的 Vercel 域名
  // ... 其他配置
};
```

4. 提交并推送更改：

```bash
git add src/config.ts
git commit -m "Update site URL"
git push
```

5. Vercel 会自动检测到更改并重新部署

---

### 方法二：通过 Vercel CLI 部署

如果你不想使用 GitHub，可以直接通过命令行部署：

#### 1. 安装 Vercel CLI

```bash
npm install -g vercel
```

#### 2. 登录 Vercel

```bash
vercel login
```

#### 3. 部署项目

在项目根目录运行：

```bash
vercel
```

按照提示操作：
- Set up and deploy? **Y**
- Which scope? 选择你的账号
- Link to existing project? **N**
- What's your project's name? 输入项目名称
- In which directory is your code located? **.**
- Want to override the settings? **N**

#### 4. 生产环境部署

```bash
vercel --prod
```

---

## 🌐 绑定自定义域名（可选）

如果你有自己的域名：

1. 在 Vercel 项目页面，点击 **Settings** → **Domains**
2. 输入你的域名（例如：`blog.yourdomain.com`）
3. 按照提示在你的域名服务商处添加 DNS 记录：
   - **类型**: CNAME
   - **名称**: blog（或 @）
   - **值**: cname.vercel-dns.com
4. 等待 DNS 生效（通常几分钟到几小时）

---

## 🔄 自动部署

使用 GitHub 方式部署后，每次你推送代码到 GitHub，Vercel 会自动：
1. 检测到代码更改
2. 自动构建项目
3. 自动部署到生产环境

非常方便！

---

## ⚙️ 环境变量配置

如果你需要配置环境变量：

1. 在 Vercel 项目页面，点击 **Settings** → **Environment Variables**
2. 添加以下变量（根据需要）：

| 变量名 | 说明 | 示例值 |
|--------|------|--------|
| `UMAMI_API_KEY` | Umami 统计 API 密钥 | `api_xxxxxxxx` |
| `BCRYPT_SALT_ROUNDS` | 加密盐轮数 | `12` |

3. 添加后，点击 **Redeploy** 重新部署

---

## 📊 查看部署状态

1. 访问 [https://vercel.com/dashboard](https://vercel.com/dashboard)
2. 点击你的项目
3. 在 **Deployments** 标签页可以看到所有部署记录
4. 点击任意部署可以查看构建日志

---

## 🐛 常见问题

### 1. 构建失败

**原因**：可能是依赖安装失败或构建命令错误

**解决**：
- 检查 Vercel 构建日志
- 确保本地 `pnpm build` 能成功运行
- 检查 `package.json` 中的脚本配置

### 2. 页面 404

**原因**：路由配置问题

**解决**：
- 确保 `astro.config.mjs` 中 `trailingSlash` 设置正确
- 检查 `vercel.json` 配置

### 3. 图片不显示

**原因**：图片路径错误

**解决**：
- 确保图片在 `public` 文件夹中
- 检查 `src/config.ts` 中的图片路径

---

## 🎉 部署完成！

部署成功后，你的博客就可以通过 Vercel 提供的域名访问了！

**优势**：
- ✅ 无限空间和带宽
- ✅ 全球 CDN 加速
- ✅ 自动 HTTPS
- ✅ 自动部署
- ✅ 完全免费

有任何问题，随时问我！
