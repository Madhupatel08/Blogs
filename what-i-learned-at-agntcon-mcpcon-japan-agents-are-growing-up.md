# What I Learned at AGNTCon + MCPCon Japan: Agents Are Growing Up

There is a moment in every technology cycle when the demos stop being the interesting part.

For agentic AI, I think that moment has arrived.

I went to AGNTCon + MCPCon Japan 2026 in Tokyo with one question in mind: how are agents actually moving from impressive prototypes into production systems that real teams can trust? I spend my days at Adobe building backend and distributed systems, and more recently an incident intelligence platform where AI agents help engineers diagnose production problems. My talk, "The 3 AM Page", is about exactly that tension. When an engineer is paged in the middle of the night, an agent that sounds confident is not enough. It has to be bounded, evidence based and safe to act on.

So I was not looking for bigger models or flashier demos. I was looking for discipline.

Tokyo did not disappoint.

## The model is no longer the main character

The strongest theme across the conference was simple, and it stayed with me long after I left: production agent systems are no longer mainly a model selection problem.

The model is one component inside a much larger system. Around it, you need an agent loop, tool execution, identity, policy, state, cost controls, telemetry and failure recovery. If any of those pieces are weak, the whole system is weak, no matter how capable the model is.

That sounds obvious when you write it down. In practice, it changes how you build. You stop asking only, "Which model should we use?" and start asking harder questions. Who is this agent acting for? What is it allowed to touch? What happens when a tool call fails halfway? How do we replay what it did? How do we prove the result is correct? What did this run cost, in money, latency and energy?

Those are distributed systems questions. As a backend engineer, that made me feel oddly at home.

## A stack is emerging, and it has layers

One of the most useful things I took away was a clearer map of the emerging open agentic stack.

The Agentic AI Foundation, hosted by the Linux Foundation, now brings together six complementary projects: MCP, goose, AGENTS.md, agentgateway, Agent2Agent (A2A) and Agent Router. Each one solves a different part of the puzzle.

MCP is the vertical layer. It connects an agent to tools, APIs and data in a standard way, so teams do not have to rebuild the same integrations again and again.

A2A is the horizontal layer. It lets independently deployed agents discover each other, delegate work, exchange artifacts and manage task lifecycles without exposing their internals.

AGENTS.md gives coding agents predictable repository guidance, like build commands, conventions and constraints. Agent Skills package reusable procedures. Gateways such as agentgateway and Agent Router sit in the traffic path and centralise authentication, authorisation, routing, quotas, cost controls and telemetry.

I liked this framing because it stops us from treating every new protocol as a competitor. MCP and A2A are not rivals. One is about agent to tool. The other is about agent to agent. Once you see the layers, the architecture becomes much easier to reason about.

## MCP is becoming a real distributed systems protocol

The MCP 2026-07-28 specification was a big topic, and for good reason.

The headline change is a stateless protocol core. The old initialize exchange and session header are gone. Each request carries its protocol version, client identity and capabilities, so any server instance behind a normal load balancer can handle it.

That is a very backend friendly direction. It makes horizontal scaling simpler. But it also moves responsibility to us as builders. Application state does not disappear just because the protocol is stateless. It has to become explicit, through task IDs, workflow IDs, databases, object storage or durable workspaces.

There were other changes I appreciated as a platform engineer. Multi Round-Trip Requests let a server ask for missing input without holding open a bidirectional session. Gateway friendly headers let proxies and policy engines route and authorise requests without parsing JSON bodies. Long running work moves into a Tasks extension with durable handles. Authorisation rules are stronger, with better issuer validation, credential binding and step up scopes.

My takeaway was clear. MCP should now be treated as a versioned distributed systems protocol, not just a convenient tool calling API. That means thinking about idempotency, retries, lifecycle, isolation and cleanup from day one.

## Access control is not execution control

If I had to pick one sentence from the conference to pin above my desk, it would be this: access control is not execution control.

OAuth and IAM can tell you whether a capability may be called. They cannot tell you whether this specific action, in this specific context, should actually run. For that, you need deterministic rules, limits, approval gates, idempotency, audit records and fail closed behaviour.

This resonated deeply with my own work. In the incident platform I built, agents are read only by default. The fix agent can open a pull request, but it can never merge it. Every write or risky action needs human approval. Plain code converts raw logs into typed, citable evidence before agents reason over them, and a confidence gate decides whether an analysis is trustworthy enough to present.

