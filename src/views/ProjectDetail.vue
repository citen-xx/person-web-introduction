<template>
  <div class="min-h-screen bg-gray-900 text-gray-100">
    <section class="py-20 px-4">
      <div class="container mx-auto max-w-6xl">
        <div class="mb-8">
          <router-link
            to="/projects"
            class="inline-flex items-center gap-2 bg-gray-800 hover:bg-gray-700 text-white font-medium py-2 px-4 rounded-lg border border-gray-700 transition-all duration-300"
          >
            <span>&larr;</span>
            返回列表
          </router-link>
        </div>

        <div class="mb-12">
          <h1 class="text-3xl md:text-4xl font-bold mb-6 bg-clip-text text-transparent bg-gradient-to-r from-blue-400 to-purple-500">
            {{ projectTitle }}
          </h1>
          <div class="flex flex-wrap gap-2 mb-6">
            <span
              v-for="tag in projectTags"
              :key="tag"
              class="bg-blue-900/50 text-blue-400 text-xs font-medium px-3 py-1 rounded-full"
            >
              {{ tag }}
            </span>
          </div>
          <div v-if="projectActions.length" class="flex flex-wrap gap-3">
            <a
              v-for="action in projectActions"
              :key="action.href"
              :href="action.href"
              target="_blank"
              rel="noreferrer"
              :class="getActionClass(action.variant)"
            >
              {{ action.label }}
              <span>{{ action.icon }}</span>
            </a>
          </div>
        </div>

        <div class="bg-gray-800 rounded-2xl p-8 border border-gray-700 prose prose-invert max-w-none">
          <div v-if="projectId === 'ai-assistant'">
            <h2>项目背景</h2>
            <p>基于 RuoYi-Vue、Spring Boot 3 与独立 Python Agent 构建的校园知识问答和学生个人业务查询平台。Java 门户负责认证、权限、限流、缓存、会话、文档管理及个人数据查询；Python Agent 负责公开知识检索、Prompt 组装、模型流式生成与学生频道的白名单工具选择。</p>

            <h2>核心亮点</h2>
            <ul>
              <li><strong>双服务职责拆分</strong>：公开问答由 Java 完成限流、会话 Scope 和首轮缓存，再通过 WebClient 请求 Python RAG 服务；Python 完成查询向量化、RediSearch Top-K 检索、Prompt 组装与流式生成。</li>
              <li><strong>学生数据最小权限访问</strong>：Java 从登录上下文解析学生身份；Python 不连接 MySQL，也不接收或生成用户、学生身份参数，仅能按白名单选择成绩和余额工具并携短时回调令牌访问 Java 内部接口。</li>
              <li><strong>可追溯的文档入库链路</strong>：使用 Spring AI 处理文件 SHA-256 去重、OSS 存储、Tika 解析、文本切分、Embedding 与 Redis VectorStore 写入删除。</li>
              <li><strong>会话与流式治理</strong>：Redis 保存按公开或学生频道隔离的会话，SSE 统一处理超时、异常、客户端断开与上游取消；公共首轮回答使用带知识库版本的共享缓存。</li>
            </ul>

            <h2>技术栈</h2>
            <ul>
              <li>Java 门户：RuoYi-Vue、Spring Boot 3、MySQL、Redis、OSS</li>
              <li>AI Agent：Python、RediSearch、通义千问兼容接口、SSE</li>
              <li>知识库导入：Spring AI、Tika、TokenTextSplitter、Embedding、Redis VectorStore</li>
              <li>验证与观测：Python 单元测试、Java 测试编译、指标端点与 RAG 评测脚本</li>
            </ul>

            <h2>实现要点</h2>
            <h3>公开问答链路</h3>
            <p>请求经 Java 门户限流并绑定会话范围，未命中首轮缓存时转发至 Python Agent。Agent 返回回答片段和来源，Java 透传为 SSE 并写回会话和缓存。</p>

            <h3>学生个人业务链路</h3>
            <p>成绩、余额等确定性问题由 Java 直接查询；其余问题使用绑定身份与会话的短时令牌回调。公开频道不会调用个人工具，Python 服务不可用时由 Java 返回明确错误。</p>

            <h3>指标边界</h3>
            <p>项目提供检索、模型流式、首字响应、完整会话和缓存等指标采集位置，以及 Ground Truth 驱动的评测脚本。仓库未预置命中率、延迟、缓存命中率或文档数量等结论，相关数值应由真实环境运行产生。</p>
          </div>

          <div v-else-if="projectId === 'order-system'">
            <h2>项目背景</h2>
            <p>面向实验室工位、设备和计算节点的 Java 后端预约平台。用户可按日期和时间段预约资源，在确认期限内确认；未确认预约会自动过期并释放占用。项目将 Redis 原子校验、Redis Stream 异步落库、RabbitMQ 超时处理与 WebSocket 状态通知串成完整流程。</p>

            <h2>核心亮点</h2>
            <ul>
              <li><strong>Redis Lua 原子预约校验</strong>：在 Redis 内检查同一用户重复时间段、按分钟容量上限和预约元数据；成功后写入 Redis Stream，若写入失败则撤销本次占用。</li>
              <li><strong>异步落库与失败补偿</strong>：Stream 消费者按资源获取 Redisson 锁，在 MySQL 事务中再次校验后持久化。重复消息以预约 ID 保持幂等，连续失败后执行 Redis 补偿并转入失败 Stream。</li>
              <li><strong>超时状态机</strong>：RabbitMQ TTL + DLX 驱动超时处理，发布确认、重发任务和到期兜底任务共同保证 PENDING 预约可被处理为 EXPIRED。</li>
              <li><strong>条件状态流转与通知</strong>：确认、取消、过期和完成均携带旧状态条件，规避确认与超时并发竞争；Gateway 校验 Redis Token 后透传身份，事务提交后通过 WebSocket 推送状态。</li>
            </ul>

            <h2>技术栈</h2>
            <ul>
              <li>Spring Boot 2.6、Spring Cloud Gateway、Nacos</li>
              <li>MyBatis-Plus、MySQL、Redis、Lua、Redis Stream、Redisson</li>
              <li>RabbitMQ TTL + DLX、WebSocket</li>
              <li>JDK 8+、Maven、Redis 6.2+、MySQL 8、RabbitMQ、Nacos</li>
            </ul>

            <h2>实现要点</h2>
            <h3>预约执行流程</h3>
            <p>Gateway 校验 Token 并透传用户身份，预约服务校验资源与时间段；Lua 记录占用和元数据后将任务写入 Stream。消费者落库成功后发送超时消息并推送 PENDING 状态，用户确认或超时消费将状态推进至后续状态。</p>

            <h3>可靠性处理</h3>
            <p>服务启动会先处理 Pending List，并通过 XAUTOCLAIM 接管失效消费者遗留的消息；锁获取、数据库写入或 ACK 失败时不会提前确认消息。取消、过期和完成均通过幂等 Lua 释放 Redis 占用。</p>

            <h3>验证范围</h3>
            <p>现有单元与契约测试覆盖重复预约、有限容量竞争、Stream 幂等、Pending 恢复、锁失败、Redis 补偿、超时竞态和非法状态转换；尚未替代真实中间件集成测试与压测。</p>
          </div>

          <div v-else-if="projectId === 'ai-oj-sandbox'">
            <h2>项目背景</h2>
            <p>基于 Spring Boot 3、MyBatis-Plus、MySQL 和 Vue 3 的简易在线判题系统，包含题目管理、代码评测、AI 辅导以及前后端部署能力，服务于编程练习与错误分析场景。</p>

            <h2>核心亮点</h2>
            <ul>
              <li><strong>题目与测试用例管理</strong>：提供题目及测试用例的增删改查，并支持题目详情和测试用例查询。</li>
              <li><strong>简易判题闭环</strong>：支持 Java 与 C++ 的编译运行及标准输出比对，完成从代码提交到判题结果的基础流程。</li>
              <li><strong>AI 流式辅导</strong>：基于 LangChain4j 和 DashScope Qwen，结合题目内容、错误代码与错误输出，通过 SseEmitter 返回流式调试建议。</li>
              <li><strong>前后端部署</strong>：Vue 3、TailwindCSS 和 Monaco Editor 构建交互界面；Docker Compose 编排服务，Vercel 前端可将 API 请求代理到后端。</li>
            </ul>

            <h2>技术栈</h2>
            <ul>
              <li>后端：Spring Boot 3.3.5、MyBatis-Plus 3.5.7、MySQL 8.0</li>
              <li>AI：LangChain4j 0.36.2、DashScope / qwen3.7-plus、SSE</li>
              <li>前端：Vue 3、Vite 5、TailwindCSS、Monaco Editor</li>
              <li>部署：Docker、Docker Compose、Vercel 反向代理配置</li>
            </ul>

            <h2>实现要点</h2>
            <h3>判题与辅导接口</h3>
            <p>判题接口接收题目 ID、语言和代码，运行 Java 或 C++ 的简易评测；AI 辅导接口接收题目内容、错误代码和错误输出，通过 SSE 持续返回建议。</p>

            <h3>部署边界</h3>
            <p>项目支持 Docker Compose 一键启动，初始化 SQL 可创建题目和测试用例数据。判题模块当前采用 ProcessBuilder 简易沙箱，适合演示和轻量使用，不适合在缺少更严格隔离的情况下直接暴露到公网高风险场景。</p>
          </div>

          <div v-else-if="projectId === 'distributed-im'">
            <h2>项目背景</h2>
            <p>基于 Spring Boot、Netty、WebSocket 与 Protobuf 的分布式即时通讯学习项目，重点实现 IM Server 的基础设施：TCP 长连接、JWT CONNECT 鉴权、多设备 Session、消息持久化、ACK/Retry、Sequence 增量同步、Redis 在线路由与 RabbitMQ 跨节点实时投递。项目参考 WildfireChat 的设计思路，但未复用其源码、包名、MQTT 协议或工程结构。</p>

            <h2>核心亮点</h2>
            <ul>
              <li><strong>长连接与协议处理</strong>：Netty TCP 服务使用长度字段解决粘包拆包，并依次处理 Protobuf 解码、空闲检测、CONNECT 鉴权、心跳、消息和 Session 清理；浏览器端通过 WebSocket JSON 适配同一套消息业务服务。</li>
              <li><strong>多设备会话管理</strong>：以 userId + deviceId 为粒度建立 Channel 映射；同设备重连时替换旧连接，断开清理依赖 connectionId ownership 校验，避免旧连接误删新 Session。</li>
              <li><strong>可靠投递与消息同步</strong>：在线消息经过 Push、Pending ACK、MESSAGE_ACK 与超时重试；客户端按 messageId 去重。重连后以会话 Sequence 增量同步历史消息，补齐离线或实时投递失败造成的缺口。</li>
              <li><strong>跨节点实时路由</strong>：Redis 保存用户设备到服务节点的路由，TTL 与服务心跳清理脏数据；RabbitMQ Direct Exchange 仅负责跨节点实时转发，MySQL 保持消息事实源。</li>
            </ul>

            <h2>技术栈</h2>
            <ul>
              <li>Java 17+、Spring Boot 3.3、Netty 4.1、Spring WebSocket</li>
              <li>Protobuf over TCP、JSON over WebSocket、JWT</li>
              <li>MySQL 8.4、MyBatis-Plus、Redis 7.4、RabbitMQ 4.0</li>
              <li>Vue 3、TypeScript、Vite、Docker Compose、JUnit 与 Spring Boot 集成测试</li>
            </ul>

            <h2>实现要点</h2>
            <h3>消息身份与幂等</h3>
            <p>客户端生成 clientMessageId，服务端生成全局 messageId；消息表通过业务消息、客户端消息和会话 Sequence 的唯一约束保持幂等。ACK 表示某台设备处理了实时 Push，Sequence Sync 则用于恢复历史消息，两者职责分离。</p>

            <h3>可靠性边界</h3>
            <p>当前投递语义为 At-Least-Once，而非 Exactly Once。ACK 丢失会有限重试，客户端负责去重；跨节点转发或 Redis 路由不可用时，后续可通过 Sequence Sync 恢复。仓库提供本地工程基线和回归测试，但不将其表述为生产容量或生产级容灾结论。</p>
          </div>

          <div v-else-if="projectId === 'agentflow-contribution'">
            <h2>贡献背景</h2>
            <p>AgentFlow 是一个多智能体运行时项目，采用 Java API、Python Worker 与 Redis、PostgreSQL 组合，为不同编排框架提供持久化执行状态、事件流和可观测界面。本次以 Pull Request #49 向上游仓库提交多租户 API Key 鉴权能力，并已合并。</p>

            <h2>贡献内容</h2>
            <ul>
              <li><strong>多租户 API Key 鉴权</strong>：新增可开关的 API Key 配置，通过认证过滤器解析调用方身份、所属租户和角色，并将鉴权结果传递至后续请求处理。</li>
              <li><strong>租户级数据隔离</strong>：为 Agent 和 Run 数据模型、数据库迁移及接口响应增加 tenant_id；服务与仓储查询按租户约束，避免跨租户读取和操作。</li>
              <li><strong>双端接口收敛</strong>：同步修改 Java Spring Boot API 与 Python 服务的 Agent、Run、Event 接口处理，使鉴权和租户上下文在不同服务层保持一致。</li>
              <li><strong>配置与测试</strong>：增加认证环境变量、访问控制单元测试和租户隔离 Web 测试，覆盖未授权、角色不足和跨租户访问等路径。</li>
            </ul>

            <h2>技术范围</h2>
            <ul>
              <li>Java 21、Spring Boot 3、JPA、Spring Data JPA</li>
              <li>Python Worker、SQLAlchemy、Alembic</li>
              <li>PostgreSQL 16、Redis Streams 与 Pub/Sub、SSE</li>
              <li>Next.js 15、TypeScript、LangGraph 等编排适配器</li>
            </ul>

            <h2>合并记录</h2>
            <p>PR #49 已合并至上游仓库，包含 2 个提交，涉及 44 个文件、1136 行新增和 90 行删除。该页面只描述本人提交并被合并的多租户鉴权改动；AgentFlow 其余运行时能力属于上游开源项目。</p>

            <h2>实现要点</h2>
            <h3>请求访问控制</h3>
            <p>认证过滤器根据配置的 API Key 生成调用方 Principal，将租户和角色写入请求上下文。端点在执行 Agent、Run 和事件操作前校验权限，并将租户条件下推到数据访问层。</p>

            <h3>数据模型演进</h3>
            <p>数据库迁移为 Agent、Run 增加 tenant_id，接口响应同步包含该字段。由数据模型、服务层与接口层共同维护隔离约束，而不是仅在前端或单一入口处进行判断。</p>
          </div>

          <div v-else-if="projectId === 'agent-code-repair'">
            <h2>项目背景</h2>
            <p>面向 Java 项目缺陷修复场景设计的自动化代码修复系统，支持源码分析、修复规划、代码修改及自动化测试。系统以状态驱动的方式组织修复流程，并在安全隔离的工作区内完成多文件修改与验证。</p>

            <h2>核心亮点</h2>
            <ul>
              <li><strong>状态驱动工作流与安全执行：</strong>基于状态驱动的工作流实现代码分析、修复规划、文件修改及自动测试闭环；设计多文件原子化修改、失败回滚、独立工作区隔离及基于执行进度的分阶段动态预算机制，控制异常修改与无效资源消耗。</li>
              <li><strong>基于源码证据的修复决策：</strong>针对代码定位后持续探索、无法及时形成修复方案的问题，引入基于源码证据的修复规划机制，让修复决策有据可依，减少无效探索。</li>
              <li><strong>可量化的修复效果：</strong>在 Defects4J 开发集两轮对照实验中，修复成功率由 43.3% 提升至 56.7%，平均 Token 消耗降低约 12%，项目通过 270 项自动化测试。</li>
            </ul>

            <h2>技术栈</h2>
            <ul>
              <li>工作流编排：Python、LangGraph</li>
              <li>源码分析：Tree-sitter</li>
              <li>构建与测试：Maven、Defects4J</li>
              <li>运行环境：Docker 独立工作区隔离</li>
            </ul>

            <h2>实现要点</h2>
            <h3>修复闭环与风险控制</h3>
            <p>工作流按代码分析、修复规划、文件修改、自动测试依次推进，每一步状态可追溯。多文件修改采用原子化提交，任一环节失败即回滚；所有操作在独立工作区内进行，避免污染原始代码。分阶段动态预算依据执行进度分配资源，抑制异常修改与无效消耗。</p>

            <h3>效果验证边界</h3>
            <p>成功率与 Token 消耗数据来自 Defects4J 开发集的两轮对照实验，用于验证修复规划机制相对基线的改进；270 项自动化测试用于回归验证系统自身行为，不代表在任意 Java 项目上的通用效果。</p>
          </div>

          <div v-else>
            <p>项目不存在</p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useRoute } from 'vue-router'

