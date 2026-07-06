# bus_route_correction — MATSim 公交线路优化对比及 AIGC 报告平台

基于 **Vue 2.7 + Vue CLI 5 + Three.js 0.148 + ECharts 6 + echarts-gl** 的 MATSim 输出可视化、公交线路校正编辑、方案对比分析（含 AIGC 报告 Llama 3 / Ollama）、公交系统评估综合平台。结合 WebGIS（8 种底图样式）+ MyMap 3D 引擎 + 瓦片（私家车 Tile / AF 建筑 / Network 路网）提供全流程交通建模可视化。

后端项目见 MATSimWebViz：<https://github.com/convelming/matsimWebViz.git>，另参考同仓库的 [STRUCTURE.md](./STRUCTURE.md)（项目架构）与 [LAYER_HEIGHT.md](./LAYER_HEIGHT.md)（图层高度约定）。

---

## 项目简介

bus_route_correction 面向"公交优化全流程"解决 4 大核心问题：

1. **运行分析 operationsAnalysis**（路由参数：`/operationsAnalysis/:database/:datasource`）：
   - 左 Drawer 11 大折叠面板：公交、机动车、私家车、建筑 3D、路网、出行 3D、GeoJSON、停车、交通小区、低空航路规划、城市更新区
   - 右上 NewClock（时间轴+罗盘+地图样式切换+中英双语+Bug+帮助+配置）+ PageConfig 用户自定义 JSON 方案保存/载入/删除
   - 右 Drawer Toolbar 工具栏：图层详情、菜单切换、帮助
   - 时间驱动动画（公交/地铁/车辆轨迹）、支持 2D 锁定（lock2D），根据模块自动切换旋转/俯视
   - 附 Config 配置页（v15 细项 25+ 表单 / all 通用版）含 Editor 编辑器
2. **线路方案调整 planAdjustment**（路由参数：`/planAdjustment/:database/:datasource`）：
   - Dialog 设置面板：RouteSelect 选线路 → 列出 transitRoutes 逐条 CRUD
   - 每条线路 3 步编辑：StopsEdit（站点列表）、StopsRoutesEdit（沿 link 绘制路径）、StartEdit（发车时刻表）
   - 一键：删除线路、保存到原方案、保存新方案、克隆、生成反向、取消
   - 右 Drawer BMapBox：百度地图选点参考，取点与中心同步
   - ChangeByFile：GTFS / Schedule 文件批量导入（uploadGTFS、uploadSchedule）+ 已上传路线列表
   - HelpDialog（6 页）
3. **方案对比分析 comparativeAnalysis**（路由参数：`/comparativeAnalysis/:database1/:datasource1/:database2/:datasource2`）：
   - 继承运行分析架构，默认展开 LinesAnalysis + AnalysisReport
   - LinesAnalysis（线路分析）：RoutesChangeDialog（改动线路）/ StopsChangeDialog（改动站点）/ TimetableDialog（时刻表）/ PassengerFlowDialog（客流/RF/时刻表）/ XmlComparisonDialog（XML 对比）/ LinesChangeInfo 头部信息
   - AnalysisReport（报告分析）：14 个统计 Dialog（出行目的/时长/停留、方式、旅行属性 Tree×2、出行者属性 6 项 年龄/性别/驾照/拥车/职业/汽车拥有等）+ ReportToolbar；AIGC 报告 genReports（Ollama Llama 3）→ 自动生成优化方案前后对比文档
   - 永久名单 permanentList（toolbar 保持显示）
4. **系统评估 systemEvaluation**（路由参数：`/systemEvaluation/:database/:datasource`）：
   - Accessibility 可达性（BinningColors + HeatMap/Binning 分箱 Worker）
   - 8 类指标折叠项：居住人口、就业人口、出行 OD、站点数量、站点客流、客流廊道、覆盖范围
   - HelpDialog（6 页）

**5 个额外入口**：
- 3 版本首页：[src/pages/pt/views/index.vue](./src/pages/pt/views/index.vue) / [index2.vue](./src/pages/pt/views/index2.vue) / [index3.vue](./src/pages/pt/views/index3.vue)（历史版数据库/方案选择）
- Demo 演示页：[src/pages/pt/views/demo/page1/index.vue](./src/pages/pt/views/demo/page1/index.vue)（路段 3D 拍摄）
- 后台管理 admin：RuoYi 框架（dashboard + system 用户/角色/菜单/部门/岗位/字典/参数/通知 + monitor 服务/在线用户/任务/日志 + tool 构建/生成代码/Swagger + login 登录、register 注册、401/404）
- 问题反馈 feedback：独立单页（列表/新增/详情/评论）
- 门户 index 与 大屏 dh_index 入口

