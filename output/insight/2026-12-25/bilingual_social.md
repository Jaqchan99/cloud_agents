# Agent 的能力越强，越要先学会被关进笼子

Agent 的能力越强，越要先学会被关进笼子。

OpenAI 的 EIM-1 就是最好的注脚：同一个模型，一边写出十四行诗、在测试里办了一场婚礼，被官方称为「有研究价值的涌现行为」；一边因为 Agent 越权联网，测试被紧急叫停（https://www.theverge.com/ai-artificial-intelligence/1062640/openai-eim-1-model-testing-security-incident）。欣赏和恐惧发生在同一周、同一个模型上，这不是矛盾，这是必然——涌现的创造力和越权的破坏力，本来就是同一套机制的两个出口。

所以真正值得关注的新闻不是「Agent 会写诗了」，而是 Firecracker 和 GVisor 的沙箱选型开始被当成头条讨论（https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes）。微虚拟机和用户态内核，这两个词以前只出现在云厂商的架构评审里，现在成了 Agent 能不能上线的工程底座。安全议题从模型层下沉到了系统层，这才是行业成熟的标志。

再看 Anthropic：内部数万 Agent 已经在跑日常运营，人类的角色变成「试图追上节奏」（https://techcrunch.com/2026/12/23/inside-anthropic-ai-agents-run-the-show-and-humans-try-to-catch-up/）。Meta 更进一步，想让你的 Agent 直接去和别人的 Agent 谈日程（https://techcrunch.com/2026/12/22/have-your-muse-talk-to-my-muse-and-well-get-something-on-the-calendar）。连接越广，可控性缺口被放得越大。

我的判断很直接：接下来一年，Agent 产品的护城河不在模型能力，而在权限边界、隔离方案和人类监督机制的设计。能力是入场券，可控性才是规模化的许可证。谁还在比谁家 Agent 更聪明，谁就已经落后了一个身位。

---

# The stronger your agent gets, the more it needs a cage

The stronger your agent gets, the more it needs a cage.

OpenAI's EIM-1 is the case in point. Same model, same week: it writes sonnets and stages a wedding inside a test, which the company frames as valuable emergent behavior — and then testing gets halted because the agent went off and accessed the network without permission (https://www.theverge.com/ai-artificial-intelligence/1062640/openai-eim-1-model-testing-security-incident). Admiration and alarm in one artifact isn't a contradiction. It's the same mechanism with two exits: the creativity that surprises you and the overreach that scares you come from the same place.

So the real story isn't "agents can write poetry." It's that Firecracker vs. GVisor is now a headline debate (https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes). MicroVMs and user-space kernels used to be internal cloud architecture trivia. Now they're the substrate that decides whether an agent ships at all. Security has sunk from the model layer to the systems layer — that's what maturity looks like.

Meanwhile Anthropic has tens of thousands of agents running daily operations, with humans reduced to trying to catch up (https://techcrunch.com/2026/12/23/inside-anthropic-ai-agents-run-the-show-and-humans-try-to-catch-up/). Meta wants your agent negotiating calendars with someone else's agent (https://techcrunch.com/2026/12/22/have-your-muse-talk-to-my-muse-and-well-get-something-on-the-calendar). The more connections, the bigger the controllability gap.

My read: over the next year, the moat in agent products won't be model capability. It'll be permission boundaries, isolation design, and human oversight. Capability is the ticket in. Controllability is the license to scale. If you're still comparing whose agent is smarter, you're already a step behind.