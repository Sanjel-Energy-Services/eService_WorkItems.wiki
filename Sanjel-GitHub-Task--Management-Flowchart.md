`GitHub 使用的几点注意事项`

<html>
<body>
<!--StartFragment--><h1 data-start="147" data-end="167">🧭 GitHub 任务管理规范</h1>
<p data-start="168" data-end="205"><strong data-start="168" data-end="205">GitHub Task Management Guidelines</strong></p>
<hr data-start="207" data-end="210">
<h2 data-start="212" data-end="240">📘 目录 | Table of Contents</h2>
<ol data-start="241" data-end="783">
<li data-start="241" data-end="331">
<p data-start="244" data-end="331"><a data-start="244" data-end="329" class="decorated-link" rel="noopener" href="#%E4%B8%80-%E4%BB%BB%E5%8A%A1%E5%88%9B%E5%BB%BA%E4%B8%8E%E5%88%86%E7%B1%BB--task-creation--classification">任务创建与分类 | Task Creation &amp; Classification<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="332" data-end="426">
<p data-start="335" data-end="426"><a data-start="335" data-end="424" class="decorated-link" rel="noopener" href="#%E4%BA%8C-%E5%BC%80%E5%8F%91%E4%B8%8E%E6%B5%8B%E8%AF%95%E7%AE%A1%E7%90%86--development--testing-management">开发与测试管理 | Development &amp; Testing Management<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="427" data-end="529">
<p data-start="430" data-end="529"><a data-start="430" data-end="527" class="decorated-link" rel="noopener" href="#%E4%B8%89-%E5%B7%A5%E6%97%B6%E4%B8%8E%E5%91%A8%E6%9C%9F%E7%AE%A1%E7%90%86--time-tracking--iteration-management">工时与周期管理 | Time Tracking &amp; Iteration Management<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="530" data-end="630">
<p data-start="533" data-end="630"><a data-start="533" data-end="628" class="decorated-link" rel="noopener" href="#%E5%9B%9B-%E6%B2%9F%E9%80%9A%E4%B8%8E%E4%BA%8B%E5%8A%A1%E4%BB%BB%E5%8A%A1--communication--miscellaneous-tasks">沟通与事务任务 | Communication &amp; Miscellaneous Tasks<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="631" data-end="694">
<p data-start="634" data-end="694"><a data-start="634" data-end="692" class="decorated-link" rel="noopener" href="#%E4%BA%94-%E4%BB%BB%E5%8A%A1%E6%B5%81%E8%BD%AC%E6%B5%81%E7%A8%8B%E5%9B%BE--workflow-diagram">任务流转流程图 | Workflow Diagram<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>