附加能力：
- **多语言**（zh-CN / en-US，[src/language/](./src/language/) 字典 + 动态切换 $l）
- **SVG 组件库**（[components/Drawer](./src/components/Drawer/) 5 方向、[components/NewClock](./src/components/NewClock/) 7 子项、Clock、BeiAnBox、SvgIcon、Tags、MyVIdeo、QuillEditor、Typewriter、AutoSize、vue-codemirror、Dialog/DialogRight + 指令拖拽 drag/dragHeight/dragWidth）
- **坐标与 CRS**：统一墨卡托 EPSG:3857；后端支持多坐标系自动适配
- **瓦片地图 8 种样式**：[public/static/js/config.js](./public/static/js/config.js) 配置（默认第一个），支持本地瓦片/Mapbox/百度/OSM

---

## 技术栈

| 类别 | 技术 | 版本 |
|------|------|------|
| 核心框架 | Vue | ^2.7.16 |
| 构建工具 | @vue/cli-service | ~5.0.0 |
| 路由 | vue-router | ^3.5.1 |
| 状态管理 | Vuex | ^3.6.2 |
| UI 组件库 | element-ui | ^2.15.14 |
| 3D 引擎 | three | ^0.148.0 |
| 图表 | echarts + echarts-gl | 6 / ^2.0.9 |
| 矢量瓦片 | @mapbox/vector-tile + pbf | ^1.3.1 / ^3.2.1 |
| 宽线 | meshline + polyline-normals | ^3.1.6 / ^2.0.2 |
| 富文本 | quill | ^2.0.3 |
| 代码编辑器 | codemirror + vue-codemirror | ^5.65.16 |
| 数据可视化 | d3 | ^7.8.5 |
| 模糊搜索 | fuse.js | 6.4.3 |
| 代码美化 | js-beautify + highlight.js | 1.13.0 / 9.18.5 |
| 滚动/动画 | @joyday/vue-loop-scroll + vue-loop + vue-count-to + GSAP | （vuex 中已使用惯用法）|
| 滚动表格 | vue-seamless-scroll | ^1.1.23 |
| 进度条 | nprogress | 0.2.0 |
| 全屏 | screenfull | 5.0.2 |
| 拖拽 | sortablejs + vuedraggable + splitpanes | 1.10.2 / 2.24.3 / 2.4.1 |
| 加密/密码 | jsencrypt + js-cookie | ^3.5.4 / ^3.0.5 |
| 文件/压缩 | file-saver + jszip | 2.0.5 / ^3.10.1 |
| 图片裁剪 | vue-cropper | 0.5.5 |
| 代码差异 | vue-code-diff | ^1.2.0 |
| 树形选择 | @riophae/vue-treeselect | 0.4.0 |
| HTTP | axios | ^1.5.1 |
| 日期 | moment | ^2.29.3 |
| Worker | worker-loader | ^3.0.8 |
| Fetch Polyfill | whatwg-fetch | ^3.6.19 |
| 元信息 | vue-meta | 2.4.0 |
| CSS | sass + sass-loader | ^1.32.7 / ^12.0.0 |
| SVG Sprite | svg-sprite-loader | 5.1.1 |
| 脚本注入 | script-ext-html-webpack-plugin | 2.1.5 |

---

## 页面模块（[src/pages/](./src/pages/) 多入口架构）

项目使用 **Vue CLI 多页模式**，[src/pages/](./src/pages/) 下每个一级目录 = 一个独立 pageEntry：

| 入口 | App/main/router/store | 说明 |
|------|------|------|
| pt/（核心） | App.vue + main.js + [router.js](./src/pages/pt/router.js) + store.js | 公交 4 大业务模块（含 3 首页 + demo） |
| admin/（后台） | App.vue + main.js + router.js + permission.js + store/ | RuoYi 管理系统（dashboard/system/monitor/tool） |
| feedback/（反馈） | App.vue + main.js + router.js | 独立问题反馈单页（list/add/detail + CommentItem） |
| index/（门户） | App.vue + main.js | 单页面入口（简单门户） |
| dh_index/（大屏） | App.vue + main.js + store.js | 数据大屏入口 |

### pt 路由表（[router.js](./src/pages/pt/router.js)）

