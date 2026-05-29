## 1. 帮助文档(help)
```shel
git < help | -h | --help > <command>
```
## 2. 配置操作(config)
### 2.1. 查看配置
```shell
# --local  局部
# --global 全局
# --show-origin 查看配置来源 
# --list   列表全部
git config [ --local ]  [ --show-origin ] <[ --list ] | key> 
git config < --global > [ --show-origin ] <[ --list ] | key> 
```
### 2.2. 设置、删除配置
```shell
# --local  局部
# --global 全局
git config [ --local ] <key> <val>
git config < --global > <key> <val>

# --unset 删除配置
git config [ --local ] [ --unset ] <key>
git config < --global > [ --unset ] <key>

```
### 2.3. 常用配置
```shell
# 提交用户名和邮箱
git config --global user.name "olencer"
git config --global user.email "olencer.dev@gmail.com"

# 初始化分支名
git config --global init.defaultBranch "main"

# 默认编辑器
git config --global core.editor "code -w"

# 推送设置
git config --global push.default "simple"

# 设置代理
git config --global http.proxy "http://127.0.0.1:10809"

# 取别名
git config --global alias.loga "log --oneline --graph --all"

```
## 3. 提交信息
```txt
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```
1. **fix:** 类型为 `fix` 的提交表示在代码库中修复了一个 bug（ `PATCH` 相对应）。
2. **feat:** 类型为 `feat` 的提交表示在代码库中新增了一个功能（`MINOR` 相对应）。
3. 除 `fix:` 和 `feat:` 之外，也可以使用其它提交类型 ，例如基于Angular 约定中推荐的 `build:`、`chore:`、 `ci:`、`docs:`、`style:`、`refactor:`、`perf:`、`test:`，等等。
    - build: 用于修改项目构建系统，例如修改依赖库、外部接口或者升级 Node 版本等；
    - chore: 用于对非业务性代码进行修改，例如修改构建流程或者工具配置等；
    - ci: 用于修改持续集成流程，例如修改 Travis、Jenkins 等工作流配置；
    - docs: 用于修改文档，例如修改 README 文件、API 文档等；
    - style: 用于修改代码的样式，例如调整缩进、空格、空行等；
    - refactor: 用于重构代码，例如修改代码结构、变量名、函数名等但不修改功能逻辑；
    - perf: 用于优化性能，例如提升代码的性能、减少内存占用等；
    - test: 用于修改测试用例，例如添加、删除、修改代码的测试用例等。
4. **BREAKING CHANGE:** 在脚注中包含 `BREAKING CHANGE:` 或 <类型>(范围) 后面有一个 `!` 的提交，表示引入了破坏性 API 变更（`MAJOR` 相对应）。 破坏性变更可以是任意 _类型_ 提交的一部分。
5. 脚注中除了 `BREAKING CHANGE: <description>` ，可以 `close` 一些issue
## 4. 基础操作
### 4.1. 初始化存储库(init)
```shell
git init [folder_name]
```
### 4.2. 查看当前分支文件状态(status)
```shell
git status
```
### 4.3. 文件添加至索引(add)
```shell
git add <file_name>
```
### 4.4. 从索引中删除(rm)
```shell
git rm --cached <file_name>
```
### 4.5. 文件添加至对象数据库(commit)
```shell
# 打开默认编辑器，输入提交信息
# -a 合并添加索引操作
# -m 直接提交，附提交信息
git commit [ -a ]
git commit [ -a ] < -m | --message > <message_string>
```
### 4.6. 添加标签(tag)
```shell
git tag <tag_name> [HEAD]
git tag <tag_name> <commit_id | REF>
```
### 4.7. 查找文件(grep)
```shell
# 匹配表达式出现的文件
# -i 忽略大小写
# -n 显示行号
# -l 只显示名字
git grep [ -i | --ingore-case ] [ -n | --line-number ] 
		[ -l | --name-only ] <regex>
```
## 5. 分支操作
### 5.1. 列出所有分支(branch)
```shell
# 只有名字
# -v  增加提交id和提交信息
# -vv 增加提交id、提交信息和远程跟踪分支
# -a  所有分支，包括上游、跟踪分支，没有提交信息
git branch [ -a | --all ] [ -v | --verbose ]
git branch [ -a | --all ] [ -vv ]
```
### 5.2. 创建、切换分支(branch, switch)
```shell
# 创建分支
git branch <branch_name>
```
```shell
# 切换分支
# -c 创建并切换分支
git switch [ -c | --create ] <branch_name>
```
### 5.3. 合并分支(merge)
```shell
# fast-forward分支不需要提交信息，打开默认编辑器
# -m 直接合并，附提交信息
git merge <branch_name>
git merge <branch_name> < -m | --message > <message_string>
```
### 5.4. 复制提交(cherry-pick)
```shell
git cherry-pick <commit_id>
```
### 5.5. 变基合并(rebase)
```shell
git rebase <branch_name>
```
### 5.6. 伪提交(stash)
```shell
# 暂存
git stash

# 取回
git stash pop --index
```
### 5.7. 删除、撤销删除分支(branch)
```shell
# 删除分支，输出该分支最后一个提交id<base_commit_id>
# -D 强制删除未合并分支
git branch < -d | --delete > <branch_name>
git branch -D <branch_name>

# 撤销删除分支
git branch <branch_name> <base_commit_id>
```
## 6. 历史操作
### 6.1. 特定的提交记录(log)
```shell
# -p 显示差异
# --abbrev-commit 简化提交id
# --pretty=oneline 格式化信息，去除作者日期
# --oneline <=> --abbrev-commit --pretty=onelin
# --word-diff 只显示单词差异
# --all 显示所有分支
# --graph 显示图
# --grep 只显示提交信息存在指定字符的提交
# -S 只显示增加或删除指定字符的提交
# -G 只显示增加、删除或保护指定表达式的提交
# q退出
git log [ -p | --patch ] [ --abbrev-commit ] [ --pretty=oneline ] 
		[ --word-diff ] [ --all ] [ --graph ] [--grep <pattern>] 
		[ -S <pattern> | -G <regex> ]
git log [ -p | --patch ] [ --oneline | --abbrev-commit --pretty=oneline ] 
		[ --word-diff ] [ --all ] [ --graph ] [--grep <pattern>] 
		[ -S <pattern> | -G <regex> ]
```
### 6.2. 引用日志(reflog)
```shell
git reflog
```
### 6.3. 单文件变更记录(blame)
```shell
# -s 抑制作者名和时间戳
# q退出
git blame [ -s ] [ HEAD ] <file_name>
git blame [ -s ] <commit_id | REF> <file_name>
```
### 6.4. 文件间差异(diff)

