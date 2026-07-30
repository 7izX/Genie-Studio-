# 维护文档

## 一、代码结构

```Plain Text
├── 初始化阶段
│   ├── 防重复加载（killDuplicatePanels）
│   ├── 持久化数据读取（GM_getValue）
│   ├── Token 自动获取（localStorage）
│   ├── CSS 样式注入
│   ├── DOM 面板构建
│   └── 事件监听器绑定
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
├── 面板交互
│   ├── 标签页切换
│   ├── 开始/停止按钮
│   ├── Turbo 开关
│   ├── 设置按钮与设置页面
│   └── 最小化
└── 全局初始化
    └── 获取当前用户信息（/user/current）
```

## 二、核心逻辑

### 1\. 待审核数据筛选

```javascript
ep.status === 'not_check'
```

直接通过 Episode 的 status 字段判断。

### 2\. 返工数据筛选

```javascript
function isReworkEpisode(ep) {
    // 1. 找到最后一条验收驳回记录（acceptance + failed + reject）
    // 2. 检查驳回之前是否有当前用户的 screening success 记录
    // 3. 检查驳回之后是否有任何人重新处理（screening review/success 或 acceptance transition）
    // 满足三个条件才视为待返工
}
```

当前用户通过 window\.\_\_auditMonitorUsername 获取，初始化时从 /user/current 取得 username，失败时回退为 'yaozhuoxi'。

### 3\. 预览链接获取（异步缓存）

```javascript
function fetchPreviewUrl(taskId, jobId) {
    // 检查缓存
    // 请求 /task/job/assignment/stat?job_id=xxx
    // 取 list[0].assignment_id 和 display_name
    // 拼接 preview 链接
    // 存入缓存并返回
}
```

卡片创建时不等待此结果，通过 updatePreviewButton 异步更新按钮。

### 4\. 并发优化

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

### 5\. 日统计

完成量：监听 \.el\-message\-\-success，累加计数

有效时长：从 URL 提取 Episode ID，请求 /review/data/\{id\} 获取 data\.max 帧数，按 30 帧/秒换算

## 三、接口依赖

|接口|方法|用途|
|---|---|---|
|/collect/tasks|GET|获取 Task 列表（含 episode\_stage\_stats）|
|/collect/task/job?task\_id=|GET|获取 Job 列表（含 not\_check\_count、review\_result\_count、task\_resources）|
|/collect/tasks/\{id\}/jobs/\{id\}/episodes|GET|获取 Episode 列表（含 stage\_workflow、status）|
|/collect/review/data/\{id\}|GET|获取 Episode 帧数数据|
|/collect/task/job/assignment/stat?job\_id=|GET|获取分配ID和采集员名字（用于预览链接）|
|/user/current|GET|获取当前登录用户信息|

## 四、持久化存储

|Key|类型|说明|
|---|---|---|
|audit\_monitor\_settings|Object|全局设置（刷新间隔、显示字段）|
|audit\_done\_count\_\{date\}|Number|今日审核完成数量|
|audit\_done\_frames\_\{date\}|Number|今日累计帧数|

使用 GM\_setValue / GM\_getValue 存储，日期格式为 toLocaleDateString\(\) 结果。

## 五、常见维护场景

**修改扫描间隔默认值**

修改 defaultSettings\.interval 的初始值。

**修改当前用户默认值**

修改 /user/current 请求失败时的回退值（'yaozhuoxi'）或修改 window\.\_\_auditMonitorUsername 的赋值逻辑。

**调整 Turbo 最大打开数**

修改常量 MAX\_TURBO\_OPENS。

**修改返工判断条件**

直接编辑 isReworkEpisode 函数中的阶段匹配逻辑。

**调试模式**

在 scanAll 中添加 console\.log 打印中间变量，或在浏览器控制台手动调用 scanAll\(\) 观察输出。

## 六、版本历史

|版本|主要变更|
|---|---|
|1\.0|初始版本，基本待审核监听|
|2\.x|增加悬浮窗、直达链接、Turbo 模式|
|3\.x|日统计、返工数据监控|
|4\.x|优化返工筛选逻辑（验收\-前缀、动态用户名）|
|5\.x|并发请求优化速度、精准返工判断、设置页面、预览按钮|
|6\.0|正式版：预览改为查看第一帧，返工页按钮重命名，扫描性能优化，异步预览加载|