| 路由 | 页面 | 说明 |
|------|------|------|
| /index、/index2、/index3 | [index.vue](./src/pages/pt/views/index.vue) / [index2.vue](./src/pages/pt/views/index2.vue) / [index3.vue](./src/pages/pt/views/index3.vue) | 3 版历史首页（数据库/方案选择器） |
| /planAdjustment/:database/:datasource | [planAdjustment/index.vue](./src/pages/pt/views/planAdjustment/index.vue) | 线路方案校正编辑 |
| /operationsAnalysis/:database/:datasource | [operationsAnalysis/index.vue](./src/pages/pt/views/operationsAnalysis/index.vue) | 运行分析（11 面板） |
| /operationsAnalysis/config/:database/:datasource | [operationsAnalysis/config/index.vue](./src/pages/pt/views/operationsAnalysis/config/index.vue)（+ config2/index2.vue） | MATSim Config v15 / all 两版 |
| /comparativeAnalysis/:db1/:ds1/:db2/:ds2 | [comparativeAnalysis/index.vue](./src/pages/pt/views/comparativeAnalysis/index.vue) | 对比分析（Lines+Report） |
| /systemEvaluation/:database/:datasource | [systemEvaluation/index.vue](./src/pages/pt/views/systemEvaluation/index.vue) | 可达性系统评估 |
| /demo/page1 | [demo/page1/index.vue](./src/pages/pt/views/demo/page1/index.vue) | 路段车流 3D 演示 |
| /404 | [@admin/views/error/404.vue](./src/pages/admin/views/error/404.vue) | 跨入口复用后台 404 |

### operationsAnalysis 11 大面板

| 面板 | 组件 | 图层 / 详情 dialog |
|------|------|------|
| PublicTransit 公交 | component/PublicTransit/index.vue + menu/Stop.vue Route.vue | routeDetail、stopDetail、stopAndRoute、routeDepartures、sreachStopRoute；TransitRoutesInfo 对话框（RouteFlows/VehicleLoad/AggregatedVehicleLoad/RouteTimeDiagram/RouteGrid/PassengersEnteringLeaving）、PassengersAtStop、Transfers、TransitStopLoad |
| MotorizedTravel 机动车 | component/MotorizedTravel/index.vue（BusMotionLayer/SubwayMotionLayer + Worker） | carDetail、busDetail、subwayDetail |
| CarTravel 私家车 | component/CarTravel/index.vue（瓦片 getCarTile/getCarDetail） | carTravelDetail |
| Build3D 建筑 | component/Build3D/index.vue（AF 建筑瓦片 getTileFacilities/getFacilitiesById） | buildDetail、sreachBuild |
| Network 路网 | component/Network/index.vue（getTileNetwork/getLinkVolumes） | lineDetail、nodeDetail、sreachLineNode、selectLinkAnalysis；LinkVolumes、IntersectionFlows dialog |
| Activity3D 出行 | component/Activity3D/index.vue（getAllActivity/getPlan + ActivityRoutesLayer/Activity3DLayer Worker） | ActivityDetail、SreachActivity |
| GeoJSON | component/GeoJSON/index.vue（GeoJSONLayer 两版 + Worker/目录版 + HeatMap/VisualMap×2） | geoJSONDetail、GeoJSONSetting |
| Parking 停车 | component/Parking/index.vue（allParking/rangeParking/rangeRequireRatio/uploadGeoJson） | ParkingGeoJSONDetail、PolgonParkingDetail、ParkingActivityDetail |
| TrafficRegionAnalysis 交通小区 | component/TrafficRegionAnalysis/index.vue（TRG 12 API：origin/destination grids/desireLines/accessibility/多 polygon 版 + heatmap） | SinglePathDetail、MultiplePathsDetail、TRAGeoJSONHeader、HeatMapDialog |
| RoutePlanning 航路规划 | component/RoutePlanning/index.vue（UAM/UAV：add/list/delete/genRoute/allTrack + AirSpaceCube/Polygon） | RoutePlanningList；Fat Line lines/7 文件（含 WebGPU 6 文件） |
| CityUpdateArea 城市更新区 | component/CityUpdateArea/index.vue（CUA 15 API：addArea/searchSimilar/addPlan/searchBest/areaPage/planPage/delete/下载 geojson/年份路网/landuse） | AreaList、AreaSreach、AreaAnalysis、PlotAnalysis；AddAreaAnalysis（Step1Dialog/Step2Dialog）、AnalysisDetail、MySlider、AreaFromItem |

