# 一、汉化指南，基于 [Larry Li 版汉化指南](https://gitlab.com/larryli/gitlab/wikis/home) 修改
## (以9-0-stable-zh分支为例)

## 源码安装汉化

推荐按照 [gitlab-ce](https://gitlab.com/gitlab-org/gitlab-ce) 源代码中 [doc/install/installation.md](https://gitlab.com/gitlab-org/gitlab-ce/blob/master/doc/install/installation.md) 的内容手工安装 GitLab 中文版本。

相关修改只需要在 **Clone the Source** 步骤中使用 `https://gitlab.com/xhang/gitlab.git` 仓库和当前版本的后缀增加 `-zh` 即可。


另外也可以在 **Install Gems** 步骤中使用 `https://gems.ruby-china.org` 镜像加快 gems 安装。具体步骤如下：

```shell
cd /home/git/gitlab
sudo -u git -H bundle config mirror.https://rubygems.org https://gems.ruby-china.org

# For PostgreSQL (note, the option says "without ... mysql")
sudo -u git -H bundle install --deployment --without development test mysql aws kerberos

# Or if you use MySQL (note, the option says "without ... postgres")
sudo -u git -H bundle install --deployment --without development test postgres aws kerberos
```

对于升级操作也可以按照相应的 update.md 类似处理即可。

## Omnibus 安装汉化

### 1. 使用 marbleqi 制作的[汉化增量补丁包](https://github.com/marbleqi/gitlab-ce-zh)

**注： 使用该汉化补丁包需要重新配置编译资源文件**

```
sudo gitlab-ctl reconfigure
```

---

### 2. 手动导出汉化补丁包汉化

请先使用官方包安装或升级完成，确认当前版本。

```shell
sudo cat /opt/gitlab/embedded/service/gitlab-rails/VERSION
```

并确认当前汉化版本的 VERSION 是否相同。

如果安装版本小于当前汉化版本，请先升级。如果安装版本大于当前汉化版本，请在本项目中提交新的 [issue](https://gitlab.com/xhang/gitlab/issues/new)。

如果版本相同，首先在本地 clone 仓库。

```shell
# GitLab.com 仓库
git clone https://gitlab.com/xhang/gitlab.git
```

然后比较汉化分支和原分支，导出 patch 用的 diff 文件。

```shell
# 9.0.0 版本的汉化补丁
git diff origin/9-0-stable..9-0-stable-zh > ../9-0-zh.diff
```

然后上传 `9-0-zh.diff` 文件到服务器。

```shell
# 停止 gitlab
sudo gitlab-ctl stop
sudo patch -d /opt/gitlab/embedded/service/gitlab-rails -p1 < 9-0-zh.diff
```

确定没有 .rej 文件，重启 GitLab 即可。

```shell
sudo gitlab-ctl start
```

执行重新配置命令

```
sudo gitlab-ctl reconfigure
```

如果汉化中出现问题，请重新安装 GitLab（**注意备份数据**）。

---

# 二、 自定义补丁：

## [1. 只有管理员能删除分支](admin_branch)