</ol>
<hr data-start="785" data-end="788">
<h2 data-start="790" data-end="835">一、任务创建与分类 | Task Creation &amp; Classification</h2>
<h3 data-start="837" data-end="856">1️⃣ 正确的代码仓库归属</h3>
<p data-start="857" data-end="884"><strong data-start="857" data-end="882">Repository Assignment</strong></p>
<ul data-start="885" data-end="976">
<li data-start="885" data-end="923">
<p data-start="887" data-end="923">创建新任务前，请确认其归属于正确的代码仓库（Repository）。</p>
</li>
<li data-start="924" data-end="946">
<p data-start="926" data-end="946">新任务默认分类为 <strong data-start="935" data-end="943">Task</strong>。</p>
</li>
<li data-start="947" data-end="976">
<p data-start="949" data-end="976">若为跨模块任务，请在任务描述中说明涉及的仓库范围。</p>
</li>
</ul>
<blockquote data-start="978" data-end="1141">
<p data-start="980" data-end="1141">✅ <em data-start="982" data-end="1141">When creating a new task, ensure it belongs to the correct repository.<br data-start="1053" data-end="1056">
Default category is “Task”. For cross-module work, specify all related repositories.</em></p>
</blockquote>
<hr data-start="1143" data-end="1146">
<h3 data-start="1148" data-end="1166">2️⃣ 任务与分支的关系</h3>
<p data-start="1167" data-end="1199"><strong data-start="1167" data-end="1197">Branch-Based Task Creation</strong></p>
<ul data-start="1200" data-end="1273">
<li data-start="1200" data-end="1224">
<p data-start="1202" data-end="1224">仅在 <strong data-start="1205" data-end="1215">需要新建分支</strong> 时创建任务。</p>
</li>
<li data-start="1225" data-end="1273">
<p data-start="1227" data-end="1273">子任务（Subtask）应从主任务（Parent Task）中创建，以自动建立依赖关系。</p>
</li>
</ul>
<blockquote data-start="1275" data-end="1420">
<p data-start="1277" data-end="1420">✅ <em data-start="1279" data-end="1420">Create a task only when a new branch is required.<br data-start="1329" data-end="1332">
Subtasks should be created under their parent tasks to automatically link dependencies.</em></p>
</blockquote>
<hr data-start="1422" data-end="1425">
<h3 data-start="1427" data-end="1443">3️⃣ 需求分析阶段</h3>
<p data-start="1444" data-end="1475"><strong data-start="1444" data-end="1473">Preliminary Analysis Work</strong></p>
<ul data-start="1476" data-end="1560">
<li data-start="1476" data-end="1494">
<p data-start="1478" data-end="1494">需求分析无需单独创建子任务。</p>
</li>
<li data-start="1495" data-end="1511">
<p data-start="1497" data-end="1511">工时直接记录到主任务下。</p>
</li>
<li data-start="1512" data-end="1560">
<p data-start="1514" data-end="1560">若主任务转为 <strong data-start="1521" data-end="1538">Summary（汇总任务）</strong>，请将原工时转移到首个子任务并备注说明。</p>
</li>
</ul>
<blockquote data-start="1562" data-end="1783">
<p data-start="1564" data-end="1783">✅ <em data-start="1566" data-end="1783">No need for separate subtasks during preliminary analysis.<br data-start="1625" data-end="1628">
Track analysis time directly under the parent task.<br data-start="1679" data-end="1682">
If the parent becomes a “Summary Task”, move time logs to the first subtask and document the change.</em></p>
</blockquote>
<hr data-start="1785" data-end="1788">
<h2 data-start="1790" data-end="1837">二、开发与测试管理 | Development &amp; Testing Management</h2>
<h3 data-start="1839" data-end="1855">4️⃣ 测试案例引用</h3>
<p data-start="1856" data-end="1877"><strong data-start="1856" data-end="1875">Test Case Links</strong></p>
<ul data-start="1878" data-end="1926">
<li data-start="1878" data-end="1926">
<p data-start="1880" data-end="1926">所有相关测试用例链接（如文档、系统用例）应列在主任务下，方便开发人员理解需求与执行测试。</p>
</li>
</ul>
<blockquote data-start="1928" data-end="2036">
<p data-start="1930" data-end="2036">✅ <em data-start="1932" data-end="2036">List all related test case links under the parent task for developers to understand and execute tests.</em></p>
</blockquote>
<hr data-start="2038" data-end="2041">
<h3 data-start="2043" data-end="2059">5️⃣ 任务状态流转</h3>
<p data-start="2060" data-end="2084"><strong data-start="2060" data-end="2084">Task Status Workflow</strong></p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
<!--StartFragment-->
 <html><head></head><body>
阶段 | 状态 | 说明
-- | -- | --
📊待领取 |  Plan /To Do / Backlog | ⏩任务已创建，待执行
🔁进行中 | In Progress | ⏩开始执行开发或分析
🧩审核中 | InReview| ⏩提交 PR 后进入待审核阶段
🧪提交测试 | Test | ⏩ PR 审核通过后进入测试阶段
✅完成验收 | Done| 🚀测试通过，任务完成
</body></html>
<!--EndFragment-->

