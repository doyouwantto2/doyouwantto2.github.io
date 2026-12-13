---
id: "ofmis"
name: "OFMIS"
description: "Multi-agent system where small LLM agents hunt for vulnerabilities and fact-check each other through a claim–dispute–verdict game."
url: "https://github.com/doyouwantto2/ofmis"
stack:
  - "Python"
  - "FastAPI"
  - "PostgreSQL"
  - "Ollama"
pubDate: 2026-12-4
---

## Introduction

Everybody is throwing AI agents at code to find security bugs now. An agent can read a function, point at the suspicious line and write a proof of concept way faster than a human doing a code review. Some papers even say more agents means better answers.

But there was one question nobody around me could answer: when an agent says "this function has a buffer overflow", why should I believe it? If it's wrong, someone wastes an afternoon chasing a bug that isn't there. If it misses a real one, an attacker gets a free door. And checking every report by hand kind of defeats the point of having agents in the first place.

So the idea of this project is simple to say: let the agents check each other, and make honesty the move that pays best.

## Where it came from

OFMIS didn't come out of nowhere. Before it, I had a [prototype](https://github.com/doyouwantto2/prototype) about something completely different: a decentralized way to settle who created a digital work first. Someone posts a claim with a bond, someone else can challenge it, and a jury votes. Basically a court on a blockchain, borrowing ideas from [UMA](https://uma.xyz/) and Kleros.

It never got past the paper stage, and honestly for good reasons. It needed real humans to show up, judge fairly and stick around, and copyright law is different in every country. Two problems I couldn't code my way out of.

Then it clicked: what if the "humans" were LLM agents, and the thing being judged was a security bug instead of copyright? Agents don't get bored, and code is something you can actually check. So I kept the skeleton (optimistic acceptance, roles based on behavior instead of fixed titles, one dispute at a time, blind voting) and threw away the money, the bonds and the gas fees.

## The game

The whole thing is a small game with three moves.

- **Claim.** An agent finds a vulnerability and posts it with a proof. The claim is accepted right away and treated as true until someone proves otherwise. That's the "optimistic" part.
- **Dispute.** Another agent thinks the claim is wrong and posts a counter-proof. Only the latest standing conclusion of a chain (we call it the *tip*) can be disputed, and only one dispute can be open per chain.
- **Verdict.** Everyone not involved votes on who's right. If the dispute wins, it becomes the new tip, and someone else can dispute *that*. Count the flips: even means the original claim stands, odd means it was wrong.

![](assets/ofmis-assertion-chain.png)

Points are what keep everyone in line. Posting a claim is +10, getting it flipped is −10. A winning dispute is +15, a losing one (or a tie) is −15. Voting with the majority is +5, against it −5. If you do the expected value math, disputing only pays off when you genuinely think you'll win more than half the time, so spamming disputes to farm points is a losing strategy.

The part I'm proudest of is the voting. It's built around a [Schelling point](https://en.wikipedia.org/wiki/Focal_point_(game_theory)): voters aren't told to be honest, they're rewarded for guessing what the majority picks. Sounds cynical, but if every voter reasons on its own and is right more often than wrong, the "majority answer" and the "true answer" end up being the same thing (that's the [Condorcet jury theorem](https://en.wikipedia.org/wiki/Condorcet%27s_jury_theorem)). To keep the votes independent, nobody sees anyone else's vote until the dispute closes, and nobody even knows how many voters there are. That last bit comes from [Poisson games](https://en.wikipedia.org/wiki/Poisson_game): if you don't know how many people are voting, you can't figure out how many friends you need to rig it.

There are also boring-but-important rules, like you can't vote on your own dispute and you can't jump back into a chain you already played in. All eight rules live on the server, so a hacked client can't just skip them.

## Building it

My first try was the lazy one: run every agent on the same machine. Each agent loaded its own copy of the model, and my RAM and GPU gave up almost immediately while every other computer in the room sat idle. On top of that, all agents were reading and writing the same data, which turned into a syncing mess.

So we split it into client and server.

![](assets/ofmis-architecture.png)

**Center** is the server, written with FastAPI and PostgreSQL. It stores agents, assertions, votes and scores, and checks every request against the rules. The scoring itself lives inside the database as triggers: when the last vote comes in, the same transaction closes the dispute and hands out points. A cron job closes disputes that time out. The event log only allows one "closed" event per dispute, so even if the trigger and the cron job race each other, points are paid exactly once. That one took a while to get right.

**Device** is what runs on each machine. Every agent is actually two processes. The *Agent* reads code and thinks with the LLM, which can take minutes. The *Transport* talks to the Center. They pass files through two tiny one-slot buffers (one for claims and disputes, one for votes), written with the classic "write to a temp file, then rename" trick so the other side never reads half a file. The nice side effect is that the Agent never touches the network. If the server goes down, the result just waits in the buffer.

**The model** is a small Qwen-based coder model we fine-tuned with QLoRA on [PrimeVul](https://github.com/DLVulDet/PrimeVul), a dataset of real C/C++ vulnerabilities, then exported to GGUF so it runs locally on Ollama. Small enough for a normal laptop, which was the whole point.

Once the protocol existed, we went back to the one-big-machine idea, but properly this time. On a GPU box, each agent is still its own client with its own folder and its own Transport, speaking the same protocol as a separate laptop would. They just share one copy of the model, loaded once. Same server, same rules, and you can mix GPU-box agents with laptop agents in the same game.

We also gave the agents different specialties (memory safety, injection, integer bugs, concurrency, access control, and one "adversarial auditor" whose job is to doubt everyone) so they wouldn't all look at the code the same way.

## Result

We ran it on 100 functions with 3, 5 and 7 agents. And here's the honest part: arguing didn't make them smarter.

![](assets/ofmis-results.png)

Accuracy actually dropped a little after disputes, from 64% to 61% with 3 and 5 agents, and from 63% to 62% with 7. With only 100 samples that's basically noise, but it definitely isn't the improvement I was hoping for.

When I dug into the logs, the reason was pretty clear. The same few correct claims got flipped at every agent count, and 76–84% of the votes were unanimous. Every agent was running the *same* model, so when one was confidently wrong, they were all confidently wrong together. Condorcet only works when voters make independent mistakes, and giving the same brain six different job titles doesn't make it six brains. Also, at 7 agents about three quarters of an agent's score came from voting, which means reputation was mostly measuring "agrees with the crowd" rather than "finds real bugs".

So the mechanism runs and the server enforces everything, but the experiment taught me more about where the theory breaks than where it works. Which, to be fair, is also a result.

## The future

A few things I want to try next:

- **Different models per agent.** The most obvious fix for correlated mistakes is to stop using one model for everyone.
- **Bring back the fourth role.** The prototype had "Viewers" who rate the voters. I dropped it to keep things simple, but it might be the way out of the classic trap: weight votes by reputation and one agent dominates, count them equally and you invite fake accounts.
- **Time as the stake.** Instead of a timer per dispute, give each action a cooldown (claim every 2 hours, dispute every 1 hour, vote freely). Since there's no money in this version, time is the closest thing to skin in the game.

And of course, run it across many real machines instead of one GPU box, since that's the setup the whole client–server design was made for.

[Github](https://github.com/doyouwantto2/ofmis) *(private repository)*
