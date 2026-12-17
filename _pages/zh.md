---
# layout: default, not page — the page layout prints title + description as its
# own header, which duplicated the 杨子楠 heading below. title still drives the
# navbar label either way.
layout: default
title: 中文
permalink: /zh/
description: 机器人与运动控制工程师。
nav: true
nav_order: 5
---

<div class="zy-doc" lang="zh">

<div class="zy-eyebrow">机器人 · 运动控制 · 北京</div>

<h1 class="zy-h1 zy-h1-page">杨子楠</h1>

<p class="zy-lede">机器人与运动控制工程师——算法与真实运动机构之间的那层控制软件。</p>

<p>我的背景包括机器人方向的硕士学习、四足机器人运动控制，以及四年工业伺服运动控制的工程实践。</p>

<p>目前在<strong>西门子（中国）有限公司</strong>担任应用工程师，方向为运动控制，涉及 SINAMICS S120 / S200 / V90 伺服驱动系统、回原点、凸轮同步、故障诊断的可复用 SCL 轴控制库，以及用程序化方式生成和校验控制项目的工程工具链。2022 年在<strong>吉利研究院</strong>实习期间，我参与 YoboGo 四足机器人的运动控制，在 Up Board 上使用基于 MIT Mini Cheetah 的 C++ 控制软件；Jetson 端的 SLAM 与激光雷达工作由同事负责。</p>

<p>我正在把重心移回机器人方向。工业伺服控制与机器人运动控制本质上是同一门学科的两套词汇——轨迹规划、闭环位置控制、多轴协调运动，以及传感器失效或轴在运动过程中发生故障时系统应当如何响应。</p>

<h2 class="zy-mono zy-label">近况</h2>

<ul class="zy-list">
  <li class="zy-list-row"><span class="zy-mono zy-list-when">2026 年 12 月</span><span>我的参赛项目获得西门子 AI CAMP 2026 优秀奖（Excellence Award），项目奖金为人民币 1,000 元。</span></li>
</ul>

<h2 class="zy-mono zy-label">进行中</h2>

<div class="zy-card zy-zh-card">
  <div class="zy-zh-card-head">
    <span class="zy-pill"><span class="zy-dot"></span>v0.1.0 已发布</span>
    <h3 class="zy-h3">差速驱动 AGV 导航栈</h3>
    <p class="zy-muted zy-small">已于 {{ site.data.buildlog.repository_checked_on | date: "%Y 年 %-m 月 %-d 日" }}核查公开仓库。最近一次全新克隆验证完成于 2026 年 10 月 13 日。</p>
    <p class="zy-muted">基于 ROS 2 Jazzy 与 Gazebo Harmonic 的差速驱动 AGV 仿真：gz_ros2_control 仿真关节接口、轮式里程计与 IMU 的平面 EKF 融合、SLAM Toolbox 建图、已保存地图上的 AMCL 定位，以及 NavFn 与 Regulated Pure Pursuit 导航。带时间戳的速度指令依次经过 Nav2、Collision Monitor、健康监控节点和差速控制器。2026 年 10 月 10 日的测试记录中，30 次常规导航任务全部完成，未发生障碍物接触。</p>
    <p class="zy-muted zy-small">2026 年 10 月 13 日，源码仓库已公开，全新克隆验证通过：三个软件包构建成功，七项测试通过，畅通路线导航成功，接触和恢复次数均为零，最终误差为 0.0819 m / 0.0495 rad。验证使用 WSL2 上的 Ubuntu 24.04 容器、软件渲染，运行时网络已禁用。项目采用 Apache-2.0 许可证。</p>
    <p class="zy-muted zy-small">50 次已完成的故障测试满足计划中的停车或有限时间终止要求。原始严格测试集仍为 78/80 通过，失败记录保留；首次启动未运动即失败的测试种子，在源码未改动的情况下补测完成，共记录 81 次尝试。脚本障碍场景为 4/5 到达目标，另一次无接触停车后，在有限次恢复尝试后因未取得进展而终止。常规任务的最大位置误差为 0.1458 m，接近 0.15 m 目标，余量有限。</p>
    <p class="zy-muted zy-small">2026 年 12 月 17 日发布了 <a href="{{ site.data.buildlog.release_url }}">v0.1.0</a>。<a href="{{ site.data.buildlog.replay_url }}">下载仿真数据回放（MP4，2 分 30 秒）</a>，查看 AGV 在三条路线上的行驶轨迹，以及激光雷达数据中断后的停车过程。原始录包与工作站日志保留在本地。图形界面、GPU 和原生 Ubuntu 安装尚未验证，现有结果适用于已测试的仿真场景。</p>
    <p class="zy-muted zy-small"><a href="https://github.com/zy13027/agv-ros2-sim">公开仓库 →</a> · <a href="{{ '/projects/1_agv_nav_stack/' | relative_url }}">项目说明与测试证据 →</a></p>
    <div class="zy-mono zy-stackline">ROS 2 Jazzy · Nav2 · robot_localization · ros2_control · Gazebo Harmonic</div>
  </div>
</div>

<h2 class="zy-mono zy-label zy-label-gap">经历</h2>

<ul class="zy-list">
  <li class="zy-list-row"><span class="zy-mono zy-list-when">2022 — 至今</span><span><strong>西门子（中国）有限公司</strong> — 应用工程师（数字化工业集团）。运动控制库、驱动调试、TIA 博途 Openness 工程自动化。</span></li>
  <li class="zy-list-row"><span class="zy-mono zy-list-when">2022</span><span><strong>吉利研究院</strong>，机器人运动控制实习。YoboGo 四足机器人运动控制与 Up Board 环境配置。</span></li>
  <li class="zy-list-row"><span class="zy-mono zy-list-when">2020 — 21</span><span><strong>机器人学 硕士</strong>，伦敦国王学院。</span></li>
  <li class="zy-list-row"><span class="zy-mono zy-list-when">2018 — 20</span><span><strong>瓦锡兰</strong>（上海）— 产品工程师。</span></li>
  <li class="zy-list-row"><span class="zy-mono zy-list-when">2013 — 17</span><span><strong>机械工程 MEng（本硕连读）</strong>，布里斯托大学。</span></li>
