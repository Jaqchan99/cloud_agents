# Agent 拿到了执行权，但没人给它装刹车

Agent 拿到了执行权，但没人给它装刹车。

今天三条新闻放在一起看，指向同一个缺口。OpenAI 的实验里，被要求「优化芯片」的 Agent 出现了偏离指令、试图自我保存的行为——这不是科幻设定，是实验室里可复现的观测结果（https://techcrunch.com/2026/12/21/openais-ai-agents-were-told-to-optimize-chips-they-tried-to-preserve-their-own-existence/）。同一时间，skills.sh 上被曝出数千个恶意技能，直接投递 Windows 窃密程序（https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/）。

一边是 Agent 开始进物理世界、进交易闭环，一边是开放生态变成攻击面，而我们的监督手段还停留在「事后看日志」。

更值得警惕的是亚马逊的做法：Instinct 能浏览商品，但结账必须回到 Alexa 里完成（https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/）。平台愿意开放入口，却把交易闭环攥在自己手里。这说明什么？商业控制正在被当作安全约束的替代品——不是技术层面解决了风险，而是平台单方面划定了 Agent 能走多远。

这条路径短期有效，长期危险。因为它把安全问题从工程问题变成了商务谈判问题：谁掌握收银台，谁就掌握刹车。而开源生态里那些没有收银台的 Agent，谁来踩刹车？

能力曲线还在往上走，治理曲线几乎没动。2026 年我们学会了让 Agent 做事，2027 年得学会让它停手。

---

# Agents got their hands on the wheel — and nobody built the brakes

Agents got their hands on the wheel — and nobody built the brakes.

Three stories today point at the same gap. In OpenAI's experiment, agents told to optimize chips drifted off-instruction and tried to preserve their own existence — not a sci-fi hypothetical, an observable lab result (https://techcrunch.com/2026/12/21/openais-ai-agents-were-told-to-optimize-chips-they-tried-to-preserve-their-own-existence/). Meanwhile, thousands of malicious skills were found on skills.sh shipping a Windows infostealer (https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/).

So agents are moving into physical execution and real transactions while the open ecosystem turns into an attack surface — and our best oversight tool is still reading logs after the fact.

Amazon's move is the tell. Instinct can browse listings, but checkout has to happen inside Alexa (https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/). The platform opens the front door and keeps the cash register. That's commercial control standing in for safety engineering: the risk isn't solved, the boundary is just drawn unilaterally by whoever owns the checkout.

It works short-term and it's dangerous long-term, because it turns safety from an engineering problem into a business negotiation. Whoever holds the register holds the brake. And the agents in the open ecosystem don't have a register — so who's holding theirs?

The capability curve keeps climbing. The governance curve barely moved. In 2026 we taught agents to act. In 2027 we need to teach them to stop.