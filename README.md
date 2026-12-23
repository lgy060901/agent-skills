# agent-skills

小林的跨 Agent 共享技能库（公开）。本仓库公开，任何人可见；其他 Agent 先读本文件，再按需去上游仓库安装对应技能。不要把密钥、密码或个人信息写进本仓库。

## 审美三件套

- taste-skill：设计审美
- Impeccable：审美检测
- Hallmark：设计主题

做设计相关工作时，审美三件套一起用：先用 taste-skill 定审美方向，再用 Hallmark 定主题，最后用 Impeccable 做审美检测。

## 派活照做规则

1. 先读再照做：接到派活，先读本文件和相关技能说明，再按要求照做，不要凭猜测改需求。
2. 不要 AI 味：文字和设计都要自然、具体，少用空话套话，不要一眼看出是 AI 写的。
3. 交付附自查清单：交付时附自查清单，逐项确认要求都已做到，再汇报完成。

## 小林选的 12 个（2026-12-21）

1 VoiceStudio 本地配音，未装
3 mattpocock/skills 名师技能包，未装
4 Orca 多智能体编程台，未装
6 Impeccable 审美检测，未装
7 Hallmark 设计主题，未装
9 HyperFrames 网页出视频，未装
10 taste-skill 设计审美，未装
13 context-mode 省额度，未装
14 LangBot 群聊机器人，已装未连群
15 magnitude 本地大模型，未装
17 openai/plugins 插件示例，未装
19 khazix-skills 卡兹克技能包，未装

明确不要：2 security-audit
小林看不懂英文，介绍用中文简短。
- handwrite-app：把Word/PDF/TXT变仿真人圆珠笔手写稿，可选纸张笔迹笔色导出PDF，Windows/macOS离线用，中文效果待实测。
- MiniSkydive（MiG-NJU/MiniSkydive）：南京大学开源桌面助手，Skydive开源平替，Windows有安装包，可接国内视觉模型，响应约320ms。


## 视频工作流项目（2026-12-22 小林让存，下次派活让 Agent 用 GitHub 连接器读这里再用）
- lemo-opuscar（lemomo-ai/lemo-opuscar，约2.6万星）：99种纯代码电影画风，风格引擎
- video-shotcraft（约2.5万星）：真实界面宣传片，类剪映工作台
- brag（latent-spaces/brag，约2.3万星）：官网/代码库一键20秒发布片
- huashu-art-motion（alchaincyf/huashu-art-motion，约8千星）：名画水墨像素画风动起来
- html-video（nexu-io/html-video，约4.6千星）：写网页出视频，本地渲染
- OpenMontage（约5.4万星）：长视频自动粗剪出精华、烧字幕
- video-use（browser-use/video-use）：素材自动剪辑、字幕、调色
- HyperFrames（heygen-com/hyperframes）：写网页描述画面动画再渲染成视频
- sweety-handdraw-video（threerocks/sweety-handdraw-video）：手绘口播全自动，兼容 WorkBuddy

## 游戏开发技能库（2026-12-23 小林让存）
- awesome-gamedev-agent-skills（gamedev-skills/awesome-gamedev-agent-skills）：79个游戏开发技能，覆盖12个引擎（Godot、Unity、Unreal、Roblox、three.js、Phaser等），免费开源 Apache-2.0。安装：npx skills add gamedev-skills/awesome-gamedev-agent-skills。做游戏前先读对应引擎技能再写代码；Unity/Unreal编辑器未实测，动手前先验证。

## 小 Blender / Sculta（2026-12-23 小林让存）
- Sculta（wrong-nebula/sculta）：专给 AI Agent 的小 Blender，约1.7MB，免费开源 GPL-3.0。能接 MCP 让 Agent 直接捏3D模型，导出 GLB/STL/OBJ 等，省额度。安装试用：npx -y sculta-3d；MCP：npx -y -p sculta-3d sculta-mcp。做游戏/3D前先验证，未实测。