type ProjectAction = {
  label: string
  href: string
  icon: string
  variant: 'primary' | 'secondary'
}

const route = useRoute()
const projectId = computed(() => route.params.id as string)

const projectTitle = computed(() => {
  if (projectId.value === 'ai-assistant') {
    return '校园智能知识库问答平台'
  } else if (projectId.value === 'order-system') {
    return '实验室资源预约与库存同步平台'
  } else if (projectId.value === 'ai-oj-sandbox') {
    return 'Simple AI OJ'
  } else if (projectId.value === 'distributed-im') {
    return '分布式即时通讯服务'
  } else if (projectId.value === 'agentflow-contribution') {
    return 'AgentFlow 多租户鉴权开源贡献'
  } else if (projectId.value === 'agent-code-repair') {
    return '自动代码修复系统'
  }
  return '项目详情'
})

const projectTags = computed(() => {
  if (projectId.value === 'ai-assistant') {
    return ['RuoYi-Vue', 'Spring Boot 3', 'Python Agent', 'Redis Stack', 'RediSearch', 'SSE']
  } else if (projectId.value === 'order-system') {
    return ['Spring Boot', 'Gateway + Nacos', 'Redis Stream', 'RabbitMQ TTL + DLX', 'Redisson + Lua', 'WebSocket']
  } else if (projectId.value === 'ai-oj-sandbox') {
    return ['Spring Boot 3', 'MyBatis-Plus', 'LangChain4j', 'Qwen 3.7 Plus', 'Vue 3 + Vite', 'Docker Compose']
  } else if (projectId.value === 'distributed-im') {
    return ['Spring Boot 3', 'Netty', 'Protobuf', 'WebSocket', 'Redis', 'RabbitMQ']
  } else if (projectId.value === 'agentflow-contribution') {
    return ['Spring Boot 3', 'Python Worker', 'PostgreSQL', 'Redis', 'SSE', 'Multi-tenant']
  } else if (projectId.value === 'agent-code-repair') {
    return ['Python', 'LangGraph', 'Tree-sitter', 'Docker', 'Maven', 'Defects4J']
  }
  return []
})

