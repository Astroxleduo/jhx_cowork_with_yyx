# Git 学习笔记：从零创建项目到多人协作

> 本文整合两部分内容：  
> 1. 从零创建本地项目并连接远程仓库的完整流程；  
> 2. 多人协作流程，包括邀请协作者、分支保护、PR 审查、冲突处理等。

---

## 目录

- [第一部分：从零创建项目并连接远程仓库](#第一部分从零创建项目并连接远程仓库)
  - [一、前置准备](#一前置准备)
  - [二、在远程平台创建空仓库](#二在远程平台创建空仓库)
  - [三、本地初始化并推送](#三本地初始化并推送)
  - [四、之后的日常流程](#四之后的日常流程)
  - [五、另一种场景：远程已有仓库，本地直接克隆](#五另一种场景远程已有仓库本地直接克隆)
  - [六、常见坑排查](#六常见坑排查)
  - [七、单项目流程速查](#七单项目流程速查)
- [第二部分：Git 多人协作完整流程](#第二部分git-多人协作完整流程)
  - [第一步：仓库所有者（Owner）的初始设置](#第一步仓库所有者owner的初始设置)
  - [第二步：协作者的日常工作流（Feature 分支 + PR）](#第二步协作者的日常工作流feature-分支--pr)
  - [第三步：协作中不可避免的冲突处理](#第三步协作中不可避免的冲突处理)
  - [协作者保持分支同步的日常习惯](#协作者保持分支同步的日常习惯)
  - [多人协作流程速查](#多人协作流程速查)

---

# 第一部分：从零创建项目并连接远程仓库

下面以 **GitHub** 为例（Gitee、GitLab 流程几乎一样，只是域名不同）。假设你本地已经有一个项目文件夹，要把它推送到远程仓库。

---

## 一、前置准备

> 以下配置通常只需做一次。

### 1. 安装 Git 并检查版本

```bash
git --version
```

### 2. 配置全局用户名和邮箱

提交记录会用到：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱@example.com"
```

查看配置：

```bash
git config --global --list
```

### 3. 配置 SSH Key（推荐，免密推送）

```bash
# 生成密钥，一路回车即可（或设置密码）
ssh-keygen -t ed25519 -C "你的邮箱@example.com"

# 查看公钥内容
cat ~/.ssh/id_ed25519.pub
```

把输出的公钥内容复制，粘贴到 GitHub：**Settings → SSH and GPG keys → New SSH key**。

测试连接：

```bash
ssh -T git@github.com
# 看到 "Hi 用户名! You've successfully authenticated..." 就成功了
```

> 不想用 SSH 也可以直接用 HTTPS，推送时会让你输入用户名 + Personal Access Token（不是登录密码）。

---

## 二、在远程平台创建空仓库

1. 登录 GitHub，点击右上角 **+ → New repository**
2. 填写仓库名（如 `my-project`）
3. **不要勾选** "Add a README file"、"Add .gitignore"、"Choose a license"（保持空仓库，避免和本地冲突）
4. 点击 **Create repository**
5. 记下仓库地址，例如：
   - SSH：`git@github.com:用户名/my-project.git`
   - HTTPS：`https://github.com/用户名/my-project.git`

---

## 三、本地初始化并推送

进入你的项目文件夹：

```bash
cd /path/to/my-project
```

### 1. 初始化本地仓库

```bash
git init
```

这会生成一个隐藏的 `.git` 目录。默认分支名可能是 `master`，建议统一成 `main`：

```bash
git branch -M main
```

### 2. 创建 `.gitignore`（重要）

在项目根目录新建 `.gitignore`，避免把依赖、密钥、编译产物传上去。以 Node 项目为例：

```gitignore
node_modules/
dist/
.env
.DS_Store
*.log
```

### 3. 添加文件到暂存区

```bash
git add .
```

### 4. 首次提交

```bash
git commit -m "init: 项目初始化"
```

### 5. 关联远程仓库

```bash
git remote add origin git@github.com:用户名/my-project.git
```

查看是否关联成功：

```bash
git remote -v
```

### 6. 推送到远程

```bash
git push -u origin main
```

- `-u`（即 `--set-upstream`）表示把本地 `main` 和远程 `origin/main` 绑定，以后直接 `git push` / `git pull` 即可，不用再写后面那一串。

刷新 GitHub 页面，代码就上去了 🎉

---

## 四、之后的日常流程

```bash
git status                 # 看改了哪些文件
git add .                  # 或 git add 具体文件名
git commit -m "feat: 新功能"  # 提交
git push                   # 推送（已绑定 upstream 后无需写参数）
git pull                   # 拉取远程最新代码
```

---

## 五、另一种场景：远程已有仓库，本地直接克隆

如果仓库是别人建好的、或者你先在网页上建了仓库：

```bash
git clone git@github.com:用户名/my-project.git
cd my-project
# 直接开始改代码、提交、推送即可
```

---

## 六、常见坑排查

| 现象 | 原因 / 解决 |
|---|---|
| `fatal: remote origin already exists` | 已存在 origin，用 `git remote set-url origin 新地址` 修改，或 `git remote remove origin` 后重新 add |
| `rejected ... non-fast-forward` | 远程有本地没有的提交，先 `git pull --rebase origin main` 再 push |
| `Permission denied (publickey)` | SSH key 没配好，检查公钥是否粘贴、用 `ssh -T git@github.com` 测试 |
| 推送要输密码 | 用 HTTPS 时需要用 **Personal Access Token** 代替密码 |
| 分支名不一致（master vs main） | `git branch -M main` 改名，或推送时写 `git push -u origin master:main` |
| 误把 node_modules 提交了 | 先加进 `.gitignore`，再 `git rm -r --cached node_modules` 然后重新提交 |

---

## 七、单项目流程速查

```bash
# 一次性配置
git config --global user.name "名字"
git config --global user.email "邮箱"

# 项目流程
cd my-project
git init
git branch -M main
# 创建 .gitignore
git add .
git commit -m "init: 项目初始化"
git remote add origin git@github.com:用户名/my-project.git
git push -u origin main
```

---

# 第二部分：Git 多人协作完整流程

多人协作的核心在于**角色分工**与**流程约束**：仓库所有者负责“建规矩”（邀请协作者、设置分支保护），协作者则遵循“同步主线 → 切功能分支 → 推送 → 发起 PR → 审查 → 合并”的闭环。下面从零开始，以 GitHub 为例，把这两个角色的操作完整走一遍。

---

## 第一步：仓库所有者（Owner）的初始设置

### 邀请协作者

协作者拥有直接向仓库推送分支的权限，这是最直接的多人协作方式。操作路径：

1. 进入仓库主页，点击 **Settings**（如果看不到，点下拉菜单里的 Settings）。
2. 左侧边栏找到 **Access → Collaborators**。
3. 点击 **Add people**，输入对方的 GitHub 用户名或邮箱，从匹配列表中选择。
4. 点击 **Add NAME to repository** 发送邀请。

对方会收到一封邀请邮件，**必须由对方在邮件或 GitHub 通知（https://github.com/notifications）中点击“Accept invitation”后，权限才会生效**。接受后，对方就拥有了向仓库推送分支、创建 PR 的权限。

> **权限级别提示**：个人仓库的协作者默认拥有 Write 权限（可推送分支、开 PR），但不能修改仓库设置或删除仓库。如果团队用 Organization（组织）管理，则通过 Teams 或 Organization 级别的角色来分配权限，流程略有不同，但协作逻辑一致。

### 设置分支保护（至关重要）

如果没有任何约束，协作者可以直接 `git push` 到 `main`，容易造成混乱。**分支保护的作用是强制所有变更必须经过 PR 和审查**。推荐使用较新的 **Rulesets** 来配置：

1. 进入 **Settings → Rules → Rulesets**，点击 **New ruleset**。
2. 命名（如 `main-protection`），**Target branches** 选 `main`。
3. 开启以下核心规则：
   - **Restrict deletions**：防止 `main` 被删除。
   - **Restrict force pushes**：防止强制推送覆盖历史。
   - **Require a pull request before merging**：禁止直接推送 `main`，必须走 PR。
     - **Required approvals** 设为 `1`（至少 1 人批准）。
     - 建议勾选 **Dismiss stale reviews on new commits**：有新提交时，旧的批准失效，避免“批准后偷偷加代码”。
   - **Require status checks to pass**（如有 CI）：合并前必须通过测试。
4. 点击 **Create** 保存。

设置完成后，任何人对 `main` 的直接推送都会被拒绝，协作者只能通过 PR 合入代码。

---

## 第二步：协作者的日常工作流（Feature 分支 + PR）

这是目前最主流的协作模式。核心原则：**`main` 永远可发布，所有人的改动都走短生命周期的功能分支**。

### 同步主线

开始新工作前，先确保本地的 `main` 是最新的：

```bash
git switch main
git pull origin main
```

### 切出功能分支

```bash
git switch -c feature/简短描述
```

命名建议统一前缀：`feature/`（新功能）、`fix/`（Bug 修复）、`hotfix/`（紧急线上修复）。示例：`feature/user-login`、`fix/payment-timeout`。**分支名不要用中文和空格**，避免工具兼容问题。

### 小步提交

在功能分支上正常开发，提交时遵循“**一个提交只做一件事**”：

```bash
git add <文件>
git commit -m "feat: 添加用户登录接口"
```

### 推送远端（首次建立追踪）

```bash
git push -u origin feature/你的分支名
```

`-u` 会建立追踪关系，之后在这个分支上直接 `git push` 即可。

### 发起 Pull Request

推送后，GitHub 页面通常会出现 **“Compare & pull request”** 按钮；也可以手动进入 **Pull requests → New pull request**，**base 选 `main`，compare 选你的功能分支**。

PR 描述建议写清楚三件事：**为什么改、改了什么、影响范围**。改动范围尽量克制，一个 PR 聚焦一件事，行数控制在几百行以内，更容易快速通过审查。

### 代码审查与迭代

在 PR 页面右侧 **Reviewers** 中请求同事审查。审查者可以逐行评论、提出修改意见。如果有修改，协作者在本地功能分支上继续提交并 `git push`，PR 会自动更新。**分支保护中勾选了“Dismiss stale reviews”的话，新提交后需要重新获得批准**。

### 合并与清理

审查通过、CI 通过后，由有权限的人（审查者或协作者自己，取决于团队约定）点击 **Merge pull request**。合并方式通常有三种：

| 方式 | 效果 | 适用场景 |
|---|---|---|
| **Create a merge commit** | 保留分支历史，产生一个合并提交 | 想保留功能分支的完整轨迹 |
| **Squash and merge** | 把功能分支的多个提交压缩成一个，合入 `main` | 推荐，保持 `main` 历史整洁 |
| **Rebase and merge** | 把功能分支的提交逐个“搬”到 `main` 顶端，无合并提交 | 偏好线性历史，但需注意 rebase 规则 |

合并后，点击 **Delete branch** 删除远程功能分支，保持仓库整洁。

---

## 第三步：协作中不可避免的冲突处理

冲突的本质是：你的功能分支和 `main` 修改了同一文件的同一区域。**减少冲突的最佳方式是频繁同步 `main`，让功能分支“短命”（建议 1–2 天内完成并合入）**。如果 PR 页面提示 “This branch has conflicts that must be resolved”，需要在本地处理。

### 推荐方式：在功能分支上 rebase main

```bash
# 在功能分支上
git fetch origin
git rebase origin/main
```

如果出现冲突，Git 会暂停并标记冲突文件。打开文件，手动保留正确的代码（**理解对方意图再融合，不要粗暴覆盖**）。解决后：

```bash
git add <冲突文件>
git rebase --continue
```

重复以上步骤直到 rebase 完成。然后推送更新后的分支：

```bash
git push --force-with-lease
```

> `--force-with-lease` 比 `--force` 安全，它会检查远程分支是否被别人更新过，避免覆盖他人的提交。**只对功能分支使用强制推送，绝不要对 `main` 这样做**。

如果 rebase 过程混乱想放弃：`git rebase --abort` 可以回到操作前的状态。

---

## 协作者保持分支同步的日常习惯

在功能分支开发期间，建议**每天至少一次**把 `main` 的最新改动同步进来，避免分支拖太久导致冲突爆炸：

```bash
git fetch origin
git rebase origin/main
```

如果 rebase 过程中有未提交的修改，可以先 `git stash`，rebase 完成后再 `git stash pop`。对于**个人功能分支**，`git pull --rebase` 或 `git fetch + git rebase` 是保持历史整洁的推荐组合；而对于**本地 `main` 的更新**，使用普通的 `git pull` 即可。

---

## 多人协作流程速查

```bash
# 1. 同步主线
git switch main && git pull origin main

# 2. 切功能分支
git switch -c feature/简短描述

# 3. 开发与提交
git add <文件>
git commit -m "feat: 描述"

# 4. 推送并建立追踪
git push -u origin feature/简短描述

# 5. 在 GitHub 上发起 PR，请求审查

# 6. （如需同步）rebase main 并解决冲突
git fetch origin && git rebase origin/main
# 解决冲突后：git add <文件> → git rebase --continue
git push --force-with-lease

# 7. 审查通过后，在 GitHub 上 Squash and merge，删除功能分支
```

整个协作体系的基石只有两条：**`main` 受保护、只进 PR**；**功能分支短命、勤同步**。只要这两点守住，多人协作就不会陷入互相覆盖的混乱。如果你用的是 Gitee 或 GitLab，操作入口名称略有不同（如 GitLab 叫 Merge Request），但分支模型和协作逻辑是完全一致的。