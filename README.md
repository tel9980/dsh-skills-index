# DSH 自建技能索引

本机 DeepSeek Harness（DSH）用到的自建技能，分散在几个仓库里，这里统一列个清单方便查找。

共 **9 个仓库 / 9 个技能**（截至 2026-12-25）。点链接直接进仓库，安装命令可直接复制。**所有公开仓库同时镜像在 AtomGit(GitCode)**，国内访问更快，地址见「AtomGit 镜像」一节。

## 一览

| 技能 | 用途 | 仓库 | 可见性 | 语言 |
|---|---|---|---|---|
| **stock-factpack** | 股票事实包 + 三段式研判 | [dsh-skills](https://github.com/tel9980/dsh-skills) | 私有 | Python |
| **github-to-cloudflare** | 把 GitHub 仓库部署到 Cloudflare | [github-to-cloudflare-skill](https://github.com/tel9980/github-to-cloudflare-skill) | 公开 | Python · MIT |
| **tcm-herb-formula** | 中药/方剂一站式速查 + 配伍检查 | [tcm-herb-formula-skill](https://github.com/tel9980/tcm-herb-formula-skill) | 公开 | Python |
| **fupan-publish** | A股复盘稿成稿与发布流水线 | [fupan-publish-skill](https://github.com/tel9980/fupan-publish-skill) | 公开 | Python |
| **ima-upload** | 把本机文件/目录/网页传到 ima 知识库 | [ima-upload-skill](https://github.com/tel9980/ima-upload-skill) | 公开 | Python |
| **xiaohongshu-viral-notes** | 小红书爆款笔记：写稿/合规体检/数据复盘 | [xiaohongshu-viral-notes-skill](https://github.com/tel9980/xiaohongshu-viral-notes-skill) | 公开 | Python · MIT |
| **github2atomgit** | GitHub 仓库镜像同步到 AtomGit(GitCode) | [github2atomgit-skill](https://github.com/tel9980/github2atomgit-skill) | 公开 | Python |
| **cloud-drive-bridge** | 在聊天框里操作 115 / 天翼云盘文件 | [cloud-drive-bridge-skill](https://github.com/tel9980/cloud-drive-bridge-skill) | 公开 | Python + Node |
| **xiaobai-write** | 小白写小说总入口：找题材/拆书/开书/写章/审稿/去AI味/存网盘（已内含 oh-story 14 个 skill） | [xiaobai-write-skill](https://github.com/tel9980/xiaobai-write-skill) | 公开 | Markdown + JS · MIT |

## AtomGit（GitCode）镜像

国内访问 GitHub 慢的话，用下面的镜像地址，内容完全一致（含 git 历史）：

| 技能 | AtomGit 镜像 |
|---|---|
| github-to-cloudflare | https://gitcode.com/tel9980/github-to-cloudflare-skill |
| tcm-herb-formula | https://gitcode.com/tel9980/tcm-herb-formula-skill |
| fupan-publish | https://gitcode.com/tel9980/fupan-publish-skill |
| ima-upload | https://gitcode.com/tel9980/ima-upload-skill |
| xiaohongshu-viral-notes | https://gitcode.com/tel9980/xiaohongshu-viral-notes-skill |
| github2atomgit | https://gitcode.com/tel9980/github2atomgit-skill |
| cloud-drive-bridge | https://gitcode.com/tel9980/cloud-drive-bridge-skill |
| xiaobai-write | https://gitcode.com/tel9980/xiaobai-write-skill |
| dsh-skills-index（本索引） | https://gitcode.com/tel9980/dsh-skills-index |

> stock-factpack 在私有仓库，未镜像。
> 镜像更新：让 DSH 说一句「更新 AtomGit 上的 XX 镜像」，或跑
> `python3 ~/.dsh/skills/github2atomgit/scripts/g2a.py update XX`。

## 1. stock-factpack · 股票事实包

**仓库**：<https://github.com/tel9980/dsh-skills>（私有 monorepo，技能在 `skills/stock-factpack/`）

微信里发一个 6 位股票代码，DSH 跑 `factpack.py` 取事实包，按「处在什么阶段 / 下一个节点 / 什么情况算看错」三段回答。不给买卖建议、不预测点位。

```bash
git clone https://github.com/tel9980/dsh-skills.git && cd dsh-skills && ./install.sh
# 或单跑：python3 skills/stock-factpack/scripts/factpack.py 300026
```

数据来自自建只读管线（signal-data + 标签/排雷集）。仓库里还带 `AGENTS.md` 全局指令与 `ops/` 备份脚本。

## 2. github-to-cloudflare · 部署到 Cloudflare

**仓库**：<https://github.com/tel9980/github-to-cloudflare-skill>（公开，MIT，派生自 `hxx0611/github-to-cloudflare`）

给一个 GitHub URL 或本地路径，自动判型（Pages / Workers+Assets / Actions / 直传）→ 选通道 → 部署 → 验证 → 记账。含框架对照表与 2026 踩坑清单。

```bash
git clone https://github.com/tel9980/github-to-cloudflare-skill.git ~/.dsh/skills/github-to-cloudflare
```

## 3. tcm-herb-formula · 中药与方剂速查

**仓库**：<https://github.com/tel9980/tcm-herb-formula-skill>（公开）

查单味药性味归经/用量/禁忌/妊娠、按功效反查药、查经典名方君臣佐使与方解、解析处方、十八反十九畏配伍检查，并检索《精选千家妙方》1072 首当代验方。数据来自本草典（CC BY-SA 4.0）、TCM-Prescription-Analyzer（MIT）与《精选千家妙方》，脚本零依赖。**仅作文献检索，不辨证开方。**

```bash
git clone https://github.com/tel9980/tcm-herb-formula-skill.git ~/.dsh/skills/tcm-herb-formula
# 统一入口：python3 ~/.dsh/skills/tcm-herb-formula/scripts/tcm.py --help
```

## 4. fupan-publish · 复盘稿成稿与发布

**仓库**：<https://github.com/tel9980/fupan-publish-skill>（公开）

主力平台是今日头条微头条：收料 → 定题 → 写稿 → 标点/硬检查 → 微头条版 + 一键复制粘贴页 → 纯文字长文 → 台账登记。半角标点自动转全角、内容硬检查五组、≤400 字微头条导出。

```bash
git clone https://github.com/tel9980/fupan-publish-skill.git ~/.dsh/skills/fupan-publish
# 体检+导出：python3 ~/.dsh/skills/fupan-publish/scripts/preflight.py <稿件.md> --fix-punct --export
```

## 5. ima-upload · 传文件到腾讯 ima 知识库

**仓库**：<https://github.com/tel9980/ima-upload-skill>（公开）

把本机文件/目录/网页上传或同步到腾讯 ima 知识库。零第三方依赖，**复用本机已扫码绑定的 ima 凭证**（无需再拿 key）。支持增量同步、重名自动避让、网页导入、列库/列目录。腾讯无开放删除接口，传错需去 ima 客户端手动删。

```bash
git clone https://github.com/tel9980/ima-upload-skill.git ~/.dsh/skills/ima-upload
# 列库：python3 ~/.dsh/skills/ima-upload/scripts/ima.py kbs
# 传文件：python3 ~/.dsh/skills/ima-upload/scripts/ima.py upload 文件.md --kb 库名
```

> 只读的正文查询用左侧 ima 面板的 `ima_*` 工具；本技能负责写入与批量管理。

## 6. xiaohongshu-viral-notes · 小红书爆款笔记

**仓库**：<https://github.com/tel9980/xiaohongshu-viral-notes-skill>（公开，MIT）

从 Brief → 选题 → 写稿 → 合规体检 → 数据复盘一条龙。零依赖脚本查字数/标签/违禁词、诊断低于基线的笔记（含收藏率/评论率）。不出封面图、不自动发布、不抓热榜（素材由用户提供）。

```bash
git clone https://github.com/tel9980/xiaohongshu-viral-notes-skill.git ~/.dsh/skills/xiaohongshu-viral-notes
# 体检：python3 ~/.dsh/skills/xiaohongshu-viral-notes/scripts/check_note.py --file 笔记.md --niche 职场
# 复盘：python3 ~/.dsh/skills/xiaohongshu-viral-notes/scripts/analyze_performance.py --csv data.csv
```

> 注：旧的 gitcode 仓 `tel9980/xiaohongshu-viral-notes` 停在 v1.1.0，别用；v1.2.0 的镜像是 `tel9980/xiaohongshu-viral-notes-skill`，见上文「AtomGit 镜像」。

---

## 7. github2atomgit · GitHub 仓库镜像到 AtomGit

**仓库**：<https://github.com/tel9980/github2atomgit-skill>（公开）

把 GitHub 仓库连代码带 git 历史，完整镜像到 AtomGit(GitCode)。自动建仓、保留分支/tag/历史、支持增量更新；零第三方依赖，复用本机已有的 GitHub 凭证与 AtomGit token（自动从父进程环境读取，不用手动配 key）。只做 git 仓库镜像，不搬 issue/PR/Wiki。

```bash
git clone https://github.com/tel9980/github2atomgit-skill.git ~/.dsh/skills/github2atomgit
G2A=~/.dsh/skills/github2atomgit/scripts/g2a.py
python3 $G2A check                          # 体检两侧凭证
python3 $G2A sync tel9980/dsh-skills-index  # 首次镜像（不存在自动建仓）
python3 $G2A update dsh-skills-index        # 增量更新
python3 $G2A list                           # 看同步状态
```

> 关键坑：GitCode 开着本机 http 代理会报 `HTTP Basic: Access denied`，脚本推送时自动关代理。

---

## 8. cloud-drive-bridge · 在聊天框里操作网盘文件

**仓库**：<https://github.com/tel9980/cloud-drive-bridge-skill>（公开）

让 DSH 助手在对话里列目录、读文档、搜索、上传、写回网盘文件。支持 **115 网盘**、**天翼云盘**，另带一个内置 `demo` 演示盘可零凭证试用。采用本地 HTTP 桥接：Cookie 只留在你自己电脑的服务里，不进模型、不进对话。提供 6 个工具：`cloud_drive_status` / `list` / `read` / `search` / `upload` / `write`。

```bash
git clone https://github.com/tel9980/cloud-drive-bridge-skill.git ~/.dsh/skills/cloud-drive-bridge
cd ~/.dsh/skills/cloud-drive-bridge
bash scripts/install_deps.sh              # 装 py115 + oss2 到 scripts/vendor（demo 可跳过）
cp config.example.json config.json        # 填 Cookie；demo 留默认即可
python3 scripts/bridge_server.py          # 起服务，保持开着
# 再在 DSH 里安装 bundle：plugin_manager({action:'install_bundle', target:'~/.dsh/skills/cloud-drive-bridge'})
# 并把 cordis.patch.yml 的 customSkillDirs 改成实际绝对路径
```

> 依赖不进 git：由 `scripts/install_deps.sh` 现场生成 `scripts/vendor/`，含 py115 的 Python 3.11 兼容补丁。插件对非 2xx 会在 catch 路径丢必填字段，故桥接服务一律返回 HTTP 200、错误放 JSON 的 `error`。详见仓库 `docs/DETAIL.md`。

---

## 9. xiaobai-write · 小白写小说总入口

**仓库**：<https://github.com/tel9980/xiaobai-write-skill>（公开，MIT）

给写作小白的一句话入口：说「帮我写一本小说」「最近什么题材火」「这段太 AI 了」就行，它先问最多 3 件事（长短篇 / 平台 / 稿子放哪），再在后台调度 14 个写作技能、热点调研和网盘工具，全程只用免费件。回复里不出现脚本名、字段名和技术术语。

仓库里已经打包了 15 个 skill：总入口 `xiaobai-write` + [oh-story](https://github.com/zenstory-ai/oh-story) v0.14.0 的 14 个 skill（MIT，许可证见 `LICENSE-oh-story`）。本地在 oh-story 上加了「审核校正（先审后校，改完复检）」：短篇交付前、长篇单章落稿与改稿后都先过一遍事实/算术/一致性/AI 腔自查再复检。

```bash
git clone https://github.com/tel9980/xiaobai-write-skill.git ~/.agents/xiaobai-write-skill
bash ~/.agents/xiaobai-write-skill/install.sh    # 把 skills/ 下 15 个目录软链到 ~/.agents/skills/
```

还要单独装的两件（可选，不装也能用主线）：`last30days`、[cloud-drive-bridge](https://github.com/tel9980/cloud-drive-bridge-skill)。DSH 里没有 oh-story 的 hooks 和 7 个分工助手，「先大纲后正文」等流程由本技能自己守。

---

## 通用安装说明

DSH 技能目录是 `~/.dsh/skills/<技能名>/`，把仓库 clone 到对应目录即可，装完**不用重启 DSH**，下次对话自动出现在技能目录。

- stock-factpack 在私有 monorepo 里，用仓库自带的 `install.sh`（会同时装全局指令与技能）。
- 其余八个是独立仓库，clone 到 `~/.dsh/skills/` 或 `~/.agents/skills/` 下对应名字即可（DSH 两个目录都扫）。
- xiaobai-write 仓库自带 `install.sh`，一次把 15 个 skill 软链到位，装法见第 9 节。
- 大部分脚本是 **Python 3 + 标准库，零第三方依赖**；xiaobai-write 里打包的 oh-story 技能带 Node 脚本（需 Node，建议 18+）。
- cloud-drive-bridge 是 Python + Node 混合：Python 桥接服务的 py115/oss2 依赖由 `install_deps.sh` 现场装到 vendor，不预置在 git 里；Node 部分是原生 DSH bundle。

## 维护

- 新增技能：在对应仓库开发 → 推到 GitHub → 回到本索引加一行。
- 更新索引：改完本 README 先 push，再跑 `python3 ~/.dsh/skills/github2atomgit/scripts/g2a.py update dsh-skills-index`（或让 DSH 说「更新 AtomGit 上的 dsh-skills-index 镜像」）把镜像同步过去。
- 本索引只放链接和说明，不放技能正文。

## 免责

各技能的数据边界与安全规则写在各自 `SKILL.md` 里。金融类只陈述公开数据、不构成投资建议；中药类只作文献检索、不辨证开方、不给用药剂量。