const projectActions = computed<ProjectAction[]>(() => {
  if (projectId.value === 'ai-assistant') {
    return [
      {
        label: 'GitHub',
        href: 'https://github.com/citen-xx/citen-Campus-Intelligent-Knowledge-Base',
        icon: '->',
        variant: 'secondary'
      }
    ]
  }

  if (projectId.value === 'order-system') {
    return [
      {
        label: 'GitHub',
        href: 'https://github.com/citen-xx/citen-Campus-Laboratory-Resource-Allocation',
        icon: '->',
        variant: 'secondary'
      }
    ]
  }

  if (projectId.value === 'ai-oj-sandbox') {
    return [
      {
        label: '在线演示',
        href: 'http://www.lyhcodexsimplehelper.top',
        icon: '->',
        variant: 'primary'
      },
      {
        label: 'GitHub',
        href: 'https://github.com/citen-xx/S1mple-code-helping-qwen',
        icon: '->',
        variant: 'secondary'
      }
    ]
  }

  if (projectId.value === 'distributed-im') {
    return [
      {
        label: 'GitHub',
        href: 'https://github.com/citen-xx/MyWildFireChat',
        icon: '->',
        variant: 'secondary'
      }
    ]
  }

  if (projectId.value === 'agentflow-contribution') {
    return [
      {
        label: '查看合并 PR',
        href: 'https://github.com/Emiyaaaaa/HiveMind/pull/49',
        icon: '->',
        variant: 'primary'
      },
      {
        label: '个人 Fork',
        href: 'https://github.com/citen-xx/HiveMind',
        icon: '->',
        variant: 'secondary'
      }
    ]
  }

  if (projectId.value === 'agent-code-repair') {
    return [
      {
        label: 'GitHub',
        href: 'https://github.com/citen-xx/Agent_code_help',
        icon: '->',
        variant: 'primary'
      }
    ]
  }

  return []
})

function getActionClass(variant: ProjectAction['variant']) {
  if (variant === 'primary') {
    return 'bg-cyan-600 hover:bg-cyan-700 text-white font-medium py-2 px-4 rounded-lg transition-all duration-300 hover:shadow-lg hover:shadow-cyan-600/20 inline-flex items-center gap-2'
  }

  return 'bg-gray-700 hover:bg-gray-600 text-white font-medium py-2 px-4 rounded-lg border border-gray-600 transition-all duration-300 inline-flex items-center gap-2'
}
</script>

<style scoped>
.prose {
  max-width: 100%;
}

.prose h2 {
  color: #f3f4f6;
  font-size: 1.5rem;
  font-weight: 600;
  margin-top: 2rem;
  margin-bottom: 1rem;
}

.prose h3 {
  color: #e5e7eb;
  font-size: 1.25rem;
  font-weight: 600;
  margin-top: 1.5rem;
  margin-bottom: 0.75rem;
}

.prose p {
  color: #d1d5db;
  margin-bottom: 1rem;
  line-height: 1.6;
}

.prose ul {
  color: #d1d5db;
  margin-bottom: 1rem;
  padding-left: 1.5rem;
}

.prose li {
  margin-bottom: 0.5rem;
}
</style>
