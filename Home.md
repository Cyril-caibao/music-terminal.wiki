Welcome to the music-terminal wiki!

# Music-Terminal
一个集成AI终端、歌词可视化渲染、音乐播放器的跨端终端项目，支持 Windows / Linux / Android。

>  内置绘光歌词动画、音域频谱效果
> 自带 AI 终端，支持工具调用辅助
> Android 版本精简终端模块，优先保证音乐播放和歌词渲染流畅

## 功能清单
- 本地音乐导入，自动加载同名 `.lrc` / 双语翻译歌词
- 绘光(Folia)逐行高亮歌词动画，自定义壁纸、透明度、深浅主题
- Mineradio同款音域回响！
<img width="2538" height="1328" alt="698415986-568342d1-2348-4fb6-803e-8d00ab5de129" src="https://github.com/user-attachments/assets/ec9d7539-2281-47b5-9f98-cd4543fff306" />
- 音域频谱可视化面板
- 10段均衡加音效调节
- 打包输出：Windows、Kali Linux、Android APK

## 项目结构
music-terminal
├── web                # 前端页面、绘光渲染、播放器、UI
├── server.py          # 后端服务、代理、插件总线
├── dist               # 打包输出目录（gitignore忽略）
└── README.md


