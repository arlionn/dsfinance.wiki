这几篇 notes 介绍 github 的使用方法。 

> [ChatGPT 提示词](https://chatgpt.com/share/67f5e3a7-86c0-8005-bfd7-802f4451207b)


### 使用 Git Bash 终端自动拉取和提交


```bash
#!/bin/bash

# 拉取最新的 Wiki 仓库内容
git pull origin main

# 提交本地更改
git add .
git commit -m "更新 Wiki 页面"

# 推送到 GitHub
git push origin main

if [ $? -eq 0 ]; then
    echo "Wiki 页面更新成功！"
else
    echo "Wiki 页面更新失败！"
fi
```

![](https://fig-lianxh.oss-cn-shenzhen.aliyuncs.com/20250409110106.png)