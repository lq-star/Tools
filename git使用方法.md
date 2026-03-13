参考教程：
https://www.bilibili.com/video/BV1Tz421Z7o8/?spm_id_from=333.337.search-card.all.click&vd_source=7fbcfb65789c01248822ee8af8a3a574

https://www.bilibili.com/video/BV1FYaAzgEsk/?spm_id_from=333.337.search-card.all.click&vd_source=7fbcfb65789c01248822ee8af8a3a574

##### 1.关联github用户名，邮箱
```git
git config --global user.name "lq-star"
git config --global user.email "859511872@qq.com"
```

##### 2.在GitHub上创建远程仓库
不选创建README.md，复制参考的URL。

##### 3.本地提交代码
```
# 1. 初始化本地Git仓库（如果还没有）
git init

# 2. 将所有文件添加到暂存区
git add .

# 3. 提交到本地仓库
git commit -m "Initial commit"
```

##### 4.关联远程仓库并推送
```
# 4. 添加远程仓库地址（使用从GitHub复制的URL）
git remote add origin https://github.com/你的用户名/仓库名.git

# 5. 将本地分支重命名为main（如果默认是master）
git branch -M main

# 6. 推送到远程仓库（-u 建立追踪关系，以后可直接用 git push）
git push -u origin main
```

##### 注意1：
如果创建仓库时不小心初始化了README或者远程仓库有改动，要先拉取合并再推送
```
# 先拉取远程内容并合并
git pull origin main --allow-unrelated-histories

# 解决可能出现的冲突（如果有）
# 编辑冲突文件后保存，然后：
git add .
git commit -m "Merge remote changes"

# 再推送
git push -u origin main
```

##### 注意2：
如果经常断连，设置 HTTP 代理（在windows上直接推送到github，有用！windows连接wsl的Ubuntu再推送GitHub，没用！因为vpn在Windows上Ubuntu的7897端口没有vpn监听）

```
git config --global http.https://github.com.proxy http://127.0.0.1:7897 
git config --global https.https://github.com.proxy http://127.0.0.1:7897
```

当要访问http.https://github.com网站的时候，就去本机 http://127.0.0.1 找7897端口，这个端口有VPN在监听，知道http.https://github.com访问了就去外网找资源并返回。

当 Git 要访问 **https://github.com** 网站的时候，它不会再直连公网，而是把数据包交给本机的 **127.0.0.1** 的 **7897** 端口。因为这个端口有 VPN（Clash）在一直监听，Clash 接到 Git 的数据包后，会通过它的翻墙节点去外网完成数据交换，最后再把结果返回给本机的 Git。
