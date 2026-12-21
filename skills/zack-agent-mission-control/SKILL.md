---
slug: zack-agent-mission-control
displayName: 数字军团总控台
version: 1.0.1
summary: 一个人带多条 AI 产线时，用零依赖单文件本地控制室，把后台 Agent 拓扑、状态探针、人工审批闸门与作品画廊收进同一张面板；人来服务 Agent，不跟 Agent 抢活。
license: MIT
author: Zack（Zack说AI · CoderFather）
homepage: https://coderfather.com/products/mission-control/
name: zack-agent-mission-control
description: 数字军团总控台（Agent Mission Control）：本地优先的多 Agent 控制室。当用户说「我开了好几个 Agent 管不过来」「哪个后台进程挂了」「AI 写了一堆稿子没人审」「想给 AI 产线加人工签字闸门」「想把多 Agent 工作台搭起来」时使用。帮用户搭起/操作/扩展一个本地控制室：拓扑探针、Review Inbox 人工闸门、成品画廊，以及把同一底座扩展成一个行业的数字军团。
---

# 数字军团总控台（Agent Mission Control）

## 0. 解决什么

当你开始用多个 Agent 分工跑内容、研究、设计或代码，传统的「单个聊天框」会失控：

- **上下文打架**：调研、写稿、视觉、运维全挤在一个窗口，角色串台、规则互相污染。
- **状态黑盒化**：哪个后台进程退了、哪个本地端口不通、哪个定时任务漏跑，全靠手动翻终端。
- **缺少人工签字闸门**：要么全程复制粘贴亲自干到崩溃，要么放任自动发布提心吊胆。
- **经验无法沉淀**：每次人工改稿与纠偏都是一次性消耗，没沉淀成下次可复用的 Skill 规则。

总控台把这些收进一张本地面板：流动泳道拓扑、角色状态探针、Review Inbox 人工闸门、成品画廊。

## 1. 两条原则（先讲清，再动手）

1. **人来服务 Agent**：每个数字员工背后是一个独立 Agent。人不替 Agent 搬砖，而是喂好真实业务数据、把踩过的坑沉淀成 Skill 规则、守住关键节点的签字闸门。
2. **不要让人跟 Agent 抢活**：Agent 能并行的（检索、初稿、规范核对、定时探活、素材整理）全交给后台；人把判断力留给 Agent 触达不到的地方——现场踏勘、面对面谈判、担责签字、商业判断。

## 2. 什么时候用 / 不用

**用**：用户已有 ≥2 个 Agent/脚本在跑，想要一个地方看全局 + 人工把关；或想给自己的行业搭一条「数字员工产线」。

**不用 / 谨慎**：
- 用户只有一个聊天框在干活 → 先别上控制台，先把单线跑顺。
- 用户要的是「全自动无人值守发布」→ 这套刻意保留人工闸门，不满足全自动诉求。
- 用户数据不能落本地 → 本底座是本地优先（127.0.0.1），不上云。

## 3. 三步上手（先跑 Demo）

环境：Python 3.9+（仅标准库，无需 pip install）+ 任意现代浏览器。

```sh
git clone https://github.com/zack6116/agent-mission-control.git
cd agent-mission-control
# 固定到已验证的稳定提交（来源：官方仓库 zack6116/agent-mission-control，main 分支，2026-12-18）
git checkout a051668b4916aba5f4e91eabacd58685443dba34
# 校验来源与版本一致（必须输出"commit 校验一致"才继续）
test "$(git rev-parse HEAD)" = "a051668b4916aba5f4e91eabacd58685443dba34" && echo "commit 校验一致"
python3 server.py --demo --port 18879
```

> 版本固定说明：本 Skill 固定使用提交 `a051668b4916aba5f4e91eabacd58685443dba34`（2026-12-18，main 分支已验证稳定版）。默认分支会随上游更新漂移，因此不直接跑默认分支；如需升级，请先自行 `git fetch` 审阅新提交后再切换，并重新记录新的固定 SHA。


