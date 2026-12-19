<template>
  <div class="min-h-screen bg-gray-900 text-gray-100">
    <!-- Hero Section -->
    <section class="py-24 px-4">
      <div class="container mx-auto max-w-6xl">
        <div class="flex flex-col lg:flex-row gap-12 items-center">
          <!-- 左侧信息 -->
          <div class="lg:w-1/2">
            <div class="mb-2">
              <span class="bg-blue-600/20 text-blue-400 text-sm font-medium px-3 py-1 rounded-full">
                Java 后端开发实习生
              </span>
            </div>
            <h1 class="text-4xl md:text-6xl font-bold mb-4 bg-clip-text text-transparent bg-gradient-to-r from-blue-400 to-purple-500">
              Hi, 我是刘益华
            </h1>
            <p class="text-xl text-gray-300 mb-8">
              Java 后端 / 全栈 / Agent 方向，聚焦高并发后端、数据库性能治理与 AI 应用落地
            </p>
            <div class="flex flex-wrap gap-4 mb-8">
              <router-link to="/projects" class="bg-blue-600 hover:bg-blue-700 text-white font-medium py-3 px-6 rounded-lg transition-all duration-300 hover:shadow-lg hover:shadow-blue-600/20">
                查看项目
              </router-link>
            </div>
            <div class="flex items-center gap-3">
              <a href="https://github.com/citen-xx" target="_blank" rel="noreferrer" aria-label="GitHub" title="GitHub" class="w-11 h-11 bg-gray-800/80 border border-gray-700 rounded-full flex items-center justify-center text-gray-400 hover:text-blue-400 hover:border-blue-500/50 hover:bg-gray-700 transition-all duration-300">
                <Github :size="19" :stroke-width="1.8" />
              </a>
              <a href="https://lyhpersonweb.top" target="_blank" rel="noreferrer" aria-label="个人网站" title="个人网站" class="w-11 h-11 bg-gray-800/80 border border-gray-700 rounded-full flex items-center justify-center text-gray-400 hover:text-purple-400 hover:border-purple-500/50 hover:bg-gray-700 transition-all duration-300">
                <Globe :size="19" :stroke-width="1.8" />
              </a>
              <a href="mailto:liuyihua2609@163.com" aria-label="邮箱" title="邮箱" class="w-11 h-11 bg-gray-800/80 border border-gray-700 rounded-full flex items-center justify-center text-gray-400 hover:text-emerald-400 hover:border-emerald-500/50 hover:bg-gray-700 transition-all duration-300">
                <Mail :size="19" :stroke-width="1.8" />
              </a>
              <span class="ml-2 text-sm text-gray-500 hidden sm:inline">欢迎交流与探讨</span>
            </div>
          </div>
          
          <!-- 右侧自我介绍 -->
          <div class="lg:w-1/2">
            <div class="bg-gray-800/50 backdrop-blur-sm rounded-2xl p-8 border border-gray-700 hover:border-gray-600 transition-colors">
          <p class="text-gray-300 leading-relaxed">
            三段企业实习经历，覆盖电商供应链 WMS、微服务业务开发与业务系统工单/物流集成，实战于退货入库闭环、MySQL 锁竞争治理与异常工单自动化。GPA 4.5，持有华为云 HCCDP-AI 认证，具备 Spring AI、LangChain4j、RAG 与 Function Calling 应用落地经验，能独立完成从系统设计、核心编码到云端部署的完整交付闭环。
          </p>
              <div class="mt-6 flex flex-wrap gap-2">
                <span class="bg-gray-700/80 text-gray-200 text-xs font-medium px-3 py-1.5 rounded-full">Spring AI / RAG</span>
                <span class="bg-gray-700/80 text-gray-200 text-xs font-medium px-3 py-1.5 rounded-full">MySQL 性能治理</span>
                <span class="bg-gray-700/80 text-gray-200 text-xs font-medium px-3 py-1.5 rounded-full">高并发调度</span>
                <span class="bg-gray-700/80 text-gray-200 text-xs font-medium px-3 py-1.5 rounded-full">Docker Compose</span>
                <span class="bg-gray-700/80 text-gray-200 text-xs font-medium px-3 py-1.5 rounded-full">Vercel / Nginx</span>
              </div>
              <div class="mt-5 flex flex-wrap items-center gap-x-6 gap-y-2 text-sm">
                <a href="https://github.com/citen-xx" target="_blank" rel="noreferrer" class="flex items-center gap-2 text-gray-400 hover:text-blue-400 transition-colors">
                  <span class="font-semibold text-gray-200">citen-xx</span>
                  <span>GitHub</span>
                  <span class="text-gray-500">· 6 个开源仓库</span>
                </a>
                <span class="text-gray-500">Java / 全栈 / Agent</span>
              </div>
              <div class="mt-6 flex items-center gap-2">
                <div class="w-2.5 h-2.5 bg-green-500 rounded-full animate-pulse"></div>
                <span class="text-green-400 text-sm font-medium">目前可接受交流 / 内推机会</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 实习经历区域 -->
    <section id="experience" class="py-20 px-4 bg-gray-800/30 relative overflow-hidden">
      <div class="container mx-auto max-w-6xl relative z-10">
        <div class="text-center mb-16">
          <span class="text-blue-400 text-sm font-semibold tracking-widest uppercase">EXPERIENCE</span>
          <h2 class="text-3xl md:text-4xl font-bold mt-3 mb-4 bg-clip-text text-transparent bg-gradient-to-r from-blue-400 to-purple-500">
            实习经历
          </h2>
          <p class="text-gray-400 max-w-2xl mx-auto">
            从业务工单与物流集成，到电商供应链与微服务治理，在真实业务场景中沉淀后端工程与性能优化能力
          </p>
        </div>

        <div class="relative max-w-4xl mx-auto">
          <!-- 时间轴竖线 -->
          <div class="hidden md:block absolute left-[175px] top-4 bottom-4 w-px bg-gradient-to-b from-blue-500/60 via-purple-500/50 to-cyan-500/40"></div>

          <!-- 实习一：上海美渠科技 -->
          <div class="relative mb-10 md:pl-[220px] group">
            <div class="hidden md:block absolute left-[169px] top-6 w-3 h-3 rounded-full bg-blue-500 ring-4 ring-blue-500/20 group-hover:ring-blue-500/40 transition-all"></div>
            <div class="hidden md:block absolute left-0 top-4 w-36 text-right">
              <div class="text-blue-400 font-bold text-lg">2026.09 - 2026.12</div>
            </div>
            <div class="md:hidden mb-3 text-blue-400 font-bold">2026.09 - 2026.12</div>

            <div class="bg-gray-800/60 backdrop-blur-sm rounded-2xl p-6 md:p-8 border border-gray-700 hover:border-blue-500/50 transition-all duration-300 hover:shadow-lg hover:shadow-blue-500/10">
              <div class="flex flex-wrap items-center justify-between gap-3 mb-5">
                <div>
                  <h3 class="text-xl md:text-2xl font-semibold text-gray-100 group-hover:text-blue-400 transition-colors">上海美渠科技有限公司</h3>
                  <p class="text-blue-400 font-medium mt-1">Java 后端开发实习生</p>
                </div>
                <span class="bg-emerald-900/40 text-emerald-400 text-xs font-medium px-3 py-1.5 rounded-full border border-emerald-700/40">电商供应链 · WMS</span>
              </div>
              <p class="text-gray-300 text-sm leading-relaxed border-l-2 border-blue-500/60 pl-4 mb-6">
                参与跨境电商 ERP/WMS 系统后端开发，涉及商品管理、库存管理、退货入库及第三方电商平台数据同步等核心业务模块。
              </p>
              <ul class="space-y-4">
                <li class="flex gap-3">
                  <span class="text-blue-400 mt-0.5 flex-shrink-0">▸</span>
                  <p class="text-gray-300 text-sm leading-relaxed">
                    <strong class="text-gray-100">跨系统业务开发：</strong>参与 ERP/WMS 接口对接及退货入库流程改造，涉及业务单据创建、库存批次管理、库存流水记录、接口查重及业务状态流转。
                  </p>
                </li>
                <li class="flex gap-3">
                  <span class="text-blue-400 mt-0.5 flex-shrink-0">▸</span>
                  <p class="text-gray-300 text-sm leading-relaxed">
                    <strong class="text-gray-100">数据库性能优化：</strong>参与商品销售统计与库存管理功能开发，针对并发业务场景下的 MySQL 锁竞争、SQL 执行及事务边界问题进行分析与优化。
                  </p>
                </li>
                <li class="flex gap-3">
                  <span class="text-blue-400 mt-0.5 flex-shrink-0">▸</span>
                  <p class="text-gray-300 text-sm leading-relaxed">
                    <strong class="text-gray-100">第三方平台集成：</strong>参与 SHEIN 平台商品同步功能开发与维护，涉及外部接口对接、批量数据处理、本地数据持久化及异常场景处理。
                  </p>
                </li>
                <li class="flex gap-3">
                  <span class="text-blue-400 mt-0.5 flex-shrink-0">▸</span>
                  <p class="text-gray-300 text-sm leading-relaxed">
                    <strong class="text-gray-100">系统稳定性治理：</strong>基于 Spring 事务管理机制，分析业务调用链、事务传播及数据库连接池相关问题，优化业务逻辑与持久化职责划分。
                  </p>
                </li>
              </ul>
              <div class="mt-6 flex flex-wrap gap-2">
                <span class="bg-gray-700/60 text-gray-300 text-xs px-2.5 py-1 rounded-md">Spring Boot</span>
                <span class="bg-gray-700/60 text-gray-300 text-xs px-2.5 py-1 rounded-md">ERP / WMS</span>
                <span class="bg-gray-700/60 text-gray-300 text-xs px-2.5 py-1 rounded-md">MySQL 锁与事务</span>
                <span class="bg-gray-700/60 text-gray-300 text-xs px-2.5 py-1 rounded-md">SHEIN 数据同步</span>
                <span class="bg-gray-700/60 text-gray-300 text-xs px-2.5 py-1 rounded-md">连接池治理</span>
              </div>
            </div>
          </div>

          <!-- 实习二：西安润宁数字科技 -->
          <div class="relative mb-10 group">
            <div class="hidden md:block absolute left-[169px] top-6 w-3 h-3 rounded-full bg-purple-500 ring-4 ring-purple-500/20 group-hover:ring-purple-500/40 transition-all"></div>
            <div class="hidden md:block absolute left-0 top-4 w-36 text-right">
              <div class="text-purple-400 font-bold text-lg">2025.12 - 2026.02</div>
            </div>
            <div class="md:hidden mb-3 text-purple-400 font-bold">2025.12 - 2026.02</div>

            <div class="bg-gray-800/60 backdrop-blur-sm rounded-2xl p-6 md:p-8 border border-gray-700 hover:border-purple-500/50 transition-all duration-300 hover:shadow-lg hover:shadow-purple-500/10">
              <div class="flex flex-wrap items-center justify-between gap-3 mb-5">
                <div>
                  <h3 class="text-xl md:text-2xl font-semibold text-gray-100 group-hover:text-purple-400 transition-colors">西安润宁数字科技有限公司</h3>
                  <p class="text-purple-400 font-medium mt-1">Java 后端开发实习生</p>
                </div>
                <span class="bg-sky-900/40 text-sky-400 text-xs font-medium px-3 py-1.5 rounded-full border border-sky-700/40">微服务 · 异步治理</span>
              </div>
              <ul class="space-y-4">
                <li class="flex gap-3">
                  <span class="text-purple-400 mt-0.5 flex-shrink-0">▸</span>
                  <p class="text-gray-300 text-sm leading-relaxed">
                    <strong class="text-gray-100">业务接口开发：</strong>基于 Spring Boot 完成业务接口开发、参数校验、异常处理及前后端联调，定位解决接口调用中的业务问题。
                  </p>
                </li>
                <li class="flex gap-3">
                  <span class="text-purple-400 mt-0.5 flex-shrink-0">▸</span>
                  <p class="text-gray-300 text-sm leading-relaxed">
                    <strong class="text-gray-100">异步任务优化：</strong>参与微服务业务开发，针对异步任务采用自定义线程池及拒绝策略，对异常任务进行兜底处理，提升系统稳定性。
                  </p>
                </li>
              </ul>
              <div class="mt-6 flex flex-wrap gap-2">
                <span class="bg-gray-700/60 text-gray-300 text-xs px-2.5 py-1 rounded-md">Spring Boot</span>
                <span class="bg-gray-700/60 text-gray-300 text-xs px-2.5 py-1 rounded-md">参数校验</span>
                <span class="bg-gray-700/60 text-gray-300 text-xs px-2.5 py-1 rounded-md">自定义线程池</span>
                <span class="bg-gray-700/60 text-gray-300 text-xs px-2.5 py-1 rounded-md">拒绝策略 / 兜底</span>
              </div>
            </div>
          </div>

          <!-- 实习三：郑州绿城誉佳 -->
          <div class="relative group">
            <div class="hidden md:block absolute left-[169px] top-6 w-3 h-3 rounded-full bg-cyan-500 ring-4 ring-cyan-500/20 group-hover:ring-cyan-500/40 transition-all"></div>
            <div class="hidden md:block absolute left-0 top-4 w-36 text-right">
              <div class="text-cyan-400 font-bold text-lg">2025.07 - 2025.09</div>
            </div>
            <div class="md:hidden mb-3 text-cyan-400 font-bold">2025.07 - 2025.09</div>

            <div class="bg-gray-800/60 backdrop-blur-sm rounded-2xl p-6 md:p-8 border border-gray-700 hover:border-cyan-500/50 transition-all duration-300 hover:shadow-lg hover:shadow-cyan-500/10">
              <div class="flex flex-wrap items-center justify-between gap-3 mb-5">
                <div>
                  <h3 class="text-xl md:text-2xl font-semibold text-gray-100 group-hover:text-cyan-400 transition-colors">郑州绿城誉佳</h3>
                  <p class="text-cyan-400 font-medium mt-1">Java 开发实习生</p>
                </div>
                <span class="bg-amber-900/40 text-amber-400 text-xs font-medium px-3 py-1.5 rounded-full border border-amber-700/40">业务系统 · 工单 / 物流</span>
              </div>
              <p class="text-gray-300 text-sm leading-relaxed border-l-2 border-cyan-500/60 pl-4 mb-6">
                参与公司业务管理系统后端开发与维护，涉及业务工单管理、异常处理、物流信息同步及第三方平台接口对接等功能模块。
              </p>
              <ul class="space-y-4">
                <li class="flex gap-3">
                  <span class="text-cyan-400 mt-0.5 flex-shrink-0">▸</span>
                  <p class="text-gray-300 text-sm leading-relaxed">
                    <strong class="text-gray-100">异常工单自动化：</strong>针对业务异常依赖人工识别及工单创建的问题，参与异常工单自动生成流程改造，基于业务规则实现异常判断与工单自动创建，减少重复性人工操作，提升异常业务处理效率。
                  </p>
                </li>
                <li class="flex gap-3">
                  <span class="text-cyan-400 mt-0.5 flex-shrink-0">▸</span>
                  <p class="text-gray-300 text-sm leading-relaxed">
                    <strong class="text-gray-100">跨系统接口集成：</strong>针对物流轨迹信息实时同步需求，完成第三方物流轨迹推送接口对接，实现物流数据接收、解析、字段转换及业务信息更新，完善跨系统数据交互链路，提高物流信息同步的及时性。
                  </p>
                </li>
                <li class="flex gap-3">
                  <span class="text-cyan-400 mt-0.5 flex-shrink-0">▸</span>
                  <p class="text-gray-300 text-sm leading-relaxed">
                    <strong class="text-gray-100">业务功能迭代：</strong>针对现有业务系统功能完善及日常需求变更，参与业务接口开发、数据校验及处理逻辑优化，协助完成系统功能迭代与异常问题修复。
                  </p>
                </li>
                <li class="flex gap-3">
                  <span class="text-cyan-400 mt-0.5 flex-shrink-0">▸</span>
                  <p class="text-gray-300 text-sm leading-relaxed">
                    <strong class="text-gray-100">系统维护与稳定性：</strong>针对业务运行过程中出现的数据异常及接口调用问题，通过日志分析、代码排查及功能联调定位问题，完善相关业务处理逻辑，降低异常情况对业务流程的影响。
                  </p>
                </li>
              </ul>
              <div class="mt-6 flex flex-wrap gap-2">
                <span class="bg-gray-700/60 text-gray-300 text-xs px-2.5 py-1 rounded-md">Java</span>
                <span class="bg-gray-700/60 text-gray-300 text-xs px-2.5 py-1 rounded-md">Spring Boot</span>
                <span class="bg-gray-700/60 text-gray-300 text-xs px-2.5 py-1 rounded-md">SSM</span>
                <span class="bg-gray-700/60 text-gray-300 text-xs px-2.5 py-1 rounded-md">SQL</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 技术栈区域 -->
    <section class="py-20 px-4 bg-gray-900 relative overflow-hidden">
      <!-- 背景粒子效果 -->
      <div class="absolute inset-0 opacity-10">
        <div class="absolute top-20 left-10 w-1 h-1 bg-blue-400 rounded-full animate-pulse"></div>
        <div class="absolute top-40 right-20 w-1 h-1 bg-purple-400 rounded-full animate-pulse" style="animation-delay: 0.5s"></div>
        <div class="absolute bottom-20 left-1/4 w-1 h-1 bg-green-400 rounded-full animate-pulse" style="animation-delay: 1s"></div>
        <div class="absolute bottom-40 right-1/3 w-1 h-1 bg-yellow-400 rounded-full animate-pulse" style="animation-delay: 1.5s"></div>
        <div class="absolute top-1/2 left-1/2 w-1 h-1 bg-blue-400 rounded-full animate-pulse" style="animation-delay: 2s"></div>
      </div>
      
      <div class="container mx-auto max-w-6xl relative z-10">
        <div class="text-center mb-16">
          <h2 class="text-3xl md:text-4xl font-bold mb-4 bg-clip-text text-transparent bg-gradient-to-r from-blue-400 to-purple-500">
            技术栈
          </h2>
          <p class="text-gray-400 max-w-2xl mx-auto">
            专注于后端架构、AI 研发和全栈开发，具备丰富的项目经验
          </p>
        </div>
        
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
          <!-- 后端架构 -->
          <div class="bg-gray-800/50 backdrop-blur-sm rounded-2xl p-8 border border-gray-700 hover:border-blue-500 transition-all duration-300 hover:shadow-lg hover:shadow-blue-500/20 group relative overflow-hidden">
            <!-- 背景光效 -->
            <div class="absolute inset-0 bg-gradient-to-br from-blue-500/5 to-purple-500/5 opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
            
            <div class="flex items-start gap-6">
              <div class="w-16 h-16 bg-blue-500/20 rounded-2xl flex items-center justify-center flex-shrink-0 group-hover:scale-110 transition-transform duration-300">
                <span class="text-blue-400 text-2xl">⚙️</span>
              </div>
              <div class="flex-1">
                <h3 class="text-2xl font-semibold mb-2 group-hover:text-blue-400 transition-colors duration-300">
                  后端架构
                </h3>
                <p class="text-gray-400 mb-4 text-sm">
                  面向高并发业务场景的服务建模、缓存治理与异步链路设计
                </p>
                <ul class="space-y-2 mb-5 text-sm text-gray-300 leading-relaxed">
                  <li>具备 Spring Boot 项目分层设计、接口抽象与核心业务建模能力</li>
                  <li>熟悉缓存穿透、击穿、雪崩等典型问题的治理方案与并发控制策略</li>
                  <li>能够围绕性能瓶颈进行限流、锁优化、异步化与链路拆分</li>
                </ul>
                <div class="flex flex-wrap gap-2">
                  <div class="bg-gray-700/80 hover:bg-blue-900/50 text-gray-300 hover:text-blue-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-blue-500/20">
                    Spring Boot
                  </div>
                  <div class="bg-gray-700/80 hover:bg-blue-900/50 text-gray-300 hover:text-blue-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-blue-500/20">
                    Redis
                  </div>
                  <div class="bg-gray-700/80 hover:bg-blue-900/50 text-gray-300 hover:text-blue-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-blue-500/20">
                    MyBatis-Plus
                  </div>
                  <div class="bg-gray-700/80 hover:bg-blue-900/50 text-gray-300 hover:text-blue-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-blue-500/20">
                    并发编程
                  </div>
                  <div class="bg-gray-700/80 hover:bg-blue-900/50 text-gray-300 hover:text-blue-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-blue-500/20">
                    Redisson
                  </div>
                  <div class="bg-gray-700/80 hover:bg-blue-900/50 text-gray-300 hover:text-blue-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-blue-500/20">
                    WebFlux
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- 数据库 -->
          <div class="bg-gray-800/50 backdrop-blur-sm rounded-2xl p-8 border border-gray-700 hover:border-green-500 transition-all duration-300 hover:shadow-lg hover:shadow-green-500/20 group relative overflow-hidden">
            <!-- 背景光效 -->
            <div class="absolute inset-0 bg-gradient-to-br from-green-500/5 to-teal-500/5 opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
            
            <div class="flex items-start gap-6">
              <div class="w-16 h-16 bg-green-500/20 rounded-2xl flex items-center justify-center flex-shrink-0 group-hover:scale-110 transition-transform duration-300">
                <span class="text-green-400 text-2xl">🗃️</span>
              </div>
              <div class="flex-1">
                <h3 class="text-2xl font-semibold mb-2 group-hover:text-green-400 transition-colors duration-300">
                  数据库与缓存
                </h3>
                <p class="text-gray-400 mb-4 text-sm">
                  聚焦 MySQL 执行计划分析、MVCC 并发控制与 Redis 高并发治理
                </p>
                <ul class="space-y-2 mb-5 text-sm text-gray-300 leading-relaxed">
                  <li>熟悉 MySQL 基础架构、事务隔离级别与 MVCC 并发控制机制</li>
                  <li>能够使用 EXPLAIN 分析执行计划并完成基础索引优化</li>
                  <li>理解 Redisson 锁续期机制，可结合 Lua 脚本实现高并发场景原子操作与限流</li>
                </ul>
                <div class="flex flex-wrap gap-2">
                  <div class="bg-gray-700/80 hover:bg-green-900/50 text-gray-300 hover:text-green-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-green-500/20">
                    MySQL
                  </div>
                  <div class="bg-gray-700/80 hover:bg-green-900/50 text-gray-300 hover:text-green-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-green-500/20">
                    索引调优
                  </div>
                  <div class="bg-gray-700/80 hover:bg-green-900/50 text-gray-300 hover:text-green-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-green-500/20">
                    MVCC
                  </div>
                  <div class="bg-gray-700/80 hover:bg-green-900/50 text-gray-300 hover:text-green-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-green-500/20">
                    锁机制
                  </div>
                  <div class="bg-gray-700/80 hover:bg-green-900/50 text-gray-300 hover:text-green-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-green-500/20">
                    SQL 调优
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- 微服务与高可用架构 -->
          <div class="bg-gray-800/50 backdrop-blur-sm rounded-2xl p-8 border border-gray-700 hover:border-cyan-500 transition-all duration-300 hover:shadow-lg hover:shadow-cyan-500/20 group relative overflow-hidden">
            <!-- 背景光效 -->
            <div class="absolute inset-0 bg-gradient-to-br from-cyan-500/5 to-blue-500/5 opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
            
            <div class="flex items-start gap-6">
              <div class="w-16 h-16 bg-cyan-500/20 rounded-2xl flex items-center justify-center flex-shrink-0 group-hover:scale-110 transition-transform duration-300">
                <span class="text-cyan-400 text-2xl">🌐</span>
              </div>
              <div class="flex-1">
                <h3 class="text-2xl font-semibold mb-2 group-hover:text-cyan-400 transition-colors duration-300">
                  微服务与异步解耦
                </h3>
                <p class="text-gray-400 mb-4 text-sm">
                  面向分布式业务拆分的服务治理、流量控制与消息队列异步削峰
                </p>
                <ul class="space-y-2 mb-5 text-sm text-gray-300 leading-relaxed">
                  <li>具备基于 Nacos 与 Gateway 的基础服务治理与统一流量入口实践</li>
                  <li>了解 Sentinel 基本流量控制策略，能够处理高并发资源预约类场景</li>
                  <li>熟悉 RabbitMQ 核心组件，能结合死信队列完成超时处理与系统削峰填谷</li>
                </ul>
                <div class="flex flex-wrap gap-2">
                  <div class="bg-gray-700/80 hover:bg-cyan-900/50 text-gray-300 hover:text-cyan-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-cyan-500/20">
                    Nacos
                  </div>
                  <div class="bg-gray-700/80 hover:bg-cyan-900/50 text-gray-300 hover:text-cyan-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-cyan-500/20">
                    Gateway
                  </div>
                  <div class="bg-gray-700/80 hover:bg-cyan-900/50 text-gray-300 hover:text-cyan-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-cyan-500/20">
                    Sentinel
                  </div>
                  <div class="bg-gray-700/80 hover:bg-cyan-900/50 text-gray-300 hover:text-cyan-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-cyan-500/20">
                    Seata
                  </div>
                  <div class="bg-gray-700/80 hover:bg-cyan-900/50 text-gray-300 hover:text-cyan-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-cyan-500/20">
                    OpenFeign
                  </div>
                  <div class="bg-gray-700/80 hover:bg-cyan-900/50 text-gray-300 hover:text-cyan-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-cyan-500/20">
                    RabbitMQ
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- AI 研发 -->
          <div class="bg-gray-800/50 backdrop-blur-sm rounded-2xl p-8 border border-gray-700 hover:border-purple-500 transition-all duration-300 hover:shadow-lg hover:shadow-purple-500/20 group relative overflow-hidden">
            <!-- 背景光效 -->
            <div class="absolute inset-0 bg-gradient-to-br from-purple-500/5 to-pink-500/5 opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
            
            <div class="flex items-start gap-6">
              <div class="w-16 h-16 bg-purple-500/20 rounded-2xl flex items-center justify-center flex-shrink-0 group-hover:scale-110 transition-transform duration-300">
                <span class="text-purple-400 text-2xl">🤖</span>
              </div>
              <div class="flex-1">
                <h3 class="text-2xl font-semibold mb-2 group-hover:text-purple-400 transition-colors duration-300">
                  AI 应用开发
                </h3>
                <p class="text-gray-400 mb-4 text-sm">
                  聚焦 Spring AI、LangChain4j、RAG、Function Calling 与 SSE 流式输出
                </p>
                <ul class="space-y-2 mb-5 text-sm text-gray-300 leading-relaxed">
                  <li>了解 RAG 与 Agent 架构，具备将传统校园业务 API 工具化接入大模型调度流的经验</li>
                  <li>熟悉 Spring AI 与 LangChain4j 两条原生 AI 应用开发路径</li>
                  <li>具备长文本截断、SSE 流式长连接与结构化 Prompt 设计等工程实践</li>
                </ul>
                <div class="flex flex-wrap gap-2">
                  <div class="bg-gray-700/80 hover:bg-purple-900/50 text-gray-300 hover:text-purple-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-purple-500/20">
                    Spring AI
                  </div>
                  <div class="bg-gray-700/80 hover:bg-purple-900/50 text-gray-300 hover:text-purple-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-purple-500/20">
                    RAG
                  </div>
                  <div class="bg-gray-700/80 hover:bg-purple-900/50 text-gray-300 hover:text-purple-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-purple-500/20">
                    LangChain4j
                  </div>
                  <div class="bg-gray-700/80 hover:bg-purple-900/50 text-gray-300 hover:text-purple-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-purple-500/20">
                    提示词工程
                  </div>
                  <div class="bg-gray-700/80 hover:bg-purple-900/50 text-gray-300 hover:text-purple-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-purple-500/20">
                    Function Calling
                  </div>
                  <div class="bg-gray-700/80 hover:bg-purple-900/50 text-gray-300 hover:text-purple-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-purple-500/20">
                    Qwen API
                  </div>
                  <div class="bg-gray-700/80 hover:bg-purple-900/50 text-gray-300 hover:text-purple-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-purple-500/20">
                    SSE
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- 前端与 DevOps -->
          <div class="bg-gray-800/50 backdrop-blur-sm rounded-2xl p-8 border border-gray-700 hover:border-yellow-500 transition-all duration-300 hover:shadow-lg hover:shadow-yellow-500/20 group relative overflow-hidden lg:col-span-2">
            <!-- 背景光效 -->
            <div class="absolute inset-0 bg-gradient-to-br from-yellow-500/5 to-orange-500/5 opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
            
            <div class="flex items-start gap-6">
              <div class="w-16 h-16 bg-yellow-500/20 rounded-2xl flex items-center justify-center flex-shrink-0 group-hover:scale-110 transition-transform duration-300">
                <span class="text-yellow-400 text-2xl">🚀</span>
              </div>
              <div class="flex-1">
                <h3 class="text-2xl font-semibold mb-2 group-hover:text-yellow-400 transition-colors duration-300">
                  运维部署与云原生
                </h3>
                <p class="text-gray-400 mb-4 text-sm">
                  覆盖 Linux 运维、容器化编排、反向代理与前后端分离发布流程
                </p>
                <ul class="space-y-2 mb-5 text-sm text-gray-300 leading-relaxed">
                  <li>具有阿里云服务器独立运维与排障经验，熟悉 Linux 基础命令、防火墙与安全组配置</li>
                  <li>熟悉 Docker Compose 容器化编排与 Nginx 反向代理配置</li>
                  <li>具备 Vercel 前端自动化构建、跨域联调与前后端分离架构线上发布经验</li>
                </ul>
                <div class="flex flex-wrap gap-2">
                  <div class="bg-gray-700/80 hover:bg-yellow-900/50 text-gray-300 hover:text-yellow-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-yellow-500/20">
                    Vue3
                  </div>
                  <div class="bg-gray-700/80 hover:bg-yellow-900/50 text-gray-300 hover:text-yellow-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-yellow-500/20">
                    Nginx
                  </div>
                  <div class="bg-gray-700/80 hover:bg-yellow-900/50 text-gray-300 hover:text-yellow-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-yellow-500/20">
                    Docker
                  </div>
                  <div class="bg-gray-700/80 hover:bg-yellow-900/50 text-gray-300 hover:text-yellow-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-yellow-500/20">
                    Git
                  </div>
                  <div class="bg-gray-700/80 hover:bg-yellow-900/50 text-gray-300 hover:text-yellow-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-yellow-500/20">
                    Vite
                  </div>
                  <div class="bg-gray-700/80 hover:bg-yellow-900/50 text-gray-300 hover:text-yellow-300 text-xs font-medium px-3 py-1.5 rounded-full transition-all duration-300 group-hover:scale-105 hover:shadow hover:shadow-yellow-500/20">
                    Docker Compose
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { Github, Globe, Mail } from 'lucide-vue-next'
</script>

<style scoped>
</style>