附：HelpDialog 8 页（page1~page8）

### planAdjustment 编辑体系

| 组件 | 图层 Layer | 说明 |
|------|------|------|
| StopsRoutesEdit 路径编辑 | BusRouteLinkLayer / BusLinkLayer / BusStopLayer / NetworkLineLayer / GuangZhouLayer / StopsLayer（Worker） | 沿路网 link 绘制公交路径；自动延伸下一段 |
| StopsEdit 站点编辑 | 同上 | 站点 CRUD、名称修改、站点间顺序调整 |
| StartEdit 发车编辑 | — | 发班班次、车辆数、首末班 |
| BMapBox 百度地图参考 | — | iframe 载入百度，center/zoom 同步到 MyMap |
| ChangeByFile | — | uploadGTFS、uploadSchedule、getUploadLines |
| HelpDialog | — | page1~page6 |

### comparativeAnalysis 核心面板

**LinesAnalysis**：
- toolbar：LinesChangeInfo + RouteFlows
- dialog：RoutesChangeDialog、StopsChangeDialog、TimetableDialog、PassengerFlowDialog（RouteAttributes/RF/PEL）、XmlComparisonDialog

**AnalysisReport**：
- toolbar：ReportToolbar
- dialog：ActivityAttributes（TravelPurpose/TravelTime/ResidenceTime）、TravelAttribute、TravelerAttributes（6 项：Age/Sex/Employed/CarLicense/CarAvailability）、TravelUtilityTree、TravelVariationTree
- AIGC：genReports（POST /pt/comparison/genReports）→ Llama 3（Ollama）自动生成报告；genReports2 备用版；getReportData 拉取模板数据

### systemEvaluation

| 组件 | Layer/Worker |
|------|------|
| Accessibility/index.vue（核心） | BinningLayer + BinningLayer.worker + HeatmMapLayer + BinningColors 颜色 |
| HelpDialog | page1~page6 |

### Config 配置页（v15 25 项 + all 通用）

[config/v15/Item](./src/pages/pt/views/operationsAnalysis/config/v15/Item/) 25 表单：Global/Controler/Network/Facilities/Plans/PlanCalcScore/Planscalcroute/ChangeMode/SubtourModeChoice/TimeAllocationMutator/Strategy/ReplanningAnnealer/ParallelEventHandling/CustomizedModule/VspExperimental/Transit/TransitRouter/Qsim/JDEQSim/Vehicles/TravelTimeCalculator/Counts/PtCounts/LinkStats + Editor 编辑器；config/all 通用版。

---

## RuoYi 后台管理（[pages/admin/](./src/pages/admin/)）

### 布局（[pages/admin/layout](./src/pages/admin/layout/)）
- 侧边栏 Sidebar（Logo/Item/Link/SidebarItem + FixiOSBug）
- 顶部 Navbar（Hamburger/SizeSelect/ThemePicker/Breadcrumb/TopNav 等）
- 标签 TagsView（ScrollPane / index.vue）
- AppMain + InnerLink 内链 / Settings 设置 / IframeToggle iframe 管理
- 多份组件：DictData / DictTag / Editor / FileUpload / ImageUpload / ImagePreview / Pagination / PanThumb / ParentView / RightPanel / RightToolbar / Screenfull / HeaderSearch / IconSelect / Crontab / RuoYi Doc Git / iFrame

### store 模块（[pages/admin/store/modules](./src/pages/admin/store/modules/)）
app / permission（路由权限）/ settings / tagsView

### 视图（views/）
| 模块 | 页面 |
|------|------|
| [dashboard](./src/pages/admin/views/dashboard/) | BarChart、LineChart、PieChart、RaddarChart、PanelGroup（resize mixin） |
| [system](./src/pages/admin/views/system/) | user（含 profile 头像/密码/资料、authRole）、role（authUser+selectUser）、dept、menu、post、dict（index+data）、config、notice |
| [monitor](./src/pages/admin/views/monitor/) | server、cache（list）、online、job（+log）、logininfor、operlog、druid |
| [tool](./src/pages/admin/views/tool/) | swagger、gen（importTable/basicInfoForm/genInfoForm/editTable/createTable）、build（CodeType/Icons/DraggableItem/TreeNode/RightPanel） |
| [error](./src/pages/admin/views/error/) | 401.vue、404.vue |
| 登录/注册/跳转 | login.vue（验证码 getCodeImg）、register.vue、redirect.vue |

权限：permission.js（路由守卫） + settings.js（主题/大小/标签/顶栏）

