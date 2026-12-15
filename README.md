# 基于SpringBoot+Vue的校园绿色兑换平台

**项目编号** `A-160`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-160，基于SpringBoot+Vue的校园绿色兑换平台」。具体材料以回复为准。

## 项目简介

基于 SpringBoot + MyBatis + Vue2 + MySQL 的校园绿色兑换平台，围绕 "回收 - 积分 - 兑换 - 传播" 闭环生态构建，包含废旧物品回收预约、积分商城、勋章排名、环保数据可视化、活动联动等模块。

为管理员提供商品、角色、用户、活动、订单、换货等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员（admin）**　后台所有管理功能。
- **普通用户（user）**　学生/教职工，回收预约、兑换、活动报名等。
- **回收员（recycler）**　接单上门回收、确认完成。

#### 核心功能

**（一）系统管理（管理员）**

- **用户管理**　列表/分页/搜索（用户名/角色/学院）/新增/修改/删除/重置密码/启用禁用。
- **角色管理**　角色 CRUD、为角色分配菜单（菜单管理选项在分配菜单中需隐藏）。
- **菜单管理**　菜单 CRUD（前台菜单需根据角色动态获取，菜单管理菜单本身在前台隐藏）。
- **个人信息**　修改个人信息、修改密码、上传头像（头像更新后右上角同步显示）。

**（二）回收业务**

- **回收类型管理（管理员）**　物品名称、积分系数、单位减碳量、图标。CRUD + 分页 + 搜索。
- **回收点管理（管理员）**　名称、地址、经度、纬度、营业时间、图片。CRUD + 分页。
- **用户**　提交订单（选物品类型+数量+实拍图+回收方式自提/上门+回收点/地址+预约时间）、订单查询、取消、查看状态流转（待审核→待回收→已完成/已驳回）。
- **管理员**　审核（通过/驳回填原因）、分配回收员、列表/分页/搜索（订单号/状态/方式/时间）、Excel 导出。
- **回收员**　接单、查看详情、确认完成（完成后自动给用户发积分）。

**（三）积分系统**

- **积分账户**　用户总积分、冻结积分。
- **积分明细**　增加/减少/原因/时间，分页查询。
- **积分规则**　管理员可配置各类物品积分（即回收类型表 point 字段）。

**（四）积分商城**

- **商品管理（管理员）**　分类（环保周边/学习用品/校园服务/公益捐赠）、名称、图片、所需积分、库存、限时结束时间。CRUD + 分页 + 搜索。
- **商品兑换（用户）**　浏览商品（分类筛选）、兑换（生成取货码或填写收货地址）、库存预警、限时折扣。
- **用户**　我的兑换订单列表、详情、评价。
- **管理员**　发货、完成、售后、列表分页搜索。

**（五）勋章与排名**

- **勋章管理（管理员）**　勋章 CRUD（名称、图标、解锁条件）。
- **用户勋章**　达成条件自动解锁、个人中心展示。
- **排名榜**　个人总积分榜、月度回收次数榜、班级/学院榜，首页展示。

**（六）活动联动**

- **活动管理（管理员）**　活动 CRUD（标题、海报、时间、内容、积分奖励、状态）、查看报名名单、批量发放奖励、Excel 导出。
- **活动报名（用户）**　浏览活动、报名、我的活动。

**（七）数据统计（管理员后台首页）**

① 总数据卡片（用户数/订单数/兑换数/积分发放）。② 月度回收订单趋势（折线图）。⑥ 月度积分发放趋势（折线图）。

**（八）通知**

- **站内信**　订单状态、积分到账、活动提醒。
- **邮件**　JavaMail 真实实现，配置项预留。

#### 系统设计

**数据库表（14 张）**

sys_role_menu 角色菜单关联表。points_account 用户积分账户表。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/02.jpg)

[![回收订单状态流转图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-160/10.jpg)

图片来自项目原始截图、演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-160」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
