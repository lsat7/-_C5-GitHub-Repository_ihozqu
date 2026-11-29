# lsa_C6_repo链接

**GitHub 仓库：** https://github.com/lsat7/-_C5-GitHub-Repository_ihozqu

**C6 源码目录：** https://github.com/lsat7/-_C5-GitHub-Repository_ihozqu/tree/main/c6

作者：lsa

## 与 C5 联动

按挑战建议「C6 的源码放在 C5 的 GitHub repo 里」，本项目源码放在 lsa 已有的 C5 仓库 `c6/` 子目录下，没有新建空仓库。仓库根目录 README 末尾增加了 C6 衍生产品入口。

## 源码文件

| 文件 | 作用 |
| --- | --- |
| `c6/index.html` | 页面结构、无障碍标签、分析脚本 |
| `c6/styles.css` | 样式、双栏/单栏响应式布局 |
| `c6/app.js` | AI 调用、提示词、Markdown 渲染、缓存、错误处理 |
| `c6/favicon.svg` | 站点图标 |
| `c6/README.md` | 运行方式、AI 接入方式、安全说明 |

## 提交历史

```
528204a docs(c6): 归档五项交付物、AAR 与演示视频
d33df8d docs(c6): 补充使用说明并与 C5 仓库联动
9363768 feat(c6): 接入 AI 拆解、追问修订与本地缓存
32e2ecb feat(c6): 添加一页纸挑战拆解器页面与响应式样式
```

交付物归档目录：`c6/deliverables/`，含五个必交文件、AAR.md 与 demo.mp4。

## 本地运行

```bash
git clone https://github.com/lsat7/-_C5-GitHub-Repository_ihozqu.git
cd -_C5-GitHub-Repository_ihozqu/c6
python -m http.server 8000
# 打开 http://localhost:8000
```