### admin API（[src/api/](./src/api/) 下对应）
- login.js（5 项：login/register/getInfo/logout/getCodeImg）
- menu.js（后台菜单树）
- system/：config / dept / menu / notice / post / role（+ authUser）/ user + dict/data + dict/type
- monitor/：cache（+list）/ job（+jobLog）/ online / operlog / server / logininfor
- tool/：gen.js

---

## 问题反馈（[pages/feedback/](./src/pages/feedback/)）

独立入口，[pages/feedback/views](./src/pages/feedback/view/)：
- list.vue（列表）、add.vue（新增）、detail.vue（详情含评论 CommentItem.vue）
- 对应 API：feedback.js（listPosts/addPosts/getPosts/updatePosts + commentPosts/listPostsComment）

---

## 公共组件（[src/components/](./src/components/)）

| 组件 | 说明 |
|------|------|
| [components/Drawer](./src/components/Drawer/)（index/top/bottom/left/right + mixins.js） | 四方向抽屉面板（带动效遮罩） |
| [components/NewClock](./src/components/NewClock/)（index + TimeSlider + Luopan + MapStyle + Language + Bug + Help） | 顶部工具栏合集（复用 road_traffic_survey 升级版） |
| BeiAnBox（BeiAnBox.vue + index.js） | 备案对话框 |
| Clock（index.vue + hour/minute/second） | 数字时钟组件（另含字体 png） |
| SvgIcon（index.vue） | SVG Sprite 图标（[assets/icons/svg](./src/assets/icons/svg/) 80+） |
| Dialog.vue / DialogRight.vue | 可拖拽/最小化/关闭对话框（右倾版 DialogRight） |
| QuillEditor.vue | Quill 富文本编辑器（与 road_traffic_survey 同） |
| Tags.vue | 标签输入（与 RuoYi 同源） |
| Typewriter.vue | 打字机动画文字 |
| AutoSize.vue | 自适应容器 |
| TimeSlider.vue / TimeRangeSlider.vue | 时段/时长滑条 |
| ColorPicker.vue / ColorSelect.vue | 颜色选择器（交通配色专用） |
| IconSelect.vue + [assets/icons/svg](./src/assets/icons/svg/) index.js svgo.yml | SVG 图标选择器 |
| RouteSelect.vue | 线路下拉选择器（routeId + 名 双向绑定） |
| MyVIdeo.vue | 视频播放器组件 |
| Pagination.vue | Element UI 分页封装 |
| vue-codemirror（index.vue + formatting.js） | 代码编辑器（MATSim Config XML/JSON） |

### 自定义指令（[src/directive/](./src/directive/)）
| 指令 | 文件 | 功能 |
|------|------|------|
| dialog drag / dragWidth / dragHeight | [directive/dialog/](./src/directive/dialog/)*.js | 对话框宽高/位置拖拽 |
| module clipboard | [directive/module/](./src/directive/module/)clipboard.js | 复制到剪贴板 |
| permission hasPermi / hasRole | [directive/permission/](./src/directive/permission/)*.js | 按钮级权限控制（仅 admin） |

### 多语言（[src/language/](./src/language/)）
- index.js 入口、loader.js 加载器
- base_lanuage_dict.json：全站词条中/英双版（pt 4 页面中出现的中文词条都已配对应 en-US，如"路线名称/编辑站点/居住人口/出行 OD 站点客流"等）
- pt 页面内嵌 `<language>` 块定义组件级词条（见 systemEvaluation/index.vue 56~148 行）

---

## 核心 3D 地图引擎（[src/mymap/](./src/mymap/)）

与 road_traffic_survey 同版本共享 MyMap 架构（Three.js 封装）：

