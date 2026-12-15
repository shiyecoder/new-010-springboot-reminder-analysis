# 基于SpringBoot+Vue的慢病用药提醒与依从性分析系统

**项目编号** `NEW-010`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-010，基于SpringBoot+Vue的慢病用药提醒与依从性分析系统」。具体材料以回复为准。

## 项目简介

为患者建立用药计划，按时间推送提醒并记录服药打卡，计算依从率与漏服规律，医生端可查看依从性报告并针对性干预，形成「计划—提醒—打卡—分析—干预」闭环。

高血压、糖尿病等慢病患者需要长期规律服药，但漏服、停药非常普遍。医生复诊时只能问「有没有按时吃」，缺乏客观数据，调整方案全凭经验。

#### 适用角色

- **患者**　查看用药计划、接收提醒、打卡、查看依从率。
- **家属**　代管提醒、查看漏服通知。
- **医生**　制定与调整用药方案、查看依从性报告、发起干预。
- **药师**　用药指导、相互作用审核。

#### 核心功能

**用药计划**

- **方案制定**　选择药品、剂量、频次、时间点、疗程。
- **相互作用校验**　同方案内药品配伍禁忌提示。
- **方案调整**　改剂量或频次，历史任务不回溯。
- **停药**　停药需填原因，任务立即停止。

**提醒与打卡**

- **定时提醒**　按时间点推送订阅消息，支持稍后提醒。
- **一键打卡**　已服/延迟/跳过，一次点击完成。
- **家属代管**　家属可接收漏服通知并代为提醒。
- **补卡**　当天内可补录，跨天需说明。

**依从性分析**

- 把打卡数据变成可解释的结论。
- **周依从率**　实服/应服，按方案与药品拆分。
- **漏服规律**　识别高频漏服的时间点与星期。
- **趋势图**　按周展示依从率变化。
- **报告导出**　复诊时生成 PDF 供医生查看。

**干预闭环**

- **干预记录**　电话、调整方案、家属沟通留痕。
- **效果跟踪**　干预后两周依从率变化对比。

#### 业务流程与规则

**核心业务流程**

医生根据诊断制定用药方案，明确药品、剂量、频次与疗程。系统按频次生成每日服药任务与提醒时间。患者收到提醒后打卡，可标记已服、漏服、延迟。系统按周计算依从率，识别高频漏服时段。依从率低于阈值时通知医生与家属。复诊时医生查看依从性报告，调整方案。

**关键业务规则**

同一患者同一药品同一时间点只生成一条服药任务。打卡时间晚于计划时间 2 小时标记为延迟，超过当日 24 点标记漏服。依从率连续两周低于 60% 自动通知医生。方案调整只影响未来任务，已生成任务保持不变。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **用药方案**　相关记录包括患者、开方医生、诊断、开始日期、结束日期、执行中、已停药、已结束。
- **用药明细**　相关记录包括所属方案、药品名称、单次剂量、每日一次、每日两次、每日三次、每周、服用时间点、不限、餐前、餐后、疗程天数。
- **服药任务**　相关记录包括方案、用药明细、患者、日期、时间点、待服、已服、漏服、延迟、跳过、实际服药时间。
- **依从性统计**　相关记录包括患者、方案、周起始、应服次数、实服次数、高频漏服时段。
- **干预记录**　相关记录包括患者、方案、电话提醒、调整方案、家属沟通、健康教育、干预内容、执行人。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-010/10.jpg)

### 功能要点

- 用药计划

- 提醒与打卡

- 依从性分析

- 干预闭环

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-010」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
