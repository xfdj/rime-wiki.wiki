# Squirrel 发布手册

1.  如果自上次发布以来有变更，更新 `squirrel/data/squirrel.yaml` 中的版本号。

1.  运行 `package/bump_version` 更新应用版本；将提交和版本标签推送到 GitHub。

    推送版本标签将触发 GitHub Actions 上的发布 CI 构建。

1.  在 [GitHub Releases](https://github.com/rime/squirrel/releases) 页面，编辑 CI 创建的草稿发布，将其作为最新版本发布，然后下载 zip 压缩包。

1.  将下载的文件复制或移动到本地源代码树下的 `squirrel/package/` 目录中。

1.  将私钥文件放入 `squirrel/package/sign/` 目录。

    用于签署自动更新 Squirrel 发布的私钥由 Rime Keyholder 持有。

1.  在 [GitHub Actions](https://github.com/rime/squirrel/actions) 中，找到带有版本标签的发布 CI 工作流运行记录，从构建日志中复制 sha256 校验和，该日志位于“Build Squirrel”步骤的末尾附近。

    例如：

        bash package/make_archive
        adding: Squirrel.pkg (deflated 0%)
        sha256 checksum:
        8f3f3e9aa2e923e88220ea603dcbd3b70c3a88d8177a6c487cfdccc946b25379  Squirrel-0.16.1.zip

1.  运行
    ```shell
    make sign-archive checksum=8f3f3e9aa2e923e88220ea603dcbd3b70c3a88d8177a6c487cfdccc946b25379
    ```
    该脚本生成 `package/*appcast.xml`。

1.  准备更新项目网站。

    假设 GitHub 仓库 `rime/<project>` 克隆到本地目录 `./<project>`；执行
    ```shell
    cp squirrel/package/appcast.xml home/blog/source/release/squirrel/appcast.xml
    cp squirrel/package/testing-appcast.xml home/blog/source/testing/squirrel/appcast.xml

    cat <<EOF > home/blog/source/release/squirrel/index.md
    title: 【鼠须管】更新日志
    comments: false
    $(date '+date: %Y-%m-%d %H:%M:%S')
    ---

    EOF
    cat squirrel/CHANGELOG.md >> home/blog/source/release/squirrel/index.md
    cp home/blog/source/release/squirrel/index.md  home/blog/source/testing/squirrel/index.md
    ```

1.  同时更新以下文件中的最新 Squirrel 版本和下载 URL
    - `home/blog/source/_data/downloads.yaml`
    - `home/blog/source/download/index.md`

1.  使用 Hexo 在本地测试网站：
    ```shell
    npm install -g hexo-cli
    cd home/blog
    npm install
    hexo server
    open http://0.0.0.0:4000/
    ```
    验证更新的链接是否有效。

1.  提交变更，提交信息为 `chore(release): squirrel ${version} :tada:`，并推送到 [`rime/home`](https://github.com/rime/home)。

    这将触发 <https://rime.im> 网站的自动更新。