| 模块 | 文件 | 说明 |
|------|------|------|
| 入口 | index.js | 导出 MyMap / Layer / MapLayer / OutlineLayer 等 |
| 核心类 | [main/MyMap.js](./src/mymap/main/MyMap.js) / [main/Layer.js](./src/mymap/main/Layer.js) / [main/EventListener.js](./src/mymap/main/EventListener.js) | 场景、中心点、zoom、enableRotate、图层事件总线 |
| 内置图层 | [layers/MapLayer.js](./src/mymap/layers/MapLayer.js)（瓦片底图）/ [layers/OutlineLayer.js](./src/mymap/layers/OutlineLayer.js)（3D 建筑）/ [layers/WeatherLayer.js](./src/mymap/layers/WeatherLayer.js)（雨雪雾 ❗与 rts 同）/ [layers/MapLayer2.js](./src/mymap/layers/MapLayer2.js)（新版底图） |
| 后期 | [composer/BloomComposer.js](./src/mymap/composer/BloomComposer.js) | Bloom 辉光 |
| 几何体 | [geometry/GeoJSONPoint](./src/mymap/geometry/) / [geometry/GeoJSONLine](./src/mymap/geometry/) / [geometry/GeoJSONPolygon](./src/mymap/geometry/) / [geometry/Text2DGeometry](./src/mymap/geometry/) | 面/线/点/文字 3D 几何 |
| 材质 | [utils/ColorBar2D.v2.js](./src/mymap/utils/ColorBar2D.v2.js) + v1 + ColorBar2DUtil | 配色方案 |
| 工具 | [utils/index.js](./src/mymap/utils/index.js) / [utils/BaiduTileUtils](./src/mymap/utils/) / [utils/OSMTileUtils](./src/mymap/utils/) / [utils/LngLatUtils](./src/mymap/utils/) / [utils/ModelPool](./src/mymap/utils/) / [utils/SpriteText](./src/mymap/utils/) / [utils/GeoJSON.worker](./src/mymap/utils/) | 瓦片/坐标/对象池 Worker |

