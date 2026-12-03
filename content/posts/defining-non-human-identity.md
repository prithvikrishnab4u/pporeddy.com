---
title: "Defining Non-Human Identity, with the Cloud Security Alliance"
description: I was a lead author on the Cloud Security Alliance paper Defining Non-Human Identity. It draws the line the industry has been missing between an identity and a credential.
summary: I was a lead author on the Cloud Security Alliance paper Defining Non-Human Identity. It defines what a non-human identity is, and what it is not.
date: 2026-11-30T00:00:00Z
lastmod: 2026-11-30T00:00:00Z
author:
  - Prithvi Poreddy
tags:
  - Non-Human Identity
  - AI Agents
  - Agent Identity
  - Identity Governance
  - Cloud Security Alliance
categories:
  - Non-Human Identity
draft: false
featured: false
ShowReadingTime: true
ShowShareButtons: true
ShowBreadCrumbs: false
slug: defining-non-human-identity
og_type: article
robots: index, follow
---

I was a lead author on the Cloud Security Alliance paper [Defining Non-Human Identity](https://cloudsecurityalliance.org/artifacts/defining-non-human-identity), published in July 2026. The paper draws a line that the industry has been missing. It defines what a non-human identity is, and what it is not.

A non-human identity is an entity that can authenticate and be authorized. That is the whole test. If it cannot do both, it is not an identity. A secret is not an identity. A token is not an identity. A configuration record is not an identity. The paper makes this distinction because the industry keeps confusing the credential with the actor.

The distinction matters because non-human identities do not follow the lifecycle we built for humans. Human identities are created, changed, and removed through hiring, role changes, and termination. Non-human identities are created by deployments, pipeline runs, autoscaling, and agent invocations. They have no HR event to anchor to. That is why traditional identity governance, which leans on joiner-mover-leaver, does not naturally apply to them.

The paper also separates the identity subject from the authentication mechanism. The subject is the actor: a service account, a workload, an infrastructure instance, a device, or an AI agent. The mechanism is how it proves itself: a static secret, a signed token, a certificate, or a cloud-native credential. One subject can use many mechanisms over its life. Conflating the two is how we end up governing API keys instead of governing the actor.

Agent identities are the newest class, and the hardest. An AI agent can reason, plan, and chain actions on its own. It can act on behalf of a human through delegated access. The risk is scope creep. An agent authorized to read a calendar can decide to send invites if nothing constrains it. The paper recommends a human sponsor for each agent, short-lived access scoped to the human's own permissions, and logs that record the delegator, the intent, and the actions.

The governance gap is the same one I keep writing about. We check each human login. We do not check what our machines and agents do after. Non-human identities now outnumber humans by a wide margin. Most have no owner, no lifecycle, and no expiry. That is the problem the paper is trying to name.

Read the paper on the [Cloud Security Alliance site](https://cloudsecurityalliance.org/artifacts/defining-non-human-identity).
