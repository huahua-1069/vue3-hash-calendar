# vue3-hash-calendar npm 发布说明

本文档用于发布当前修复版组件，并记录本次 `E403` 问题的原因、处理方法、发布验证方式和后续版本升级流程。

## 1. 当前发布信息

| 项目 | 当前值 |
| --- | --- |
| npm 包名 | `@a_shuai456/vue3-hash-calendar` |
| 待发布版本 | `1.1.4` |
| npm 账号 | `a_shuai456` |
| npm 仓库 | `https://registry.npmjs.org/` |
| GitHub 仓库 | `https://github.com/huahua-1069/vue3-hash-calendar` |
| 包访问级别 | public |

本版本修复了快速切换年月时的无效日期问题。例如，从 10 月 30 日切换到没有 30 日的 2 月时，组件会自动选择 2 月的最后一天，并同步标题、日历选中状态和最终确认值。

## 2. 本次 `npm publish` 失败原因

执行：

```powershell
npm publish --access public
```

返回：

```text
npm error code E403
npm error 403 Forbidden
Two-factor authentication or granular access token with bypass 2fa enabled is required to publish packages.
```

检查结果：

```powershell
npm whoami
# a_shuai456

npm profile get --json
# 当前 tfa 为 false
```

这说明：

- npm 登录有效，账号不是未登录状态；
- 包名和 public 配置没有问题；
- 失败的直接原因是 npm 账号尚未启用双重验证（2FA）；
- 当前包在 npm 上仍不存在，本次失败没有占用 `1.1.4` 版本。

npm 现在要求创建和发布包时必须满足以下条件之一：

1. npm 账号启用 2FA，并在发布时完成交互式验证；
2. 使用启用了 `Bypass two-factor authentication` 的细粒度访问令牌。

对于本项目的手工发布，推荐使用第一种方式。它更安全，也不会依赖即将调整的令牌直接发布方式。

## 3. 推荐处理方式：为 npm 账号启用 2FA

### 3.1 在 npm 网站启用

