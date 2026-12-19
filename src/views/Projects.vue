<template>
  <div class="min-h-screen bg-gray-900 text-gray-100">
    <section class="py-20 px-4">
      <div class="container mx-auto max-w-6xl">
        <h1 class="text-3xl md:text-4xl font-bold text-center mb-16 bg-clip-text text-transparent bg-gradient-to-r from-blue-400 to-purple-500">
          项目大厅
        </h1>
        <div class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-8">
          <!-- 项目一：分布式即时通讯服务 -->
          <div class="bg-gray-800 rounded-2xl overflow-hidden shadow-lg hover:shadow-xl transition-all duration-300 border border-gray-700 hover:border-fuchsia-500/50 group">
            <div class="h-40 bg-gradient-to-r from-fuchsia-600 to-cyan-700 flex items-center justify-center relative overflow-hidden">
              <div class="text-white text-3xl font-bold z-10">
                Distributed IM
              </div>
              <div class="absolute inset-0 bg-gradient-to-br from-fuchsia-600/30 to-cyan-700/30 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
              <div class="absolute top-0 right-0 w-20 h-20 bg-white/10 backdrop-blur-sm rounded-bl-full"></div>
            </div>
            <div class="p-8">
              <h2 class="text-2xl font-semibold mb-4 group-hover:text-fuchsia-400 transition-colors duration-300">
                分布式即时通讯服务
              </h2>
              <div class="text-gray-400 mb-6 space-y-4">
                <p class="leading-relaxed">
                  基于 Spring Boot、Netty、WebSocket 与 Protobuf 的分布式 IM Server 学习项目，聚焦长连接、多设备会话、可靠投递、消息同步和跨节点实时路由。
                </p>
                <div>
                  <h4 class="font-semibold text-gray-300 mb-2">核心工程亮点：</h4>
                  <ul class="list-disc pl-5 space-y-2">
                    <li>Netty TCP 长连接使用 Protobuf 协议、心跳与 JWT CONNECT 鉴权；浏览器通过 WebSocket JSON 适配复用消息服务</li>
                    <li>以设备粒度维护 Session，通过 connectionId 归属校验避免旧连接断开时误删新连接状态</li>
                    <li>通过 ACK、有限重试、客户端去重与基于 Sequence 的增量同步实现 At-Least-Once 投递与断线恢复</li>
                    <li>Redis 维护在线路由和短期投递状态，RabbitMQ 仅负责跨节点实时转发，MySQL 保存消息事实源</li>
                  </ul>
                </div>
              </div>
              <div class="flex flex-wrap gap-2 mb-6">
                <span class="bg-fuchsia-900/50 text-fuchsia-400 text-xs font-medium px-3 py-1 rounded-full">Spring Boot 3</span>
                <span class="bg-violet-900/50 text-violet-400 text-xs font-medium px-3 py-1 rounded-full">Netty</span>
                <span class="bg-cyan-900/50 text-cyan-400 text-xs font-medium px-3 py-1 rounded-full">WebSocket</span>
                <span class="bg-amber-900/50 text-amber-400 text-xs font-medium px-3 py-1 rounded-full">Protobuf</span>
                <span class="bg-red-900/50 text-red-400 text-xs font-medium px-3 py-1 rounded-full">Redis</span>
                <span class="bg-rose-900/50 text-rose-400 text-xs font-medium px-3 py-1 rounded-full">RabbitMQ</span>
              </div>
              <div class="flex flex-wrap gap-3">
                <router-link
                  to="/project/distributed-im"
                  class="bg-fuchsia-600 hover:bg-fuchsia-700 text-white font-medium py-2 px-4 rounded-lg transition-all duration-300 hover:shadow-lg hover:shadow-fuchsia-600/20 inline-flex items-center gap-2"
                >
                  查看详情
                  <span class="group-hover:translate-x-1 transition-transform duration-300">→</span>
                </router-link>
                <a
                  href="https://github.com/citen-xx/MyWildFireChat"
                  target="_blank"
                  rel="noreferrer"
                  class="bg-gray-700 hover:bg-gray-600 text-white font-medium py-2 px-4 rounded-lg border border-gray-600 transition-all duration-300 inline-flex items-center gap-2"
                >
                  GitHub
                  <span>→</span>
                </a>
              </div>
            </div>
          </div>

          <!-- 项目二：实验室资源预约与库存同步平台 -->
          <div class="bg-gray-800 rounded-2xl overflow-hidden shadow-lg hover:shadow-xl transition-all duration-300 border border-gray-700 hover:border-green-500/50 group">
            <div class="h-40 bg-gradient-to-r from-green-600 to-teal-700 flex items-center justify-center relative overflow-hidden">
              <div class="text-white text-3xl font-bold z-10">
                实验室调度
              </div>
              <div class="absolute inset-0 bg-gradient-to-br from-green-600/30 to-teal-700/30 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
              <div class="absolute top-0 right-0 w-20 h-20 bg-white/10 backdrop-blur-sm rounded-bl-full"></div>
            </div>
            <div class="p-8">
              <h2 class="text-2xl font-semibold mb-4 group-hover:text-green-400 transition-colors duration-300">
                实验室资源预约与库存同步平台
              </h2>
              <div class="text-gray-400 mb-6 space-y-4">
                <p class="leading-relaxed">
                  面向实验室工位、设备和计算节点的预约平台。用户按日期和时间段预约资源，在确认期限内完成确认；未确认预约会自动过期并释放占用。
                </p>
                <div>
                  <h4 class="font-semibold text-gray-300 mb-2">核心工程亮点：</h4>
                  <ul class="list-disc pl-5 space-y-2">
                    <li>通过 Redis Lua 原子校验重复时间段、按分钟容量与预约元数据，并将成功预约写入 Redis Stream</li>
                    <li>使用 Redis Stream 异步落库、Redisson 锁和 MySQL 条件更新处理幂等、竞态与失败补偿</li>
                    <li>采用 RabbitMQ TTL + DLX 处理超时预约，结合发布确认、重发与定时恢复任务兜底</li>
                    <li>由 Gateway 校验 Redis Token 并透传用户身份，WebSocket 在事务提交后推送预约状态</li>
                  </ul>
                </div>
              </div>
              <div class="flex flex-wrap gap-2 mb-6">
                <span class="bg-cyan-900/50 text-cyan-400 text-xs font-medium px-3 py-1 rounded-full">Spring Boot</span>
                <span class="bg-red-900/50 text-red-400 text-xs font-medium px-3 py-1 rounded-full">Gateway + Nacos</span>
                <span class="bg-rose-900/50 text-rose-400 text-xs font-medium px-3 py-1 rounded-full">Redis Stream</span>
                <span class="bg-blue-900/50 text-blue-400 text-xs font-medium px-3 py-1 rounded-full">RabbitMQ TTL + DLX</span>
                <span class="bg-amber-900/50 text-amber-400 text-xs font-medium px-3 py-1 rounded-full">Redisson + Lua</span>
                <span class="bg-emerald-900/50 text-emerald-400 text-xs font-medium px-3 py-1 rounded-full">WebSocket</span>
              </div>
              <div class="flex flex-wrap gap-3">
                <router-link
                  to="/project/order-system"
                  class="bg-green-600 hover:bg-green-700 text-white font-medium py-2 px-4 rounded-lg transition-all duration-300 hover:shadow-lg hover:shadow-green-600/20 inline-flex items-center gap-2"
                >
                  查看详情
                  <span class="group-hover:translate-x-1 transition-transform duration-300">→</span>
                </router-link>
                <a
                  href="https://github.com/citen-xx/citen-Campus-Laboratory-Resource-Allocation"
                  target="_blank"
                  rel="noreferrer"
                  class="bg-gray-700 hover:bg-gray-600 text-white font-medium py-2 px-4 rounded-lg border border-gray-600 transition-all duration-300 inline-flex items-center gap-2"
                >
                  GitHub
                  <span>→</span>
                </a>
              </div>
            </div>
          </div>

          <!-- 项目三：AgentFlow 开源贡献 -->
          <div class="bg-gray-800 rounded-2xl overflow-hidden shadow-lg hover:shadow-xl transition-all duration-300 border border-gray-700 hover:border-emerald-500/50 group">
            <div class="h-40 bg-gradient-to-r from-emerald-600 to-sky-700 flex items-center justify-center relative overflow-hidden">
              <div class="text-white text-3xl font-bold z-10 text-center px-4">
                Open Source PR
              </div>
              <div class="absolute inset-0 bg-gradient-to-br from-emerald-600/30 to-sky-700/30 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
              <div class="absolute top-0 right-0 w-20 h-20 bg-white/10 backdrop-blur-sm rounded-bl-full"></div>
            </div>
            <div class="p-8">
              <h2 class="text-2xl font-semibold mb-4 group-hover:text-emerald-400 transition-colors duration-300">
                AgentFlow 多租户鉴权开源贡献
              </h2>
              <div class="text-gray-400 mb-6 space-y-4">
                <p class="leading-relaxed">
                  向开源多智能体运行时项目 AgentFlow（GitHub 仓库名：HiveMind）提交并合并多租户 API Key 鉴权能力，覆盖 Java API、Python 服务、数据模型与测试。
                </p>
                <div>
                  <h4 class="font-semibold text-gray-300 mb-2">贡献内容：</h4>
                  <ul class="list-disc pl-5 space-y-2">
                    <li>新增可配置的多租户 API Key 鉴权和角色访问控制，保护需要授权的 API 端点</li>
                    <li>为 Agent 与 Run 数据模型增加 tenant_id，并在查询与接口层落实租户隔离</li>
                    <li>同步 Java Spring Boot API、Python FastAPI 服务、数据库迁移、环境变量与接口测试</li>
                    <li>PR #49 已被上游合并，改动涉及 44 个文件，新增 1136 行代码</li>
                  </ul>
                </div>
              </div>
              <div class="flex flex-wrap gap-2 mb-6">
                <span class="bg-emerald-900/50 text-emerald-400 text-xs font-medium px-3 py-1 rounded-full">Spring Boot 3</span>
                <span class="bg-sky-900/50 text-sky-400 text-xs font-medium px-3 py-1 rounded-full">Python Worker</span>
                <span class="bg-violet-900/50 text-violet-400 text-xs font-medium px-3 py-1 rounded-full">Python</span>
                <span class="bg-blue-900/50 text-blue-400 text-xs font-medium px-3 py-1 rounded-full">PostgreSQL</span>
                <span class="bg-red-900/50 text-red-400 text-xs font-medium px-3 py-1 rounded-full">Redis</span>
                <span class="bg-yellow-900/50 text-yellow-400 text-xs font-medium px-3 py-1 rounded-full">Multi-tenant</span>
              </div>
              <div class="flex flex-wrap gap-3">
                <router-link
                  to="/project/agentflow-contribution"
                  class="bg-emerald-600 hover:bg-emerald-700 text-white font-medium py-2 px-4 rounded-lg transition-all duration-300 hover:shadow-lg hover:shadow-emerald-600/20 inline-flex items-center gap-2"
                >
                  查看详情
                  <span class="group-hover:translate-x-1 transition-transform duration-300">→</span>
                </router-link>
                <a
                  href="https://github.com/Emiyaaaaa/HiveMind/pull/49"
                  target="_blank"
                  rel="noreferrer"
                  class="bg-gray-700 hover:bg-gray-600 text-white font-medium py-2 px-4 rounded-lg border border-gray-600 transition-all duration-300 inline-flex items-center gap-2"
                >
                  查看合并 PR
                  <span>→</span>
                </a>
              </div>
            </div>
          </div>

          <!-- 项目四：自动代码修复系统 -->
          <div class="bg-gray-800 rounded-2xl overflow-hidden shadow-lg hover:shadow-xl transition-all duration-300 border border-gray-700 hover:border-indigo-500/50 group">
            <div class="h-40 bg-gradient-to-r from-indigo-600 via-violet-700 to-fuchsia-700 flex items-center justify-center relative overflow-hidden">
              <div class="absolute top-4 left-4 z-20">
                <span class="bg-white/15 backdrop-blur-md text-indigo-100 text-xs font-semibold px-3 py-1 rounded-full border border-white/20 tracking-wide">
                  Agent · Defects4J
                </span>
              </div>
              <div class="text-white text-3xl font-bold z-10 text-center px-4">
                自动代码修复系统
              </div>
              <div class="absolute inset-0 bg-gradient-to-br from-indigo-600/30 to-fuchsia-700/30 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
              <div class="absolute top-0 right-0 w-20 h-20 bg-white/10 backdrop-blur-sm rounded-bl-full"></div>
            </div>
            <div class="p-8">
              <h2 class="text-2xl font-semibold mb-4 group-hover:text-indigo-400 transition-colors duration-300">
                自动代码修复系统
              </h2>
              <div class="text-gray-400 mb-6 space-y-4">
                <p class="leading-relaxed">
                  面向 Java 项目缺陷修复场景设计的自动化代码修复系统，支持源码分析、修复规划、代码修改及自动化测试。
                </p>
                <div>
                  <h4 class="font-semibold text-gray-300 mb-2">核心工程亮点：</h4>
                  <ul class="list-disc pl-5 space-y-2">
                    <li><strong class="text-gray-200">工作流与安全执行：</strong>基于状态驱动的工作流实现代码分析、修复规划、文件修改及自动测试闭环，设计多文件原子化修改、失败回滚、独立工作区隔离及基于执行进度的分阶段动态预算机制，控制异常修改与无效资源消耗。</li>
                    <li><strong class="text-gray-200">任务决策优化：</strong>针对代码定位后持续探索、无法及时形成修复方案的问题，引入基于源码证据的修复规划机制，在 Defects4J 开发集两轮对照实验中，修复成功率由 43.3% 提升至 56.7%，平均 Token 消耗降低约 12%，项目通过 270 项自动化测试。</li>
                  </ul>
                </div>
                <div class="grid grid-cols-3 gap-3 pt-1">
                  <div class="bg-indigo-900/30 border border-indigo-700/30 rounded-lg px-2 py-3 text-center">
                    <div class="text-lg font-bold text-indigo-300">43.3% → 56.7%</div>
                    <div class="text-xs text-gray-500 mt-1">修复成功率</div>
                  </div>
                  <div class="bg-indigo-900/30 border border-indigo-700/30 rounded-lg px-2 py-3 text-center">
                    <div class="text-lg font-bold text-indigo-300">-12%</div>
                    <div class="text-xs text-gray-500 mt-1">平均 Token 消耗</div>
                  </div>
                  <div class="bg-indigo-900/30 border border-indigo-700/30 rounded-lg px-2 py-3 text-center">
                    <div class="text-lg font-bold text-indigo-300">270</div>
                    <div class="text-xs text-gray-500 mt-1">自动化测试通过</div>
                  </div>
                </div>
              </div>
              <div class="flex flex-wrap gap-2 mb-6">
                <span class="bg-indigo-900/50 text-indigo-400 text-xs font-medium px-3 py-1 rounded-full">Python</span>
                <span class="bg-purple-900/50 text-purple-400 text-xs font-medium px-3 py-1 rounded-full">LangGraph</span>
                <span class="bg-cyan-900/50 text-cyan-400 text-xs font-medium px-3 py-1 rounded-full">Tree-sitter</span>
                <span class="bg-blue-900/50 text-blue-400 text-xs font-medium px-3 py-1 rounded-full">Docker</span>
                <span class="bg-red-900/50 text-red-400 text-xs font-medium px-3 py-1 rounded-full">Maven</span>
              </div>
              <div class="flex flex-wrap gap-3">
                <router-link
                  to="/project/agent-code-repair"
                  class="bg-indigo-600 hover:bg-indigo-700 text-white font-medium py-2 px-4 rounded-lg transition-all duration-300 hover:shadow-lg hover:shadow-indigo-600/20 inline-flex items-center gap-2"
                >
                  查看详情
                  <span class="group-hover:translate-x-1 transition-transform duration-300">→</span>
                </router-link>
                <a
                  href="https://github.com/citen-xx/Agent_code_help"
                  target="_blank"
                  rel="noreferrer"
                  class="bg-gray-700 hover:bg-gray-600 text-white font-medium py-2 px-4 rounded-lg border border-gray-600 transition-all duration-300 inline-flex items-center gap-2"
                >
                  GitHub
                  <span>→</span>
                </a>
              </div>
            </div>
          </div>

          <!-- 项目五：校园智能知识库问答平台 -->
          <div class="bg-gray-800 rounded-2xl overflow-hidden shadow-lg hover:shadow-xl transition-all duration-300 border border-gray-700 hover:border-blue-500/50 group">
            <div class="h-40 bg-gradient-to-r from-blue-600 to-purple-700 flex items-center justify-center relative overflow-hidden">
              <div class="text-white text-3xl font-bold z-10">
                校园智能知识库
              </div>
              <div class="absolute inset-0 bg-gradient-to-br from-blue-600/30 to-purple-700/30 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
              <div class="absolute top-0 right-0 w-20 h-20 bg-white/10 backdrop-blur-sm rounded-bl-full"></div>
            </div>
            <div class="p-8">
              <h2 class="text-2xl font-semibold mb-4 group-hover:text-blue-400 transition-colors duration-300">
                校园智能知识库问答平台
              </h2>
              <div class="text-gray-400 mb-6 space-y-4">
                <p class="leading-relaxed">
                  基于 RuoYi-Vue、Spring Boot 3 与独立 Python Agent 构建的校园知识问答和学生个人业务查询平台，覆盖公开知识检索、学生成绩与余额查询、文档管理和流式会话。
                </p>
                <div>
                  <h4 class="font-semibold text-gray-300 mb-2">核心工程亮点：</h4>
                  <ul class="list-disc pl-5 space-y-2">
                    <li>采用 Java 门户与 Python Agent 双服务架构，分离认证、会话、缓存和 RAG 检索、Prompt 组装与模型流式生成职责</li>
                    <li>公开问答通过 Redis 缓存、WebClient 代理与 RediSearch Top-K 检索输出带来源的 SSE 响应</li>
                    <li>学生业务查询由 Java 侧绑定身份并控制工具白名单，Python 不接收或生成学生身份参数</li>
                    <li>使用 Spring AI 建立文件 SHA-256 去重、OSS、Tika 解析、文本切分、Embedding 与 Redis VectorStore 入库链路</li>
                  </ul>
                </div>
              </div>
              <div class="flex flex-wrap gap-2 mb-6">
                <span class="bg-blue-900/50 text-blue-400 text-xs font-medium px-3 py-1 rounded-full">RuoYi-Vue</span>
                <span class="bg-purple-900/50 text-purple-400 text-xs font-medium px-3 py-1 rounded-full">Spring Boot 3</span>
                <span class="bg-red-900/50 text-red-400 text-xs font-medium px-3 py-1 rounded-full">Python Agent</span>
                <span class="bg-green-900/50 text-green-400 text-xs font-medium px-3 py-1 rounded-full">Redis Stack</span>
                <span class="bg-sky-900/50 text-sky-400 text-xs font-medium px-3 py-1 rounded-full">RediSearch</span>
                <span class="bg-indigo-900/50 text-indigo-400 text-xs font-medium px-3 py-1 rounded-full">SSE</span>
              </div>
              <div class="flex flex-wrap gap-3">
                <router-link
                  to="/project/ai-assistant"
                  class="bg-blue-600 hover:bg-blue-700 text-white font-medium py-2 px-4 rounded-lg transition-all duration-300 hover:shadow-lg hover:shadow-blue-600/20 inline-flex items-center gap-2"
                >
                  查看详情
                  <span class="group-hover:translate-x-1 transition-transform duration-300">→</span>
                </router-link>
                <a
                  href="https://github.com/citen-xx/citen-Campus-Intelligent-Knowledge-Base"
                  target="_blank"
                  rel="noreferrer"
                  class="bg-gray-700 hover:bg-gray-600 text-white font-medium py-2 px-4 rounded-lg border border-gray-600 transition-all duration-300 inline-flex items-center gap-2"
                >
                  GitHub
                  <span>→</span>
                </a>
              </div>
            </div>
          </div>

          <!-- 项目六：AI-OJ 智能算法辅助评测系统 -->
          <div class="bg-gray-800 rounded-2xl overflow-hidden shadow-lg hover:shadow-xl transition-all duration-300 border border-gray-700 hover:border-cyan-500/50 group">
            <div class="h-40 bg-gradient-to-r from-cyan-600 via-sky-600 to-indigo-700 flex items-center justify-center relative overflow-hidden">
              <div class="absolute top-4 left-4 z-20">
                <span class="bg-white/15 backdrop-blur-md text-cyan-100 text-xs font-semibold px-3 py-1 rounded-full border border-white/20 tracking-wide">
                  Live on Cloud
                </span>
              </div>
              <div class="text-white text-3xl font-bold z-10 text-center px-4">
                AI-OJ 评测系统
              </div>
              <div class="absolute inset-0 bg-gradient-to-br from-cyan-600/30 to-indigo-700/30 opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
              <div class="absolute top-0 right-0 w-20 h-20 bg-white/10 backdrop-blur-sm rounded-bl-full"></div>
            </div>
            <div class="p-8">
              <h2 class="text-2xl font-semibold mb-4 group-hover:text-cyan-400 transition-colors duration-300">
                AI-OJ 智能算法辅助评测系统
              </h2>
              <div class="text-gray-400 mb-6 space-y-4">
                <p class="leading-relaxed">
                  针对传统 OJ 平台报错信息生硬、缺乏教学引导的痛点，开发并上线集成 LLM 辅助纠错的编程练习平台，实现从代码编写、沙箱安全执行到 AI 启发式辅导的全链路闭环。
                </p>
                <div>
                  <h4 class="font-semibold text-gray-300 mb-2">核心技术亮点：</h4>
                  <ul class="list-disc pl-5 space-y-2">
                    <li>提供题目和测试用例管理，以及 Java / C++ 的简易编译运行与判题能力</li>
                    <li>通过 LangChain4j 对接 DashScope Qwen，基于题目、错误代码和错误输出提供 SSE 流式辅导</li>
                    <li>前端使用 Vue 3、TailwindCSS 与 Monaco Editor 提供代码编辑和判题交互</li>
                    <li>支持 Docker Compose 一键编排，前端可通过 Vercel 将 /api 请求代理至后端</li>
                  </ul>
                </div>
                <p class="text-sm text-cyan-300 break-all">
                  演示地址： http://www.lyhcodexsimplehelper.top
                </p>
              </div>
              <div class="flex flex-wrap gap-2 mb-6">
                <span class="bg-blue-900/50 text-blue-400 text-xs font-medium px-3 py-1 rounded-full">Spring Boot 3</span>
                <span class="bg-emerald-900/50 text-emerald-400 text-xs font-medium px-3 py-1 rounded-full">MyBatis-Plus</span>
                <span class="bg-orange-900/50 text-orange-400 text-xs font-medium px-3 py-1 rounded-full">LangChain4j</span>
                <span class="bg-violet-900/50 text-violet-400 text-xs font-medium px-3 py-1 rounded-full">Qwen 3.7 Plus</span>
                <span class="bg-cyan-900/50 text-cyan-400 text-xs font-medium px-3 py-1 rounded-full">Vue3 + Vite</span>
                <span class="bg-slate-800/70 text-slate-300 text-xs font-medium px-3 py-1 rounded-full">Docker Compose</span>
              </div>
              <div class="flex flex-wrap gap-3">
                <router-link
                  to="/project/ai-oj-sandbox"
                  class="bg-cyan-600 hover:bg-cyan-700 text-white font-medium py-2 px-4 rounded-lg transition-all duration-300 hover:shadow-lg hover:shadow-cyan-600/20 inline-flex items-center gap-2"
                >
                  查看详情
                  <span class="group-hover:translate-x-1 transition-transform duration-300">→</span>
                </router-link>
                <a
                  href="http://www.lyhcodexsimplehelper.top"
                  target="_blank"
                  rel="noreferrer"
                  class="bg-slate-700 hover:bg-slate-600 text-white font-medium py-2 px-4 rounded-lg border border-slate-600 transition-all duration-300 inline-flex items-center gap-2"
                >
                  在线演示
                  <span>↗</span>
                </a>
                <a
                  href="https://github.com/citen-xx/S1mple-code-helping-qwen"
                  target="_blank"
                  rel="noreferrer"
                  class="bg-gray-700 hover:bg-gray-600 text-white font-medium py-2 px-4 rounded-lg border border-gray-600 transition-all duration-300 inline-flex items-center gap-2"
                >
                  GitHub
                  <span>→</span>
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
</script>

<style scoped>
</style>