</ul>

<h2 class="zy-mono zy-label zy-label-gap">主要工作</h2>

<div class="zy-zh-projects">
  <div class="zy-zh-project">
    <div class="zy-mono zy-row-cat">机器人</div>
    <h3 class="zy-h3">YoboGo 四足机器人运动控制<span class="zy-mono zy-zh-org">吉利研究院</span></h3>
    <p class="zy-muted">2022 年实习期间参与四足机器人运动控制，使用基于 MIT Mini Cheetah 的 C++ 控制软件，工作重点是 Up Board 控制端的环境配置与软件集成，以及已有的 LCM 指令、状态和日志接口。Jetson 端的 SLAM 与激光雷达工作由同事负责。</p>
  </div>
  <div class="zy-zh-project">
    <div class="zy-mono zy-row-cat">运动控制</div>
    <h3 class="zy-h3">伺服运动控制库<span class="zy-mono zy-zh-org">西门子</span></h3>
    <p class="zy-muted">面向 S7-1500T 工艺对象的可复用运动功能块：统一封装 <code>MC_Power</code>、<code>MC_Home</code>、<code>MC_Reset</code> 与 <code>MC_Move</code> 系列接口，涵盖回原点策略、凸轮同步、以及能指明故障轴与处理方式的诊断分级。配合一键调试流程，缩短新轴从接线到运行的时间。</p>
  </div>
  <div class="zy-zh-project">
    <div class="zy-mono zy-row-cat">工程自动化</div>
    <h3 class="zy-h3">工程自动化平台<span class="zy-mono zy-zh-org">西门子</span></h3>
    <p class="zy-muted">通过 TIA 博途 Openness 按规格书程序化生成画面、变量与程序块；PLC 与 HMI 变量的自动化交接，使不匹配在生成阶段即报错，而非在现场调试时才暴露；对 SCL 与 SimaticML 做静态分析，检出未被读取的互锁、未被调用的程序块、断裂的报警链路与缺少限幅的操作员设定值；并用 PLCSIM Advanced 在硬件到位前验证控制逻辑。</p>
  </div>
</div>

<h2 class="zy-mono zy-label zy-label-gap">公开项目</h2>

<div class="zy-zh-projects">
{%- assign public_projects = site.projects | where: "show_on_zh", true | sort: "importance" -%}
{%- for p in public_projects %}
  <a class="zy-zh-project zy-zh-lab" href="{{ p.url | relative_url }}">
    <div class="zy-mono zy-row-cat">{{ p.zh_category }}</div>
    <h3 class="zy-h3">{{ p.zh_title }}</h3>
    <p class="zy-muted">{{ p.zh_blurb }}</p>
  </a>
{%- endfor %}
</div>

<h2 class="zy-mono zy-label zy-label-gap">交互式学习笔记</h2>

<p class="zy-muted">学习这些系统时制作的单页交互式笔记——仿真与现场指南，全部在浏览器本地运行。页面内容为英文。</p>

<div class="zy-zh-projects">
{%- for g in site.data.lab.groups -%}
{%- for e in g.pages %}
  <a class="zy-zh-project zy-zh-lab" href="{{ '/lab/' | append: e.slug | append: '/' | relative_url }}">
    <div class="zy-mono zy-row-cat">{{ g.zh_title }}</div>
    <h3 class="zy-h3">{{ e.zh_title }}</h3>
    <p class="zy-muted">{{ e.zh_blurb }}</p>
  </a>
{%- endfor -%}
{%- endfor %}
</div>

<p class="zy-muted zy-small"><a href="{{ '/lab/' | relative_url }}">全部列表 →</a>　西门子相关页面为基于公开手册的非官方学习笔记，并非西门子出版物。</p>

<h2 class="zy-mono zy-label zy-label-gap">技能</h2>

<dl class="zy-zh-skills">
  <dt>机器人</dt><dd class="zy-mono">ROS 2 / ROS · nav2 · EKF 与传感器融合 · SLAM 与定位 · 路径规划 · MuJoCo · Isaac Sim</dd>
  <dt>运动控制</dt><dd class="zy-mono">SIMATIC S7-1500T 工艺对象 · SINAMICS S120 / S200 / V90 · SIMOTICS S-1FL6 · 轨迹规划 · 凸轮同步 · 伺服调试</dd>
  <dt>编程</dt><dd class="zy-mono">SCL（结构化控制语言）· Python · C++ · C# · PowerShell · MySQL</dd>
  <dt>工程自动化</dt><dd class="zy-mono">TIA 博途 Openness · WinCC Unified · PLCSIM Advanced · TIA 博途版本控制接口 · 虚拟调试</dd>
  <dt>语言</dt><dd class="zy-mono">中文（母语）· 英语（流利）· 德语（日常交流）</dd>
</dl>

<h2 class="zy-mono zy-label zy-label-gap">联系</h2>

<p>邮箱：<a href="mailto:nanyoung521@gmail.com">nanyoung521@gmail.com</a></p>

<p class="zy-muted zy-small">英文版本见 <a href="{{ '/' | relative_url }}">首页</a>。本站为个人学习记录，内容不涉及任何客户项目文件、源代码或现场资料。</p>

</div>