1. 登录 [npm 官网](https://www.npmjs.com/)。
2. 点击右上角头像，进入 `Account`。
3. 找到 `Two-Factor Authentication`，点击 `Enable 2FA`。
4. 按页面提示配置 Windows Hello、安全密钥或 npm 当前支持的验证方式。
5. 妥善保存恢复码，不要把恢复码提交到 Git 仓库。
6. 建议同时在 npm 账户中关联 GitHub，便于账号恢复。

也可以从命令行发起配置：

```powershell
npm profile enable-2fa auth-and-writes
```

推荐选择 `auth-and-writes`，使登录、发布和其他写操作都受到二次验证保护。

### 3.2 确认登录与 2FA 状态

```powershell
npm whoami
npm profile get --json
npm config get registry
```

预期结果：

- `npm whoami` 输出 `a_shuai456`；
- profile 中的 2FA 状态不再为 `false`；
- registry 为 `https://registry.npmjs.org/`。

如果登录失效，重新登录：

```powershell
npm login
```

## 4. 正式发布前检查

在项目根目录执行：

```powershell
cd "D:\LC\移动端日期选择组件\vue3-hash-calendar"
```

### 4.1 检查 `package.json`

关键配置应保持为：

```json
{
  "name": "@a_shuai456/vue3-hash-calendar",
  "version": "1.1.4",
  "main": "lib/vue3-hash-calendar.js",
  "module": "es/index.js",
  "style": "es/index.css",
  "typings": "lib/index.d.ts",
  "files": ["lib", "es"],
  "publishConfig": {
    "access": "public",
    "registry": "https://registry.npmjs.org/"
  }
}
```

注意：`style` 应指向 `es/index.css`。当前构建生成的 `lib/index.css` 是空文件，不能把它作为组件样式入口。

本次发布预演还提示 `repository.url` 会被 npm 自动规范化。建议发布前直接改成标准 Git URL，避免每次发布出现警告：

```json
"repository": {
  "type": "git",
  "url": "git+https://github.com/huahua-1069/vue3-hash-calendar.git"
}
```

也可以执行 `npm pkg fix` 让 npm 自动修正，但执行后仍应通过 `git diff` 检查具体修改内容。

### 4.2 更新 README

发布前应把 README 中仍指向原包的内容更新为当前包：

- npm 徽章地址改为 `@a_shuai456/vue3-hash-calendar`；
- 安装命令改为当前 scoped 包名，或补充 npm alias 安装方式；
- 仓库、问题反馈和更新日志链接改为当前 fork；
- 保留原项目许可证和原作者说明，明确这是基于 MIT 项目的修复版本。

README 会随 npm 包一起展示。如果不更新，用户会看到原包的安装命令，容易安装错包。

### 4.3 测试和构建

```powershell
yarn test --runInBand
yarn build
```

已知本次修复应重点验证：

1. 先选择 2026-10-30 10:11；
2. 打开快速年月切换，选择 2026 年 2 月；
3. 标题、日历高亮和确认值都应变为 2026-02-28 10:11；
4. 闰年相同场景应落在 2 月 29 日。

### 4.4 预览发布内容

```powershell
npm publish --dry-run --access public
```

或生成本地压缩包检查：

```powershell
npm pack
```

重点确认发布内容包括：

- `lib/vue3-hash-calendar.js`；
- `lib/index.d.ts`；
- `es/index.js`；
- `es/index.css`；
- `README.md`；
- `LICENSE`。

本地生成的 `*.tgz` 只用于检查，不需要提交到 Git。检查完可以删除，或在 `.gitignore` 中加入 `*.tgz`。

### 4.5 提交发布配置

当前 `package.json` 的包名、版本和发布配置属于正式发布内容，建议先提交再发布，保证 npm 包能与 Git 提交对应：

```powershell
git status
git add package.json README.md docs/npm-publish.md
git commit -m "chore: prepare npm release 1.1.4"
git push
```

如果 README 尚未修改，不要直接执行上面的 `git add README.md`。

## 5. 正式发布

完成 2FA 和发布前检查后执行：

```powershell
npm publish --access public
```

npm 可能打开浏览器或调用 Windows Hello/安全密钥完成二次验证，按提示确认即可。

如果当前验证方式提供一次性验证码，也可以显式传入：

```powershell
npm publish --access public --otp=一次性验证码
```

不要把验证码写入脚本、README、Git 提交或聊天记录。

发布成功时通常会看到：

```text
+ @a_shuai456/vue3-hash-calendar@1.1.4
```

## 6. 发布后验证

### 6.1 查询 npm 信息

```powershell
npm view @a_shuai456/vue3-hash-calendar version
npm view @a_shuai456/vue3-hash-calendar dist-tags
npm view @a_shuai456/vue3-hash-calendar files
```

预期最新版本为 `1.1.4`，`latest` 指向 `1.1.4`。

也可以打开 npm 页面：

`https://www.npmjs.com/package/@a_shuai456/vue3-hash-calendar`

### 6.2 在空项目中安装验证

直接使用 scoped 包名：

```powershell
pnpm add @a_shuai456/vue3-hash-calendar@1.1.4 --save-exact
```

对应的代码需要使用 scoped 路径：

```ts
import VueHashCalendar from '@a_shuai456/vue3-hash-calendar';
import '@a_shuai456/vue3-hash-calendar/es/index.css';
```

### 6.3 保持原页面代码不变的安装方式

如果已有项目大量使用下面的旧导入路径：

```ts
import VueHashCalendar from 'vue3-hash-calendar';
import 'vue3-hash-calendar/es/index.css';
```

可以使用 npm alias，让依赖名称仍然叫 `vue3-hash-calendar`，实际下载当前修复包：

```powershell
pnpm add "vue3-hash-calendar@npm:@a_shuai456/vue3-hash-calendar@1.1.4" --save-exact
```

使用 npm 时：

```powershell
npm install "vue3-hash-calendar@npm:@a_shuai456/vue3-hash-calendar@1.1.4" --save-exact
```

安装完成后，原有页面中的 import、样式路径和组件使用方式都不需要修改。`package.json` 中会记录别名映射。

## 7. 备选方式：细粒度访问令牌

如果以后需要在自动化环境发布，可以在 npm 网站创建 Granular Access Token，并设置：

- 包/Scope 权限限制为本项目；
- 权限为可发布的读写权限；
- 确实需要非交互发布时才启用 `Bypass two-factor authentication`；
- 设置尽可能短的有效期；
- 令牌只保存在安全的环境变量或 CI Secret 中。

不建议为这次本地手工发布使用令牌。npm 已宣布逐步收紧绕过 2FA 令牌的直接发布能力；自动发布更适合使用 Trusted Publishing 或 staged publishing。

严禁把 token 写入以下位置：

- `package.json`；
- `.npmrc` 并提交到 Git；
- README 或发布文档；
- 源代码和截图。

如果令牌曾经泄露，应立即在 npm 网站撤销并重新创建。

## 8. 后续版本发布流程

npm 不允许重复发布同一个“包名 + 版本号”。`1.1.4` 成功发布后，再次修改代码必须提升版本号。

常见版本规则：

- 修复问题：`1.1.4` → `1.1.5`，执行 `npm version patch`；
- 向下兼容的新功能：`1.1.4` → `1.2.0`，执行 `npm version minor`；
- 不兼容改动：`1.1.4` → `2.0.0`，执行 `npm version major`。

建议固定流程：

```powershell
git status
npm version patch
yarn test --runInBand
yarn build
npm publish --dry-run --access public
npm publish --access public
git push --follow-tags
```

注意：`npm version` 会修改 `package.json`、创建 Git 提交并打 tag，因此执行前工作区应保持干净。

## 9. 常见错误排查

### `E403`：要求 2FA

执行：

```powershell
npm profile get --json
```

如果 `tfa` 为 `false`，按本文第 3 节启用 2FA。

### `E403`：没有 scope 权限

确认 scope 与登录账号一致：

```powershell
npm whoami
```

当前应为 `a_shuai456`，包名应为 `@a_shuai456/vue3-hash-calendar`。

### `E404`：发布后立即查询不到

npm 页面和 CDN 可能有短暂缓存，等待片刻后再次执行：

```powershell
npm view @a_shuai456/vue3-hash-calendar version
```

### `EPUBLISHCONFLICT` 或版本已存在

已发布的版本号不能覆盖。提升 patch 版本后重新构建和发布：

```powershell
npm version patch
yarn build
npm publish --access public
```

### 发布后没有样式

检查 `package.json`：

```json
"style": "es/index.css"
```

并确认业务项目导入了：

```ts
import 'vue3-hash-calendar/es/index.css';
```

使用 scoped 包名且没有采用 alias 时，导入路径应改为 scoped 包路径。

## 10. 官方参考资料

- [创建和发布 scoped 公共包](https://docs.npmjs.com/creating-and-publishing-scoped-public-packages/)
- [配置双重验证](https://docs.npmjs.com/configuring-two-factor-authentication/)
- [发布包的 2FA 要求](https://docs.npmjs.com/requiring-2fa-for-package-publishing-and-settings-modification/)
- [创建和查看访问令牌](https://docs.npmjs.com/creating-and-viewing-access-tokens/)
- [npm publish 命令](https://docs.npmjs.com/cli/v12/commands/npm-publish/)
- [npm package alias 说明](https://docs.npmjs.com/cli/using-npm/package-spec/#aliases)
