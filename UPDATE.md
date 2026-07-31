# Genie Studio 审核监听器 维护文档

## 一、代码结构

```

├── 初始化阶段

│   ├── 防重复加载（killDuplicatePanels）

│   ├── 持久化数据读取（GM_getValue）

│   ├── Token 自动获取（localStorage）

│   ├── CSS 样式注入（含工具栏控件样式）

│   ├── DOM 面板构建（悬浮窗 + 设置页）

│   └── 事件监听器绑定（拖拽、双击、按钮）

├── 标注成功监听（MutationObserver → .el-message--success）

├── 定时扫描（scanAll，间隔由 settings.interval 决定）

│   ├── 获取 Task 列表（getAllTasks）

│   ├── 筛选目标 Task（hasScreeningPending）

│   ├── 并发处理

│   │   ├── 获取 Job 列表（getJobs）

│   │   ├── 筛选待审核/返工 Job

│   │   ├── 获取 Episode 列表（getEpisodes）

│   │   └── 逐条判断并加入面板

│   ├── 异步更新预览按钮（updatePreviewButton + previewCache）

│   └── 清理已消失数据

├── 审核页工具栏控件

│   ├── 页面检测（isCheckPage）

│   ├── 控件注入/移除（injectHeaderControls / removeHeaderControls）

│   ├── 监听注入时机（MutationObserver + 路由劫持）

│   └── 预览按钮状态同步（updateToolbarPreviewBtn）

├── 面板交互

│   ├── 标签页切换

│   ├── 开始/停止按钮

│   ├── Turbo 开关

│   ├── 设置按钮与设置页面

│   ├── 最小化/关闭

│   └── 用户信息展示

└── 全局初始化

    └── 延迟获取当前用户信息（/user/current）

```

## 二、核心逻辑

### 1. 待审核数据筛选

```javascript

ep.status === 'not_check'

```

### 2. 返工数据筛选

```javascript

function isReworkEpisode(ep) {

    // 1. 找到最后一条验收驳回记录（acceptance + failed + reject）

    // 2. 检查驳回之前是否有当前用户的 screening success 记录

    // 3. 检查驳回之后是否有任何人重新处理（screening review/success 或 acceptance transition）

    // 满足三个条件才视为待返工

}

```

当前用户通过 `window.__auditMonitorUsername` 获取，初始化时从 `/user/current` 取得 `username`，失败时回退为 `'unknown_user'`。

### 3. 预览链接获取（异步缓存）

```javascript

function fetchPreviewUrl(taskId, jobId) {

    // 检查缓存

    // 请求 /task/job/assignment/stat?job_id=xxx

    // 取 list[0].assignment_id 和 display_name

    // 拼接 preview 链接

    // 存入缓存并返回

}

```

卡片创建时不等待此结果，通过 `updatePreviewButton` 异步更新按钮。审核页工具栏控件在注入时立即异步获取，并通过 `updateToolbarPreviewBtn` 更新按钮状态。

### 4. 并发优化

```javascript

const taskPromises = targetTasks.map(task => (async () => {

    const jobs = await getJobs(task.id);

    // 合并去重需要获取 Episode 的 Job

    const jobEpisodesList = await Promise.all(

        needEpisodesJobs.map(job => getEpisodes(task.id, job.id))

    );

    // 处理每个 Job 的 Episode...

}));

await Promise.all(taskPromises);

```

多个 Task 并行处理，每个 Task 内的 Job 也并行获取 Episode。

### 5. 日统计

- **完成量**：监听 `.el-message--success`，累加计数

- **有效时长**：从 URL 提取 Episode ID，请求 `/review/data/{id}` 获取 `data.max` 帧数，按 30 帧/秒换算

## 三、接口依赖

| 接口 | 方法 | 用途 |

|------|------|------|

| `/collect/tasks` | GET | 获取 Task 列表（含 `episode_stage_stats`） |

| `/collect/task/job?task_id=` | GET | 获取 Job 列表（含 `not_check_count`、`review_result_count`、`task_resources`） |

| `/collect/tasks/{id}/jobs/{id}/episodes` | GET | 获取 Episode 列表（含 `stage_workflow`、`status`） |

| `/collect/review/data/{id}` | GET | 获取 Episode 帧数数据 |

| `/collect/task/job/assignment/stat?job_id=` | GET | 获取分配 ID 和采集员名字（用于预览链接） |

| `/user/current` | GET | 获取当前登录用户信息 |

## 四、持久化存储

| Key | 类型 | 说明 |

|-----|------|------|

| `audit_monitor_settings` | Object | 全局设置（刷新间隔、通知开关、显示字段） |

| `audit_done_count_{date}` | Number | 今日审核完成数量 |

| `audit_done_frames_{date}` | Number | 今日累计帧数 |

日期格式为 `toLocaleDateString()`。

## 五、常见维护场景

**修改扫描间隔默认值**  

修改 `defaultSettings.interval` 的初始值。

**修改当前用户默认值**  

在 `/user/current` 请求失败的回退逻辑中修改 `'unknown_user'`（位于 `setTimeout` 内的初始化部分）。

**调整 Turbo 最大打开数**  

修改常量 `MAX_TURBO_OPENS`。

**修改返工判断条件**  

编辑 `isReworkEpisode` 函数，改变阶段、状态、操作人的匹配逻辑。

**添加新的数据源**  

参考 `scanAll` 函数结构，新增类似 `serverNewDataKeys` 集合和相应的卡片创建逻辑。

**调试模式**  

在 `scanAll` 中添加 `console.log` 输出中间变量；或直接在控制台调用 `scanAll()` 查看返回结果。

## 六、版本历史

| 版本 | 主要变更 |

|------|----------|

| 1.0 - 4.x | 基础监听、悬浮窗、Turbo、返工、统计 |

| 5.x | 并发优化、设置页面、预览按钮、性能提升 |

| 6.0.5 beta | 审核页工具栏集成（每日统计+第一帧按钮）、悬浮窗自动隐藏、样式统一、通知开关、面板初始最小化、关闭按钮等 |
