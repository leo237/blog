---
layout: post
title: "Layered Agent Safety"
description: "No single control makes AI agents safe. Here's how to layer sandboxes, isolated compute, network controls, permissions and policy to get close."
---

Autonomous agents, especially those running without human oversight, can do real damage: by mistake, because of a prompt injection, or because the model decided to take an unconventional (and potentially malicious) path that a human may not take. Stopping the agent from doing something malicious is hard and some of the smartest people are trying to solve this problem -- the problem of alignment. 

One way to get around this is to build "scaffolding" around your agents to ensure they don't stray from their intent. The scaffolding can take many shapes -- prompts, memory architectures, rigid agent workflows etc. Broadly, there are two types: 
1. **Cognitive Scaffolding:** These are prompts, skills, memory etc. that influence agent behavior.
2. **Infrastructure Scaffolding:** These are sandboxes, permissions, authn/authz that govern where and how the agents run.

While the cognitive scaffolding will change and evolve over time, and potentially get smaller (e.g. [Boris Cherny](https://www.youtube.com/watch?v=qyPCVqFUyDo) talks about deleting your CLAUDE.md/AGENTS.md and skills every 3 to 6 months), setting up the right infrastructure scaffolding will be crucial for building trust and accelerating enterprise agent adoption. 

I think of agent safety as a probabilistic problem. We cannot prevent agents from doing something malicious 100% of the time. However, the aim should be to get as close as possible to it. The way you can do this is by adopting the age-old cybersecurity technique of defense in depth. I recently co-authored a blog post about [deploying AI Agents with layered security using Strands Box on AgentCore Runtime](https://aws.amazon.com/blogs/machine-learning/deploy-ai-agents-with-layered-policy-governed-isolation-using-strands-box-on-amazon-bedrock-agentcore-runtime/). In this post, I talk about the different layers, why they are important and the protection they offer.

![Concentric layers around an agent: OS sandbox, dedicated compute and private network, with a gateway as the only way out to the internet and tools](/assets/images/layered-agent-safety/layers.svg) 

## 1. OS Sandbox

Wrapping your agent in an OS-level sandbox (like Strands Box, nono.sh or NVIDIA OpenShell) gives you granular visibility into agent actions like filesystem access, local tool invocations & network requests. These sandboxes usually enforce restrictions using OS/kernel functionalities -- like Seatbelt on macOS or namespaces/seccomp/Landlock on Linux. The agent developer defines *policies* on what the agent can access in the filesystem, the tools it can invoke and the network requests that are allowed. Many sandboxes offer network interception at layer 7, allowing the agent developer to define fine-grained policies on the contents of the network requests. 

Let's take the example of an agent that you configure for your team that helps you read issues on GitHub, open PRs & merge them. With rich local visibility into the agent's actions, you can set a policy that allows the agent to raise a PR *only if* the local build succeeded. 

A sandbox also assists with credential injection -- ensuring that the agents don't handle credentials themselves. They are automatically injected on the requests' way out. However, as Section 3 explains, handling credentials outside the agent host is preferred.

## 2. Dedicated Agent Compute

While sandboxes provide strong isolation, the agent shares the kernel with the host. Agents can potentially exploit kernel vulnerabilities, if any, to escape the sandbox. In that case, the agent gets access to the host and everything else running on it. And if several agents share a host, one escape exposes them all. It's critical for agents to run in isolation from other agents or agent sessions. Giving each agent its own dedicated machine to run is the safest way, albeit expensive. MicroVMs give each session its own kernel at a fraction of the cost. Some of the popular solutions to run your agent in are Firecracker, Kata Containers and managed offerings like AWS Lambda MicroVMs or AWS Nitro Sandboxes. Google's gVisor takes a slightly different approach -- instead of running an entire microVM, it provisions a userspace application kernel that intercepts all syscalls and applies policies on them. 

## 3. Network

With the agent compute secured, the next layer to protect is the agent's network. There are two goals: (1) route all traffic through a gateway, and (2) block every other path out.

Redirecting network traffic through a gateway serves three purposes. First, it acts as a layer for credential injection. Injecting credentials outside the agent compute is essential to prevent credential exfiltration. For example, if you store your GitHub Personal Access Tokens (PAT) on the agent compute, the agent may inadvertently leak the credentials (or be tricked into doing so). Instead, give the agent compute access only to the gateway, and have the gateway add the PAT on the way out. Second, the gateway acts as a layer to enforce policies. These policies can be stateful (e.g. [Dogwood](https://github.com/dogwood-policy/dogwood)) or stateless (e.g. [Cedar](https://cedarpolicy.com)) and can operate at the L3, L4, or L7 networking layers. This way, the agent can't bypass these policies and they are always applied on egress network requests. Third, the gateway acts as an audit layer where all egress network requests from the agent compute are logged. While the on-host sandbox offers all three capabilities, the gateway offers another layer of security, in the event of a kernel escape. 

The second goal is to restrict the agent from accessing the broader internet. Several solutions exist -- you can place the agent in a locked-down Virtual Private Cloud (VPC), or you can configure a NetworkPolicy on Kubernetes. This is to ensure that the agent's egress traffic is restricted only to the gateway and there's no other path to the internet or another tool. 


## 4. Permissions

Following the principle of least privilege, each component of the agentic system should have the narrowest set of permissions. The credentials inside the sandbox (which the agent has access to) should not be real. Sandboxing solutions like Strands Box provision phantom tokens and offer to swap them with the real credential on the way out. Credentials on the compute should be limited to the bare minimum -- whatever permissions are required to invoke the gateway. If your telemetry does not flow via the gateway, then you may want to store the telemetry permissions on the compute as well with the OS sandbox managing the credentials. The gateway has to take care of auth from both directions. On the inbound, it must validate that the invoker is the agent (on AWS with SigV4 this is usually done with context keys like `aws:PrincipalArn`). On the outbound side, scope the gateway's credentials to what the agent needs. For our GitHub agent, that's a fine-grained PAT limited to the repos it works on and not a token with access to everything. Pair it with a branch ruleset on `main` that requires a human approval before merging, so the agent can open and merge PRs but can't ship code nobody reviewed. Lastly, don't share the gateway across agents unless you have a mechanism to prevent [confused deputy attacks](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html).


## 5. Policy

Policies can be static (rule-based) or dynamic. Static policies (e.g. block evil.com, or no more than 5 Slack messages to the same person per minute) are straightforward and deterministic, but dynamic policies are becoming important too. An example of a dynamic policy is detecting intent drift. Say a user asks the agent to get CI passing on their PR. The agent can't figure out why two tests are failing, so it deletes them, pushes, and reports that CI is green. Every tool call here looks normal -- edit a file, push a commit -- and the agent technically did what it was asked. Catching this means looking past the individual action to whether the outcome still matches what the user actually wanted. Another example of a dynamic policy is a Data Loss Prevention (DLP) system, where policies detect & stop the agent from leaking Personally Identifiable Information (PII) or other sensitive data. 


I've left the hardest problem for last -- authoring the right policies. Deciding the exact boundary of your agent -- what it should be able to do and what it shouldn't -- is hard. Restrict your agent too much, and it becomes useless. Give it broad permissions and you risk compromising your security. Depending on the use case, you may want to start with fairly broad permissions and slowly restrict over time or start restricted and open up with time -- with the latter being the safer of the two options. [AWS Greenlight](https://aws.amazon.com/greenlight/) offers a new approach where LLMs are used to translate business rules into policies and automated reasoning to prove that no sequence of agent actions can break them.

## Summary 

Agent safety is a probabilistic problem, and no single layer here will get you to 100%. But each one closes a gap the others leave open, and together they get you a lot closer. So don't let the number of layers scare you away from putting agents to work. Start somewhere -- sandbox your agent, route its traffic through a gateway, or write a handful of policies for the actions that worry you most. Then add to it as your agents take on more. You don't need a perfect setup on day one. You need one that's a little safer than it was yesterday.