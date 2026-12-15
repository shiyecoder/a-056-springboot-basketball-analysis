# 基于SpringBoot+Vue的中国男子篮球职业联赛数据采集分析系统的设计与实现

**项目编号** `A-056`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-056，基于SpringBoot+Vue的中国男子篮球职业联赛数据采集分析系统的设计与实现」。具体材料以回复为准。

## 项目简介

本系统为CBA（中国男子篮球职业联赛）数据采集分析平台，采用前后端分离架构。

后端使用 Spring Boot + MyBatis + MySQL，前端使用 Vue3 + Element Plus。

数据可视化使用 ECharts。系统面向三类用户角色：管理员、教练/分析师、球迷用户。

后端由 TeamSeasonStatsController、TeamStatsController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员**　系统管理、数据管理、通知公告、权限管理。
- **教练/分析师**　球队数据分析、球员分析、战术分析。
- **球迷用户**　数据查询、可视化数据浏览。

#### 核心功能

**用户管理模块**

用户注册（支持三种角色注册）。个人信息管理（姓名、头像上传、所属机构、联系方式）。

**球员数据管理模块**

球员信息CRUD（姓名、照片上传、身高、体重、位置、所属球队、球衣号码等）。球员列表查询（支持分页、按球队/位置/姓名筛选）。

**球队数据管理模块**

球队信息CRUD（队名、Logo上传、主场、教练、城市等）。球队列表查询（支持分页、按名称筛选）。

**比赛数据管理模块**

比赛信息CRUD（赛季、轮次、主队、客队、比赛时间、比赛地点等）。比赛结果录入（比分、各节得分）。比赛列表查询（支持分页、按赛季/球队/日期筛选）。单场技术统计（每个球员的得分、篮板、助攻、抢断、盖帽、失误、犯规等）。

**数据分析模块**

球员赛季数据统计（场均得分、篮板、助攻等）。球员高级指标计算（效率值PER、真实命中率TS%）。赛季排行榜（得分榜、篮板榜、助攻榜等）。

**数据可视化模块（首页仪表盘）**

- **图表1**　赛季球队胜率排行柱状图。
- **图表3**　各球队场均得分对比折线图。
- **图表5**　各球队主客场胜率对比柱状图。
- **图表6**　赛季比赛场次时间线趋势图。
- **图表7**　球员效率值TOP10雷达图。

- **状态驱动**　4 个字段使用枚举值表达业务状态（如 user.status、notice.status、sys_role.status），状态流转在服务层集中处理，前端只做展示。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　公告标题 / 公告内容 / 发布者ID / 状态: 0-草稿 1-已发布 / 创建时间 / 更新时间。

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **索引**　主键与常用查询字段（如 user、team、player）建立索引，14 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/dd8564be01bfc10046bf0d60d350e22dd5e28686/assets/project-details/a-056/10.jpg)

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
