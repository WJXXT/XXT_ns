# 安时 · 隐私政策与使用条款网站

本目录是可部署到 GitHub Pages 的静态网站，包含首页、隐私政策、使用条款和统一样式。

## 文件
- `index.html`：网站首页
- `privacy.html`：隐私政策
- `terms.html`：使用条款
- `style.css`：响应式页面样式

## 发布前必须完成的核对

在 `privacy.html` 和 `terms.html` 中搜索 `{{`，替换全部占位符：

- `{{EFFECTIVE_DATE}}`、`{{UPDATED_DATE}}`：政策生效/更新日期。
- `{{DEVELOPER_LEGAL_NAME}}`：开发者或运营者真实主体名称。
- `{{CONTACT_EMAIL}}`：可正常收信的联系邮箱。
- `{{CONTACT_ADDRESS_OR_NOT_PROVIDED}}`：按适用法律确认应提供的联系地址或其他联系信息。
- `{{LOCAL_STORAGE_CONFIRMATION}}`：核实药品资料、照片、计划、服药记录的存储位置；是否使用 iCloud 备份、云同步或服务器。
- `{{THIRD_PARTY_SERVICES}}`：检查 Podfile、Package.resolved、项目源码、SDK 隐私清单和实际网络请求，列出会收集或接收数据的第三方 SDK/服务及用途。若没有，也须核实后再写明“无”。
- `{{RETENTION_AND_DELETION}}`：写明实际保存期限、删除操作和卸载后的数据处理情况。
- `{{GOVERNING_LAW_AND_DISPUTES}}`：根据运营主体所在地、用户所在地及强制性法律确定适用法律和争议解决安排。

**特别重要：**药品名称、剂量和服药记录可能属于敏感健康相关信息。本模板不是法律意见。政策必须与 App 实际数据流程、App Store 隐私问卷、SDK 隐私清单保持一致。不要声称“仅本地存储”“不收集任何数据”“端到端加密”或“卸载即彻底删除”，除非已核实实现确实如此。

## GitHub Pages 部署步骤

### 1. 创建公开仓库
1. 登录 https://github.com
2. 点击右上角 `+` → `New repository`。
3. 仓库名填写 `anshi-legal`。
4. 选择 `Public`，然后创建仓库。

### 2. 上传文件
进入仓库，选择 `Add file` → `Upload files`，上传本目录中的：
`index.html`、`privacy.html`、`terms.html`、`style.css`。
点击 `Commit changes` 保存。

### 3. 开启 GitHub Pages
1. 打开仓库 `Settings` → `Pages`。
2. 在 `Build and deployment` 中，Source 选择 `Deploy from a branch`。
3. Branch 选择 `main`，目录选择 `/ (root)`。
4. 点击 `Save`，等待 Pages 发布完成。

### 4. 获取真实网址
假设你的 GitHub 用户名是 `YOUR-USERNAME`，仓库名是 `anshi-legal`，网址格式为：

- 首页：`https://YOUR-USERNAME.github.io/anshi-legal/`
- 隐私政策：`https://YOUR-USERNAME.github.io/anshi-legal/privacy.html`
- 使用条款：`https://YOUR-USERNAME.github.io/anshi-legal/terms.html`

把 `YOUR-USERNAME` 换成你的真实用户名。以上只是格式示例，不能直接作为 App Store Connect 地址。

### 5. 发布前验证
用 Safari 无登录访问两个页面，确认没有 404、占位符已清除、手机排版正常、联系邮箱有效，且内容与当前 App 真实行为一致。

### 6. 配置 App Store Connect 和 App
- 在 App Store Connect 的 App 信息中填写 Privacy Policy URL。
- 在 App 的“设置 → 关于安时/法律信息”中提供隐私政策和使用条款链接。
- 如使用自定义 EULA，按 Apple 要求配置；若不提供自定义 EULA，Apple 标准 EULA 通常适用。Apple 标准协议：https://www.apple.com/legal/internet-services/itunes/dev/stdeula/

## 更新页面
修改 HTML 后重新上传并 Commit 到 `main`，GitHub Pages 会自动重新部署。政策内容有实质变化时，同步更新页面日期，并在适当情况下告知用户。

## Apple 官方参考
- GitHub Pages：https://docs.github.com/en/pages
- App 隐私信息：https://developer.apple.com/app-store/app-privacy-details/
- Apple 标准 EULA：https://www.apple.com/legal/internet-services/itunes/dev/stdeula/
