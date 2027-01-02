# 朱彦燕 · Yanyan (Wendy) Zhu

**2027 届（2026 年 9 月毕业）｜AI 产品 / 项目管理 / 数据分析**

悉尼新南威尔士大学（UNSW Sydney）信息技术硕士（人工智能方向）· 澳门科技大学软件工程本科

邮箱：eluiden@163.com　·　LinkedIn：[wendy-zhu-940bb8380](https://www.linkedin.com/in/wendy-zhu-940bb8380/)　·　在线演示：[iwannaeatfood.github.io/iwannaeatfood](https://iwannaeatfood.github.io/iwannaeatfood/)

有前端开发实习、用户研究与可用性测试、数据分析和模型评测等课程与个人项目经历。这里汇总公开可查看的仓库、方法和结果；每个项目均注明课程/个人/团队属性、我负责的部分与结果边界，不把课程或个人项目写成商业落地。

## 教育背景

| 时间 | 学校 | 专业 |
|---|---|---|
| 2025.02–2026.09 | 悉尼新南威尔士大学（UNSW Sydney） | 信息技术硕士（人工智能方向） |
| 2020.09–2024.09 | 澳门科技大学（MUST） | 软件工程学士 |

## 代表项目

### Team BREAD 学生人数预测原型 · [代码仓库](https://github.com/iwannaeatfood/student-load-forecasting-capstone)
**UNSW Capstone 课程团队项目（6 人）｜Scrum Master｜2026.06–2026.08**
- 为 UNSW 规划与绩效部门开发学生人数预测原型；中途接任 Scrum Master，协调 6 人团队应对需求变更，完成 3 轮迭代。
- 推动代码先评审再合并与每周进度核对；实现数据校验、保存与单元测试，编写输出字段和使用限制说明，协助向客户交接。
- 团队最终系统共通过 57 项自动化测试；在已知当年新生人数的 6 轮历史回测中，团队模型 WAPE 为 3.64%（季节性基线 6.40%）。仓库为课程团队代码快照，未包含最终模型和完整报告。

### RightsEasy 检索增强问答实验 · [代码仓库](https://github.com/iwannaeatfood/rightseasy-rag) · [在线演示](https://iwannaeatfood.github.io/iwannaeatfood/)
**个人项目｜2026.11**
- 使用 24 页公开消费者权益指引，对比 4 种检索方案，并逐题记录检索、回答与拒答结果。
- 40 题小规模评测（35 题可回答、5 题资料不足）：35 题中 30 题的前 5 条检索结果命中依据，5 道资料不足题均拒答；关键事实覆盖率未见提升（0.71 对 0.72）。结论仅限该小样本，不是线上产品；在线演示为浏览器端轻量关键词检索，不代表原 Python 实验结果。

### 邮件营销 A/B 实验分析 · [代码仓库](https://github.com/iwannaeatfood/ab-email-campaign) · [在线演示](https://iwannaeatfood.github.io/iwannaeatfood/#email)
**个人项目｜2026.11**
- 使用 SQL 与 Python 分析 64,000 名客户的公开随机邮件实验，检查分组可比性，并比较访问率与投放策略。
- 男装邮件组访问率 18.3%，无邮件组 10.6%；在留出数据上，按人群细分的投放策略未优于全员发送同一邮件。属于公开数据离线分析，不代表企业实际营收。

## 其他公开项目

| 项目 | 类型与我的部分 | 内容 |
|---|---|---|
| [sentiment-analysis-comparison](https://github.com/iwannaeatfood/sentiment-analysis-comparison) | 团队 5 人 · 负责 DistilBERT 微调与共享推理接口 | 词典、零样本与微调模型对比；原领域验证集最佳 F1 0.929，跨领域复测未延续 |
| [dead-tree-segmentation](https://github.com/iwannaeatfood/dead-tree-segmentation) | 团队 5 人 · 负责 DeepLabV3+ 分支 | 航拍 RGB+NIR 图像枯死树分割；仓库为四通道基线 notebook |
| [9444-corns](https://github.com/iwannaeatfood/9444-corns) | 团队项目 · 负责数据质量、划分与探索分析 | 玉米缺氮图像分类；统一划分与评估条件，团队比较模型 |
| [solar-irradiance-forecasting](https://github.com/iwannaeatfood/solar-irradiance-forecasting) | 个人课程作业 | 未来 1–7 天太阳辐照预测；MLP、MC dropout 与滞后注意力 |
| [multi-agent-rl-ippo-mappo](https://github.com/iwannaeatfood/multi-agent-rl-ippo-mappo) | 个人课程作业 | 合作清扫模拟环境；实现并比较 IPPO 与 MAPPO 基线 |
| [cefr-text-simplification](https://github.com/iwannaeatfood/cefr-text-simplification) | 个人课程作业 | 按 CEFR 难度分级进行词汇简化；WordNet + GloVe + bigram LM |
| [ue5-first-person-puzzle](https://github.com/iwannaeatfood/ue5-first-person-puzzle) | 团队课程项目 · 负责第 3 关“图书馆逃脱” | UE5 蓝图关卡交互、拾取、背包与合成机关 |
| [poetry-generation-bert](https://github.com/iwannaeatfood/poetry-generation-bert) | 本科毕业设计（个人） | 基于 BERT 的中国古典诗词生成，含四种诗体与交互界面 |

## 实习与科研经历

| 时间 | 经历 | 内容 |
|---|---|---|
| 2024.09–2024.11 | 科大讯飞 · 数据标记实习生 | 统计并测试已上市车型的中控台数据与 AI 语音响应表现 |
| 2023.07–2023.08 | 澳门自来水股份有限公司 · 前端开发实习生 | 参与大模型对话界面（调用 OpenAI API）的前端开发，实现打字机式逐字显示、消息气泡与多会话切换；开发可复用 UI 组件 |
| 2022.07–2022.09 | 华中农业大学 · 深度学习暑期科研项目 | 使用 Python、TensorFlow 和 PyTorch 学习搭建与训练神经网络；在本地配置 PyTorch 复现 AlexNet 并训练猫狗数据集 |
| 2021.09–2022.07 | 澳门科技大学 · EMBA 教学助理 | 为 50 余名研究生提供课程支持，包括准备教学材料、主持线上讨论、组织考核评估 |

## 技能与语言

- **产品与协作**：需求梳理、问卷与可用性测试、PRD 整理、Scrum 协调、Jira
- **数据与 AI**：Python、SQL、PyTorch、scikit-learn；模型评估与对照实验
- **开发与工具**：JavaScript/TypeScript、Angular、React、HTML/CSS、Git
- **课程/团队项目中接触**：Java、C、C#、TensorFlow、Docker、XGBoost
- **语言**：中文母语；英语 CET-6 484、IELTS 6.5（2024.05）；葡萄牙语入门

---

以上均为课程、个人或团队项目，不是商业上线产品；团队成果已标注为团队成果。详细经历以投递简历为准。
