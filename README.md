# 温室种植任务与农事记录管理系统

**项目编号** `018`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 018，温室种植任务与农事记录管理系统」。具体材料以回复为准。

## 项目简介

系统用于农业园区温室的种植批次、作物生育阶段、农事计划、任务派发、投入品领用、环境抄录、病虫害和采收档案管理。环境数据人工录入，不开发 IoT 接入。

#### 适用角色

- **种植技术员**　建立批次、编制标准作业计划、处理异常和评估长势。
- **农事工人**　查看任务、打卡、录入作业量、用时、照片和异常。
- **仓管员**　管理种子、肥料、农药、材料的入出库和批次。
- **园区管理员**　维护温室、作物、作业标准、人员和统计。

#### 核心功能

- **温室档案**　管理棚区、温室、面积、设备、种植区块、负责班组和状态。
- **作物与标准**　维护品种、生育阶段、建议环境范围、标准农事和安全间隔期。
- **种植批次**　记录温室、品种、种植日期、面积、预计采收日和计划产量。
- **任务执行**　班组派工，工人记录实际数量、时间、照片和完成说明，班组长复核。
- **投入品管理**　工单中申请领用物资，仓管出库，工人登记实际用量和退料。
- **环境记录**　按日录入温度、湿度、光照、土壤水分和 CO2，超出范围时提醒。
- **病虫害**　上报症状、面积、级别和照片，技术员制定处理方案并验证效果。
- **采收档案**　分次记录采收数量、等级、不合格数和去向，计算实际产量。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

系统根据作物品种和定植日期推算阶段节点，从模板生成浇水、施肥、整枝、病虫检查等任务。阶段调整后自动重排未执行任务并保留变更记录。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **农事任务日历**　采用状态标签与任务列表组合，待办操作固定在行末，批量操作仅在勾选数据后出现。
- **移动执行页**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **生长档案时间轴**　单独呈现“生长阶段任务模板”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

移动端优先支持查询、审批、签到、现场录入、拍照上传和查看消息。复杂统计与批量配置保留桌面端入口。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态规则**

- **批次**　计划中→种植中→采收中→已结束。任务：待派工→待执行→待复核→已完成。
- 物资实际使用量不得超出领用量，任务关闭前必须完成退料。
- 已结束批次锁定核心数据，异常更正需管理员审批。

- **主流程**　批次建档→任务计划→农事执行→生长记录→采收归档。

#### 系统设计

**技术要求**

支持作物、环境、病虫害和作业证据图片上传，手机端可快速完成任务。系统只实现阈值提醒和计划推荐，不需复杂农业 AI。

#### 可演示的业务场景

**统计与验收**

统计温室利用率、作业完成率、人员工时、投入品消耗、环境超限、病害趋势和产量达成率。验收覆盖阶段任务、派工复核、物资出库/退料、环境超限、病害闭环、安全间隔期和采收统计。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/018/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 018」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