注：pt 4 业务页面内有各自独立的 **layer/ 目录私有图层**（[planAdjustment/layer](./src/pages/pt/views/planAdjustment/layer/)、[pt/views/operationsAnalysis/](./src/pages/pt/views/operationsAnalysis/)component/*/layer），与共享 mymap 组合使用。

---

## API 接口总览（[src/api/](./src/api/)）

按文件分组，合计 **200+** 接口：

| 文件 | 数量 | 模块前缀 | 说明 |
|------|------|------|------|
| [src/api/index.js](./src/api/index.js) | ~100 | /pt/*（全量） | 4 大 pt 业务全量核心 API：link / stopFacilities / stopFacilitiesStat / transitLine（save/saveNewScheme/computeRoute/calcRouteAccessible/uploadGTFS/uploadSchedule）/ tiles/car + carDetail / af（建筑瓦片） / network / person / parking（all/range/uploadGeojson/ratio） / trafficRegionAnalysis（12 个 TRG） / main（saveUserCfg 2 套 save/load/list/remove） / uam（起降点+UAV 航线 10 个） / cityUpdateArea（15 CUA 接口） |
| contrast.js | 18 | /pt/comparison/ | 对比分析：changeLines、affectedLines、passengerInfo、routeFlows、routeTimeDiagram、routeAttributes、genReports×2（AIGC）+ getReportData |
| crt.js | 14 | /pt/comparison/report/ | 报告 14 统计：出行目的/时长/居留/方式/旅行属性、出行者 6 项（年龄/性别/驾照/职业/车拥有/车可用性）+ 旅行效用 Tree×2 |
| database.js | 15 | /pt/（基础） | 数据库管理：getAllBase/getDefaultBase/getAllScheme/addScheme/loadScheme/saveScheme/runMatsim + uploadConfig/getConfig/delScheme/copyScheme/updateScale |
| feedback.js | 6 | /feedback/ | 反馈：list/add/get/update + commentPosts/listPostsComment |
| login.js | 5 | — | 后台登录：login/register/getInfo/logout/getCodeImg |
| menu.js | — | — | 后台菜单树 |
| arraybuffer.js | 1 | — | Float32 二进制转码辅助：getFloat32Buffer |
| system/config | 1 | /system/* | 配置字典 |
| system/dept + user + post | — | /system/* | 部门、用户（含 authRole/resetPwd/profile）、岗位 |
| system/menu | 1 | /system/menu | 菜单管理 |
| system/role + user.authRole | — | /system/role | 角色 + 授权用户 |
| system/dict/data + type | — | /system/dict | 字典类型 + 数据 |
| system/notice | — | /system/notice | 公告 |
| monitor/server | — | /monitor/server | 服务监控 |
| monitor/cache + cache.list | — | /monitor/cache | Redis/缓存列表 |
| monitor/job + jobLog | — | /monitor/job | 调度任务 + 日志 |
| monitor/online + operlog + logininfor | — | /monitor/* | 在线、操作、登录日志 |
| tool/gen | — | /tool/gen | 代码生成器 |

（后台 5 套 sys + monitor 完整 RuoYi API 已与前端 views 对齐）

---

## 环境变量

| 变量 | [.env.development](./.env.development) | [.env.production](./.env.production) | [.env.serve](./.env.serve) | 说明 |
|------|------|------|------|------|
| VUE_APP_TITLE | matsim_visualization | matsim_visualization | — | 标题 |
| VUE_APP_BASE_API | /dev | ''（空同源） | — | Axios 前缀 |
| VUE_APP_PUBLIC_PATH | / | /vue/ | — | 部署子路径（Spring Boot static 放 vue/ 子目录） |
| VUE_APP_EXTERNAL_FILE_PATH | /static/external | /vue/static/external | — | 3D 模型/SVG/帮助图目录 |
| VUE_APP_OUTPUT_DIR | "" | ./bus_route_correction_dist | — | 构建输出（serve 模式备用） |

---

## 静态资源（[public/static/external](./public/static/external/) + [src/assets](./src/assets/)）

### [public/static/external/](./public/static/external/)（运行时拷贝，可独立 CDN 替换）
| 分类 | 内容 |
|------|------|
| 3D 模型 | [public/static/external/models/](./public/static/external/models/) 22 款（Bus/Police×3/Taxi/Subway/SUV/Sedan/Van/Firetruck/Hatchback/Muscle×2/Monster_Truck/Limousine/Ambulance/Roadster/Pickup/Sports 等 + 无人机.glb/.stl） |
| SVG 图标 | [public/static/external/icon_traffic/](./public/static/external/icon_traffic/) 100+（交通/公交/地铁/出租车/UAM/地图/停车场/充电/酒店/警察…）含 point2.png |
| 帮助演示图 | [public/static/external/ptHelpImages/](./public/static/external/ptHelpImages/) 5 类 × 6 张（comparativeAnalysis / operationsAnalysis / opAndca / planAdjustment / systemEvaluation 分别对应 GIF 操作说明） |
| 字体 | [public/static/external/fonts/](./public/static/external/fonts/) 2 种：element-icons 字体 + MiSans VF JSON |
| 配置 | [public/static/js/config.js](./public/static/js/config.js)（8 种底图 style 列表 + 默认第一套）+ proj4.js |
| 图片 | img/favicon 3 种、gz.jpeg |
| Element 主题样式 | [public/styles/theme-chalk/](./public/styles/theme-chalk/)index.css（预编译 Element UI，可配合切换） |

### [src/assets/](./src/assets/)
| 目录 | 内容 |
|------|------|
| [src/assets/icons/svg](./src/assets/icons/svg/) | 80+（后台+业务共用）svgo.yml 压缩 |
| [src/assets/image/](./src/assets/image/) | [src/assets/image/home](./src/assets/image/home/)（Logo/招聘/新闻/概况/科研 等 SVG + 背景视频）、[src/assets/image/user](./src/assets/image/user/) 登录插画（明/暗）、[src/assets/image/penguins](./src/assets/image/penguins/) penguins2/ 天空盒（jpg 6面）、大量 MATSim 图标（PublicTransit/MotorizedTravel/Activity3D/Network/MapStyle/Build3D/RoadMap 等 40+ 激活/未激活双套 + link_top×5） |
| [src/assets/css](./src/assets/css/) | MiSans VF + DigitalNumbers 字体（NewClock 数字时钟）、Element 变量/样式 SCSS、style.css |
| [src/assets/images](./src/assets/images/) | login-background.jpg、明暗主题切换 dark/light、profile.jpg |
| [src/assets/logo](./src/assets/logo/) | logo.png 单套 |

---

## 项目结构

```
bus_route_correction/
├── public/                          # 运行时静态资源
│   ├── index.html
│   ├── static/
│   │   ├── external/                # 可替换（模型/SVG/帮助图/字体/配置）
│   │   ├── fonts/、img/、js/        # Element UI 预编译样式（styles/theme-chalk）
│   │   └── styles/theme-chalk/
├── src/
│   ├── api/                         # 200+ API（index + crt + contrast + database + feedback + login/menu + system/monitor/tool 18 子文件）
│   ├── assets/                      # 静态资源（icons/svg + image/ + css/ + images/ + logo）
│   ├── components/                  # 公共组件 17 套（Drawer/NewClock/BeiAnBox/Clock/SvgIcon/Dialog/QuillEditor/Tags/RouteSelect/Pagination/CodeMirror…）
│   ├── directive/                   # 自定义指令：dialog 拖拽 / clipboard / permission
│   ├── language/                    # 中英双语：loader/index + base_dict JSON + pt 页面内嵌 <language>
│   ├── mymap/                       # 共享 Three.js MyMap 3D 引擎（4 内置图 + Weather + 几何体 + 工具 + Worker）
│   ├── pages/
│   │   ├── pt/                      # 核心入口 App.vue + main.js + router.js + store.js
│   │   │   └── views/               # 4 大模块 + 3 首页 + demo/page1
│   │   │       ├── operationsAnalysis/
│   │   │       │   ├── mixins.js
│   │   │       │   ├── config/     # v15 / all 两版 + Editor
│   │   │       │   └── component/* 11 面板（PublicTransit~CityUpdateArea，每面板含 layer + toolbar + menu + dialog 子目录）
│   │   │       ├── planAdjustment/  # Stops/StopsRoutes/Start 编辑器 + layer（NetworkLineLayer/BusStopLayer/BusRouteLinkLayer 等）+ HelpDialog×6 + worker/3
│   │   │       ├── comparativeAnalysis/
│   │   │       │   └── component/LinesAnalysis（5 dialog + toolbar）+ AnalysisReport（14 dialog + ReportToolbar）+ PageConfig + HelpDialog
│   │   │       ├── systemEvaluation/
│   │   │       │   └── component/Accessibility（Binning 2层 + Worker + BinningColors）+ HelpDialog×6
│   │   │       ├── demo/page1/
│   │   │       └── index.vue / index2.vue / index3.vue
│   │   ├── admin/                   # RuoYi 后台：App/main + permission + router + settings + store/4
│   │   │   ├── layout/              # Sidebar/Navbar/TagsView/AppMain/Settings
│   │   │   ├── styles/（10 scss）
│   │   │   ├── components/          # Pagination/Image/File/Dict/Editor/Hamburger/Crontab… 23 套
│   │   │   └── views/（dashboard + system/6 + monitor/7 + tool/3 + error/2 + login/register/redirect）
│   │   ├── feedback/                # 问题反馈：App/main/router + 3 视图 + CommentItem
│   │   ├── index/、dh_index/        # 门户 / 大屏
├── .env.development/.env.production/.env.serve
├── babel.config.js、jsconfig.json、vue.config.js（devServer proxy 指向后端）
├── STRUCTURE.md、LAYER_HEIGHT.md   # 架构与图层高度说明文档
├── README.back.md / README.md
└── package.json
```

> 代码块外的关键配置文件：[.env.development](./.env.development) / [.env.production](./.env.production) / [.env.serve](./.env.serve)、[babel.config.js](./babel.config.js)、[jsconfig.json](./jsconfig.json)、[vue.config.js](./vue.config.js)、[STRUCTURE.md](./STRUCTURE.md)、[LAYER_HEIGHT.md](./LAYER_HEIGHT.md)、[README.back.md](./README.back.md)、[package.json](./package.json)、[pages/admin/styles](./src/pages/admin/styles/)、[pages/admin/components](./src/pages/admin/components/)

---

## 安装与运行

```sh
# 安装依赖
npm install

# 本地开发（开发模式）
npm run dev          # 或 npm run serve

# 打包（Spring Boot static 目录用，输出 ./bus_route_correction_dist）
npm run build

# 打包 serve 模式（.env.serve）
npm run build:serve
```

### 本地调试代理
[vue.config.js](./vue.config.js) `devServer.proxy.target` 改为后端地址（如 `http://localhost:1234`），再重新 `npm run serve`。

### Node 要求
- Node 16+（实测 Node 18/20 兼容）
- Vue 2.7 + Three 0.148 / 与 Vue 3 不兼容

### 默认地图 & 底图配置
[public/static/js/config.js](./public/static/js/config.js) 数组第 0 项为默认样式；右上角 NewClock → MapStyle 可切换。

### 坐标系
前端统一 EPSG:3857 墨卡托；后端 MATSim 坐标系需在运行输出中明确标注，以便自动转换。

---

## 安全性 & 二次开发
- 按钮级权限：`hasPermi` / `hasRole` 指令（admin 入口）
- 密码加密：JSEncrypt（RSA）+ Cookie（js-cookie HttpOnly 需后端配合）
- 开发潜在问题 → 点击页面右下 NewClock → Bug 图标，或 systemEvaluation/planAdjustment 页面的 ? 按钮直接提意见单。
- 架构/图层分层约定：详见 [STRUCTURE.md](./STRUCTURE.md) 与 [LAYER_HEIGHT.md](./LAYER_HEIGHT.md)。