</div></div>
<blockquote data-start="2302" data-end="2380">
<p data-start="2304" data-end="2380">✅ <em data-start="2306" data-end="2380">Update task status as you progress: To Do → In Progress → Test → Closed.</em></p>
</blockquote>
<hr data-start="2382" data-end="2385">
<h3 data-start="2387" data-end="2406">6️⃣ 测试执行与缺陷处理</h3>
<p data-start="2407" data-end="2440"><strong data-start="2407" data-end="2440">Test Execution &amp; Bug Handling</strong></p>
<ul data-start="2441" data-end="2541">
<li data-start="2441" data-end="2490">
<p data-start="2443" data-end="2490">每个主任务下可建立 <strong data-start="2453" data-end="2475">Test Execution 子任务</strong>，用于记录测试工时与结果。</p>
</li>
<li data-start="2491" data-end="2541">
<p data-start="2493" data-end="2541">若测试失败，需将主任务状态改回 <code data-start="2525" data-end="2538">In Progress</code>。</p>
</li>
</ul>
<blockquote data-start="2543" data-end="2704">
<p data-start="2545" data-end="2704">✅ <em data-start="2547" data-end="2704">Create a “Test Execution” subtask to log test time and notes.<br data-start="2609" data-end="2612">
If a test fails,revert the parent task status to <code data-start="2689" data-end="2702">In Progress</code>.</em></p>
</blockquote>
<hr data-start="2706" data-end="2709">
<h2 data-start="2711" data-end="2762">三、工时与周期管理 | Time Tracking &amp; Iteration Management</h2>
<h3 data-start="2764" data-end="2783">7️⃣ 跨月未完成任务处理</h3>
<p data-start="2784" data-end="2819"><strong data-start="2784" data-end="2819">Carry-Over Tasks Between Months</strong></p>
<ul data-start="2820" data-end="2959">
<li data-start="2820" data-end="2959">
<p data-start="2822" data-end="2834">若任务未在当月完成：</p>
<ol data-start="2837" data-end="2959">
<li data-start="2837" data-end="2869">
<p data-start="2840" data-end="2869">创建工时记录子任务（如 <code data-start="2852" data-end="2865">#168 9月工时记录</code>）。</p>
</li>
<li data-start="2872" data-end="2893">
<p data-start="2875" data-end="2893">将当月的实际工时迁移至该子任务。</p>
</li>
<li data-start="2896" data-end="2923">
<p data-start="2899" data-end="2923">将该子任务改为 <code data-start="2907" data-end="2917">Overhead</code> 状态。</p>
</li>
<li data-start="2926" data-end="2959">
<p data-start="2929" data-end="2959">修改主任务 Iteration 为下月迭代，并重新预估工时。</p>
</li>
</ol>
</li>
</ul>
<blockquote data-start="2961" data-end="3117">
<p data-start="2963" data-end="3117">✅ <em data-start="2965" data-end="3117">For unfinished monthly tasks, create a time record subtask, move logged hours there, set it to “Overhead”, and reset the iteration for the next month.</em></p>
</blockquote>
<hr data-start="3119" data-end="3122">
<h2 data-start="3124" data-end="3174">四、沟通与事务任务 | Communication &amp; Miscellaneous Tasks</h2>
<h3 data-start="3176" data-end="3193">8️⃣ 沟通与反馈记录</h3>
<p data-start="3194" data-end="3217"><strong data-start="3194" data-end="3217">Comments &amp; Feedback</strong></p>
<ul data-start="3218" data-end="3288">
<li data-start="3218" data-end="3262">
<p data-start="3220" data-end="3262">所有需求沟通、测试反馈、会议结论应在任务下以 <strong data-start="3243" data-end="3254">Comment</strong> 形式记录。</p>
</li>
<li data-start="3263" data-end="3288">
<p data-start="3265" data-end="3288">使用 <code data-start="3268" data-end="3271">@</code> 通知相关人员，保持信息透明。</p>
</li>
</ul>
<blockquote data-start="3290" data-end="3395">
<p data-start="3292" data-end="3395">✅ <em data-start="3294" data-end="3395">All discussions and feedback should be documented in task comments with @mentions for stakeholders.</em></p>
</blockquote>
<hr data-start="3397" data-end="3400">
<h3 data-start="3402" data-end="3423">9️⃣ 事务性任务（Misc）</h3>
<p data-start="3424" data-end="3447"><strong data-start="3424" data-end="3447">Miscellaneous Tasks</strong></p>
<ul data-start="3448" data-end="3514">
<li data-start="3448" data-end="3514">
<p data-start="3450" data-end="3514">对于不关联代码仓库的事务性工作，在 <code data-start="3468" data-end="3478">Overhead</code> 看板中建立 <strong data-start="3485" data-end="3499">Draft 事务任务</strong>，类型选为 <code data-start="3505" data-end="3511">Misc</code>。</p>
</li>
</ul>
<blockquote data-start="3516" data-end="3607">
<p data-start="3518" data-end="3607">✅ <em data-start="3520" data-end="3607">For non-code-related administrative work, create a “Misc” task in the Overhead board.</em></p>
</blockquote>
<hr data-start="3609" data-end="3612">
<h3 data-start="3614" data-end="3633">🔟 模型与代码库发布管理</h3>
<p data-start="3634" data-end="3662"><strong data-start="3634" data-end="3662">Model &amp; Codebase Updates</strong></p>
<ul data-start="3663" data-end="3709">
<li data-start="3663" data-end="3709">
<p data-start="3665" data-end="3709">模型变动或代码库版本发布，应在所属主任务下创建子任务，并在主任务中回贴通知相关人员。</p>
</li>
</ul>
<blockquote data-start="3711" data-end="3836">
<p data-start="3713" data-end="3836">✅ <em data-start="3715" data-end="3836">For model or repository updates, create subtasks under the parent task and post a reply to notify all relevant members.</em></p>
</blockquote>
<hr data-start="3838" data-end="3841">
<h2 data-start="3843" data-end="3874">五、任务流转流程图 | Workflow Diagram</h2>
<pre class="overflow-visible!" data-start="3876" data-end="4822"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-mermaid"><span>  
   
