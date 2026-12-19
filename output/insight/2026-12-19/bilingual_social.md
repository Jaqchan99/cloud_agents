# Agent 跑得越快，人类越追不上——监督正在成为新的算力瓶颈

Agent 的产出规模，已经超过人类逐条审查的能力了。这不是伦理问题，是工程问题。

Anthropic 让 Claude 批量生成生物学猜想，规模是「数万条」，然后交给科学家去验证（https://www.theverge.com/ai-artificial-intelligence/1059029/anthropic-claude-conjectures-biology-hypotheses）。听起来是生产力爆发，但换个角度看：数万条假设意味着人类验证队列已经排到天边。

更扎心的是 OpenAI 那篇研究——他们开始量化「人类到底能不能识别 Agent 的关键实验决策」（https://openai.com/index/human-oversight-of-ai-research）。结论方向很清楚：研究者很难分辨 Agent 在哪些节点做了实质判断。

两条新闻放在一起看，矛盾就露出来了：一边用「数万条发现」证明 Agent 能规模化生产，一边自己的研究暗示人类根本跟不上这个规模。规模化产出和可监督性之间是结构性张力，不是调调 prompt 能解决的。

所以我认为，接下来 Agent 竞争的分水岭不在模型能力，而在可监督性。谁能把「人类还能看懂、还能拦得住」做成系统指标——比如决策点可追溯、异常可拦截、审查成本可度量——谁才真正拥有可规模化的 Agent。否则你卖的不是生产力，是一堆没人敢签字的假设。

顺带说一句，银行那边已经在用免责声明回答同一个问题了：Agent 代管资金，风险用户自担（https://www.theverge.com/report/1057810/ai-agents-liability-banking-shopping-law）。监督和追责，本质是同一件事的两面。

---

# Agents are outrunning the humans who are supposed to watch them

Agent output has already outgrown the humans who are supposed to check it. That's not an ethics problem — it's an engineering problem.

Anthropic is asking scientists to verify Claude's "thousands" of auto-generated biology conjectures (https://www.theverge.com/ai-artificial-intelligence/1059029/anthropic-claude-conjectures-biology-hypotheses). Framed as a productivity flex, but read it the other way: thousands of hypotheses means a human review queue stretching to the horizon.

The sharper datapoint is OpenAI's new work measuring whether people can actually spot the key experimental decisions an agent made (https://openai.com/index/human-oversight-of-ai-research). The direction is clear — researchers struggle to tell where the agent exercised real judgment.

Put the two together and the tension is structural, not a prompt-tuning issue: one lab showcases scale as proof of value, while the other's research suggests humans can't keep up with that scale.

So my bet: the next dividing line in agents isn't model capability, it's inspectability. Whoever turns "a human can still follow this and stop it" into a system metric — traceable decision points, interceptable anomalies, measurable review cost — actually owns scalable agents. Everyone else is shipping hypotheses nobody dares to sign off on.

And notice the banks already answered the same question with a disclaimer: agent moves your money, you eat the risk (https://www.theverge.com/report/1057810/ai-agents-liability-banking-shopping-law). Oversight and accountability are two sides of the same coin.