浏览器开 `http://127.0.0.1:18879/`，确认左上角 `MISSION CONTROL DEMO`：
1. 点任意核心角色卡片（如 Chief of Staff）看右侧状态抽屉，Esc 关闭；
2. 滚到 Review Inbox，点第一篇稿件精读，关闭后点绿色 **Accept**；
3. **成功标志**：待评审计数 `4 → 3`，右上角变 `3 LANES / 3 PENDING`。重启进程恢复 4 份演示稿。

## 4. 接入你自己的工作室（Local Mode）

```sh
cp -n config.example.json config.json
mkdir -p inbox gallery
python3 server.py --config config.json --port 18880
```

启动前必改 `config.json`：
- 把示例被测地址换成你自己的**无副作用健康检查地址**；
- **被测服务端口必须 ≠ 总控台监听端口**（否则总控台探测到自己首页 200 造成误报）；
- 按需替换 `studio` / `core` / `lanes` / `hub` / `support` 与进程名、心跳文件路径（推荐沿用 3 角色、3 泳道、每行 3 步）。

日常：往 `inbox/` 放 UTF-8 `.md` 稿件、往 `gallery/` 放 PNG/JPEG/WebP 成品，点右上角 `↻ 刷新` 审阅；改 `config.json` 后需重启。

## 5. 人工签字闸门（核心动作）

- **Review Inbox**：点标题精读 `.md` 全文 → `Accept`（放行，移入 `inbox/accept/`）或 `Archive/驳回`（移入 `inbox/archive/`）；待评审计数即时减 1。
- **Asset Gallery**：点 `gallery/` 缩略图开灯箱看大图，Esc 关闭。
- **节点探针**：`process`（精确匹配本机进程名，区分大小写；**进程存在 ≠ 业务成功**）、`http`（健康检查地址）、`heartbeat`（心跳文件）。状态在打开页面/点刷新/完成审批时按需更新，非实时推送。

## 6. 扩展成一个行业的数字军团

同一套底座，换一套行业数字员工 Skill 即可接管传统行业（例：建筑工程数字军团——标书排雷 × 工地隐患识图 × 签证预警）。

做法：替换 `config.json` 的角色拓扑与探针目标 + 接入面向该行业的外部 Skill 规则包。

**如实说明**：开源底座开箱只内置 `--demo` 个人 AI 工作室演示数据；**不内置行业数字员工，也不会自动派遣或执行外部 Agent**。行业产线是靠自定义 config + 外部 Skill 规则包扩展出来的应用方向，不要向用户承诺「开箱即有行业数字员工」。

## 7. 真实输入输出样例

**输入（用户原话）**：「我同时开着 Codex 写代码、Claude 写稿、还有个脚本在跑数据，经常不知道哪个挂了，稿子堆了一堆不敢直接发。」

**AI 按本 Skill 的输出（节选）**：
1. 先跑 Demo 让你 30 秒看懂控制室长什么样（`--demo`，零依赖，退出即还原）；
2. 帮你把三个在跑的东西写进 `config.json`：Codex/Claude 作为泳道节点，数据脚本挂 `process` 探针；
3. 稿子统一落 `inbox/`，你在 Review Inbox 精读后点 Accept 才放行——**最后一下永远是你点的**；
4. 提示你把被测服务端口和总控台端口分开，避免误报；
5. 提醒：进程在线 ≠ 业务成功，关键产出以 inbox 稿件为准。

**输出形态**：一个跑在 127.0.0.1 的本地控制室 + 一份你能签字放行的待审队列。

## 8. 边界与出处

- 开源协议 MIT，仓库 https://github.com/zack6116/agent-mission-control ；本 Skill 描述的能力 100% 对应仓库 `server.py` 与 `index.html` 的真实实现。
- 单用户 · 本地优先（127.0.0.1）· 非实时推送；`--demo` 为内置模拟数据，不含真实业务信息。
- 探针只反映进程/端口/心跳，不代表业务正确；业务正确性以人工在 Review Inbox 的签字为准。
- 行业数字员工属扩展方向，非底座内置能力（见第 6 节如实说明）。