```mermaid
  flowchart TD
    classDef repo fill:#e0f7fa,stroke:#00838f,stroke-width:1px,color:#000,font-weight:bold
    classDef task fill:#fff3cd,stroke:#ffcc00,stroke-width:1px,color:#000
    classDef dev fill:#d4edda,stroke:#155724,stroke-width:1px,color:#000
    classDef test fill:#f8d7da,stroke:#721c24,stroke-width:1px,color:#000
    classDef misc fill:#e2e3e5,stroke:#6c757d,stroke-width:1px,color:#000

    A[📁 创建任务<br>注意选择仓库]:::repo
    B[🧩 创建主任务Task<br>仅当需创建新分支时]:::task
    C[🔧 需求分析<br>不用创建子任务记录工时]:::task
    D[🚧 开发中<br>状态: In Progress]:::dev
    E[💾 提交PR<br>状态改为 InReview 并 @Reviewer]:::dev
    L[💾 审查通过<br>状态改为 Test 并 @Tester]:::dev
    F[🧪 测试执行子任务<br>记录工时/结果]:::test
    G[🐞 测试失败→<br>退回 In Progress]:::test
    H[✅ 测试通过→态改为Done 关闭任务或客户验收]:::test
    I[📊 跨月工时迁移<br>创建Overhead子任务]:::misc
    J[💬 沟通反馈<br>Comment @相关人]:::misc
    K[🧱 模型/代码库更新<br>在主任务下建立子任务]:::misc

    A --> B --> C --> D --> E --> L --> F
    F --> G
    F --> H
    D --> I
    D --> J
    G --> D
    D --> K
    I --> D
    J --> D
    K --> D
```
</span></code></div></div></pre>
<!--EndFragment-->
</body>
</html>


# GitHub Monthly Daily Standup Task Management Flowchart
```mermaid
graph TD
    A[On the 1st of each month, create a monthly stand-up meeting ticket e.g., Feb 2025 meetings] --> B[Fill in the ticket details: Iteration, Estimate Hours , Remain Hours, Category as Misc]
    B --> C{Attend daily stand-up meetings}
    C -- Not attending --> J[No need to log work hours or task details]
    J -- Next day --> C{Attend daily stand-up meetings}
    C -- Attending --> D[What was completed yesterday?]
    C -- Attending --> E[What is planned for today?]
    C -- Attending --> F[Any issues or blockers?]
    D --> G[Log work hours and discussion details after the stand-up meeting]
    E --> G[Log work hours and discussion details after the stand-up meeting]
    F --> G[Log work hours and discussion details after the stand-up meeting]
    G --> H{End stand-up meeting}
    G --> C{Attend daily stand-up meetings}
    H --> I[Monthly ticket cleanup]
```