Hearing similar ideas across sessions in Tokyo felt validating. The industry is converging on the same lesson: autonomous actions need verifiable delegation and explicit boundaries, not just an access token and good intentions.

The discussion around AP2, with cryptographically signed mandates for payments, made the same point in a different domain. When an agent acts on someone's behalf, we need evidence of what they authorised, not just proof that a call was authenticated.

## The trajectory is the unit of debugging

Another idea I keep coming back to is that the trajectory is the unit of debugging.

Static model benchmarks are not enough for long, tool using sessions. What matters is the full path the agent took: which tools it selected, whether it followed policy, where it looped, how many retries it needed, what it cost, and whether the final outcome was actually correct.

Sessions on trace based evaluation, using OpenTelemetry and tools like MLflow, showed how teams are comparing real multi turn behaviour rather than relying on benchmark scores alone. That feels like the right direction. If we cannot replay and inspect an agent run, we cannot honestly say we understand it.

It also changes what "done" means. Successful completion is not enough. Results need acceptance criteria, provenance and reproducible artifacts. Evidence should support both accepting and rejecting an outcome.

For anyone who has debugged a production incident at 3 AM, this will sound familiar. Logs that only tell you the final state are rarely enough. You need the story of how you got there.

## Memory needs structure, not just vectors

Memory was another recurring theme, and I was glad to see the conversation moving beyond chat history plus top-k vector retrieval.

Talks on graph and context memory proposed combining lexical search, vectors, graph relationships, provenance, decisions and recency. That makes sense to me. In incident diagnosis, the most useful memory is not just text that sounds similar. It is knowing which service failed, what changed before it, who approved the fix, and whether that fix actually worked.

Hybrid retrieval and context graphs can preserve those relationships. Durable agent workspaces were part of the same conversation, separating short lived sandboxes from persistent memory and artifacts, with snapshots, quotas and audit trails.

The message was consistent. State is a product feature. It needs design, not just storage.

## Efficiency is an architecture concern

I also appreciated how often efficiency came up, not as an afterthought, but as an architecture concern.

Every extra planning step, retrieval, reflection, retry and verifier call multiplies inference demand. Unnecessary model calls, oversized contexts and avoidable retries are simultaneously cost, latency and energy problems. The Lean Agentic AI framing stayed with me because it treats efficiency as engineering quality, not penny pinching.

Some of the most practical advice was also the simplest. Use deterministic code when model reasoning is not required. Right size the model for the task. Bound the context. Cache where you can. Curate the tool surface, because exposing every API endpoint increases context size and selection errors.

Good agent design is often about knowing where not to use an agent.

## What I am taking back to my own work

I left Tokyo with a notebook full of ideas, but a few stand out as things I want to apply directly.

First, separate protocol responsibilities. Use MCP for agent to tool and agent to data integration. Use A2A when independent agents need discovery, delegation and shared task lifecycles.

Second, treat the harness as part of the product. Version and evaluate prompts, model settings, tools, memory, routing, permissions and retry behaviour together.

Third, place controls at the execution boundary. Identity and authorisation are necessary, but they must sit alongside deterministic validation, approval gates, limits, idempotency, audit records and rollback.

Fourth, make state explicit. Long running work should survive retries, restarts and sandbox replacement.

Fifth, evaluate complete trajectories. Replay representative tasks and measure outcome, tool selection, policy compliance, latency, token use, retries and failure recovery.

And finally, treat instructions and tools as a software supply chain. MCP servers, Skills, AGENTS.md files and plugins can change behaviour or execute with real credentials. They need provenance, version pinning, review, least privilege and controlled promotion.

## Agents are growing up

AGNTCon + MCPCon Japan showed me a field in transition. The centre of gravity is shifting from isolated agent demos to production oriented systems built from protocols, harnesses, gateways, state services, evaluation pipelines and policy controls.

That is good news. It means the hard problems are now the ones good engineers know how to work on: boundaries, reliability, observability, security, cost and evidence.

Open protocols make components interoperable. But production quality still depends on disciplined engineering around the model.

I came to Tokyo asking how agents become trustworthy enough for production. I left with a clearer answer. We do not get there by trusting the model more. We get there by designing the system around it so trust can be verified.

That is the future I want to help build.