```shell
# 文件与索引的差异
# --word-diff 只显示单词差异
# --cached    显示索引与对象数据库的差异
# q退出
git diff [ --word-diff ] [ --cached ] <file_name>

# 分支差异
# --word-diff 只显示单词差异
git diff [ --word-diff ] <dest_branch> <sour_branch>

# 提交差异
# --word-diff 只显示单词差异
git diff [ --word-diff ] <dest_commit_id | dest_REF> <sour_commit_id | sour_REF>
```
## 7. 撤销操作
### 7.1. 恢复文件(restore)
```shell
# 从索引中恢复到工作目录
# --staged 从对象数据库中恢复到索引
git restore [ --staged ] <file_name>
```
### 7.2. 删除文件(rm)
```shell
# 从工作目录和索引删除文件
git rm <file_name>
```
### 7.3. 修改最后提交信息(commit)
```shell
git commit --amend < -m | --message > <message_string>
```
### 7.4. 修改分支名(branch)
```shell
git branch < -m | --move > [old_branch_name] <new_branch_name>
```
### 7.5. 修改提交
#### 7.5.1. 提交引用
- `HEAD`：最后提交
- `HEAD~n`：最后提交的第 `n` 个父提交
- `HEAD^1`: 最后提交为合并提交，其第 `1` 个父提交
- `HEAD^2`: 最后提交为合并提交，其第 `2` 个父提交
#### 7.5.2. 删除提交(reset)
```shell
# B reset to A
# --soft 变更B从对象数据库移回索引，索引复制到工作目录
# --mix 先和--soft相同，再将A从对象数据库复制到索引
# --hard 先和--mix相同，再将A从索引复制到工作目录
git reset [ --mixed ] <commit_id | REF>
git reset < --soft | --hard > <commit_id | REF>
```
#### 7.5.3. 反提交(revert)
```shell
# 计算反提交
git revert <commit_id | REF>
```
## 8. 协作操作

### 8.1. 克隆远程存储库(clone)
```shell
git clone <url> [folder_name]
```
### 8.2. 添加、查看远程库(remote)
```shell
# 添加远程库
git remote add [ origin ] <url>
git remote add <remote_name> <url>

# 查看远程库标签名
# -v 查看远程库详细版
git remove [ -v | --verbose ]
```
### 8.3. 推送至远程库(push)
```shell
# 2.6.3. 推送至远程库
# --tags 标签名
git push [ --tags ] [ origin ]
git push [ --tags ] <remote_name>

# 分支推送至远程库
git push < -u | --set-upstream > <remote_name> <branch_name>

# 删除远程分支
git push < -d | --delete > <remote_name> <branch_name>
```
### 8.4. 拉取远程库(fetch, pull)
```shell
# 2.6.4. 本地分支不改变，仅改变追踪分支
# -p 远程分支不存在，删除跟踪分支
# --tags 标签名
git fetch [ -p | --prune ] [ --tags ]  [ origin ]
git fetch [ -p | --prune ] [ --tags ]  <remote_name> <branch_name>

# 本地、追踪分支改变
# --tags 标签名
git pull [ --tags ] [ origin ]
git pull [ --tags ] <remote_name> 
		[remote_branch_name [:local_branch_name]]

# git pull 等价
git fetch [ --tags ]
git merge [FETCH_HEAD]
```
## 9. 检出操作
### 9.1. 检出提交(checkout)
``` shell
# 分离HEAD状态，一旦切换其他分支丢失，或git switch -
# 保存，新建分支
git checkout <commit_id | REF>
```
### 9.2. 二分搜索提交(bisect)
```shell
# 寻找第一个坏分支
# 开始后，过程中只能git status
git bisect start
git bisect bad [HEAD]
git bisect good <commit_id | REF>

# git checkout中间分支，编辑器查看文件正确性
git bisect <bad | good>

# 结束bisect会话
git bisect reset
```