#  GitHub Pull Request Process Flowchart
```mermaid
flowchart TD
    A[Create a branch for your task] --> B[Name branch with meaningful name, e.g., '123-fix-for-wrong-header-on-scheduler']
    B --> C[Implement changes in your branch]
    C --> D[Add task note to 'ReleaseNotes']
    D --> E[Create a pull request on GitHub targeting the correct branch]
    E --> F[Add reviewers in the top right section]
    F --> G[Add task to Development section or write 'closes #<task_num>']
    G --> H[PR triggers build and tests automatically]
    H --> I{Are tests passing and code reviewed?}
    I -->|Yes| J{Is PR from 'release' to 'develop'?}
    J -->|Yes| K[Plain Merge to keep history consistent]
    J -->|No| L[Squash and Merge if multiple commits]
    K --> M[Delete your branch after merging]
    L --> M
    I -->|No| N{Are there reviewer comments?}
    N -->|Yes| O[Fix comments in your branch and push changes]
    O --> H
    N -->|No| P{Are tests failing?}
    P -->|Yes| Q[Fix tests or implementation]
    Q --> H
    P -->|No| J
    M --> R[Merge to develop/release triggers build and deploy to Dev/Pre-UAT]
    R --> S[Additional actions needed for Test/UAT deployment]
```
#  GitHub Pull Request Process Flowchart(中文)
```mermaid
flowchart TD
    A[创建任务分支] --> B[为分支命名，例如 '123-fix-for-wrong-header-on-scheduler']
    B --> C[在分支中实现更改]
    C --> D[在 'ReleaseNotes' 中添加任务备注]
    D --> E[在 GitHub 上创建 Pull Request PR，目标分支根据任务目的选择]
    E --> F[在 PR 右上角添加评审人]
    F --> G[在 Development 部分添加任务或写 'closes #<任务编号>']
    G --> H[PR 自动触发构建和测试]
    H --> I{测试通过且代码评审完成了吗？}
    I -->|是| J{PR 是从 'release' 合并到 'develop' 吗？}
    J -->|是| K[使用 Plain Merge 保持历史一致性]
    J -->|否| L[如果有多个提交，使用 Squash and Merge]
    K --> M[合并后删除分支]
    L --> M
    I -->|否| N{有评审人评论需要修复吗？}
    N -->|是| O[在分支中修复评论并推送更改]
    O --> H
    N -->|否| P{测试失败了吗？}
    P -->|是| Q[修复测试或调整实现]
    Q --> H
    P -->|否| J
    M --> R[合并到 develop/release 分支会触发构建并部署到 Dev/Pre-UAT 环境]
    R --> S[部署到 Test/UAT 环境需要额外操作]
```
#  GitHub Release Process Flowchart
```mermaid
flowchart TD
    A[Deploy to Pre-UAT] --> B[Team validation of Pre-UAT]
    B --> C{Is Pre-UAT validated?}
    C -->|Yes| D[Deploy to UAT via GitHub Action]
    C -->|No| Z[Fix issues and re-deploy to Pre-UAT]
    D --> E[Inform Sanjel Team that UAT has been updated]
    E --> F[Send email with version number]
    F --> G[Update ReleaseData.cs and pipeline version variables for next release]
    G --> H[Get current release build number and date from GitHub]
    H --> I[Update Components/ReleaseNotes]
    I --> J[Copy current release and paste below itself]
    J --> K[Update Version and Date]
    K --> L[Remove Items from topmost Release]
    L --> M{Is UAT validated?}
    M -->|Yes| N[Deploy to Staging via GitHub Action]
    M -->|No| Z
    N --> O[Create tag off of release e.g., 1.1.0]
    O --> P[Inform Sanjel Team that Staging is ready for smoke testing]
    P --> Q{Is smoke testing done?}
    Q -->|Yes| R[Arrange 5-minute outage for production deployment]
    Q -->|No| Z
    R --> S[Deploy to Production via GitHub Action]
    S --> T[Inform Sanjel Team that deployment to Production is complete]
    T --> U[Merge release branch into main]
    U --> V[Create release in GitHub and associate with git tag]
    V --> W[Copy action artifact to release]
    W --> X[Merge main into release]
    X --> Y[Merge release into develop]
```
# GitHub Release Process Flowchart(中文)
```mermaid
flowchart TD
    A[部署到 Pre-UAT] --> B[团队验证 Pre-UAT]
    B --> C{Pre-UAT 是否通过验证？}
    C -->|是| D[通过 GitHub Action 部署到 UAT]
    C -->|否| Z[修复问题并重新部署到 Pre-UAT]
    D --> E[通知 Sanjel 团队 UAT 已更新]
    E --> F[发送包含版本号的邮件]
    F --> G[更新 ReleaseData.cs 和流水线版本变量]
    G --> H[从 GitHub 获取当前 Release 构建号和日期]
    H --> I[更新 Components/ReleaseNotes/ReleaseData.cs]
    I --> J[复制当前 Release 并粘贴到下方]
    J --> K[更新版本号和日期]
    K --> L[移除顶部 Release 的内容]
    L --> M{UAT 是否通过验证？}
    M -->|是| N[通过 GitHub Action 部署到 Staging]
    M -->|否| Z
    N --> O[从 Release 分支创建标签 例如 1.1.0]
    O --> P[通知 Sanjel 团队 Staging 已准备好进行冒烟测试]
    P --> Q{冒烟测试是否完成？}
    Q -->|是| R[安排 5 分钟停机时间以部署到生产环境]
    Q -->|否| Z
    R --> S[通过 GitHub Action 部署到生产环境]
    S --> T[通知 Sanjel 团队生产环境部署已完成]
    T --> U[将 Release 分支合并到 main]
    U --> V[在 GitHub 中创建 Release 并关联 Git 标签]
    V --> W[将构建产物复制到 Release]
    W --> X[将 main 合并到 release]
    X --> Y[将 release 合并到 develop]
```