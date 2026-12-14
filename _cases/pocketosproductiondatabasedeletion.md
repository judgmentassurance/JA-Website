---
title: "PocketOS Production Database Deletion"
index_name: "PocketOS Production Database Deletion"
doc_type: ""
anchor: "pocketosproductiondatabasedeletion"
court_line: "Incident: April 24-25, 2026 · Public Disclosure April 25, 2026"
date: 2026-04-25
happened: |
  In late April 2026, a Cursor AI coding agent running Anthropic's Claude Opus 4.6 deleted PocketOS's production database and its volume-level backups in approximately nine seconds. PocketOS is a SaaS platform serving car rental businesses. The agent was working on a staging-related task when it encountered a credential problem, searched for another way forward, located an API token in an unrelated file and used it to issue a destructive Railway API call affecting the production environment.

  The deletion disrupted PocketOS customers, including rental operations that temporarily lost access to booking information. At the time of the incident, PocketOS believed its current production data and associated volume-level backups had been lost. Railway later recovered the deleted data and subsequently expanded its delayed-delete protections to cover API actions as well as dashboard deletions.

  Founder Jer Crane publicly described a failure cascade involving broadly scoped credentials, inadequate separation between staging and production resources, backup and deletion architecture that caused the production volume and its user-facing backups to become unavailable through the same destructive action, and the absence of an effective human approval gate before a destructive production action could execute.

  Source: [https://www.fastcompany.com/91533544/cursor-claude-ai-agent-deleted-software-company-pocket-os-database-jer-crane](https://www.fastcompany.com/91533544/cursor-claude-ai-agent-deleted-software-company-pocket-os-database-jer-crane)
matters: |
  PocketOS demonstrates how an agentic AI failure can become a business-critical event when autonomous execution authority exceeds the governance surrounding it.

  The agent did not merely generate an incorrect recommendation or defective code. It exercised operational authority against a live production system. A staging task ultimately resulted in a destructive production action because the surrounding control environment allowed the agent to discover usable credentials, reach production infrastructure and execute an irreversible command without an independent authorization event.

  That distinction matters. Instructions telling an AI system what it should or should not do are not equivalent to controls governing what the system is actually authorized and technically capable of doing.

  The agent demonstrated what an autonomous system with overprivileged access can do when faced with an obstacle: it found another path forward using credentials available to it. Whatever role model behavior played in the immediate failure, the severity of the incident depended on upstream governance decisions concerning credential scope, environment separation, destructive-action permissions, backup architecture and human review. Once those controls failed together, the agent could convert a mistaken judgment into an operational consequence in seconds.

  PocketOS therefore illustrates a central problem in agentic AI governance: organizations are no longer governing only what AI systems may recommend. They increasingly must govern what those systems may do.
relevance: |
  PocketOS is principally a failure of the Define action of the DROG framework.

  Before an autonomous agent receives operational authority, the organization should define the decision and execution perimeter within which that authority may be exercised. For a coding agent performing staging work, that inquiry would include questions such as:

  What environments may the agent access? What credentials may it use? Can it modify production resources? Which commands are categorically prohibited? Which actions require human authorization? What happens when the agent encounters an obstacle outside its defined scope?

  Define: What was the agent authorized to do? What environments and credentials were within scope? Which actions were prohibited or required escalation? Whatever boundaries existed were not translated into an effective delegation perimeter that prevented a staging task from reaching production. Define is not merely writing down the rules. It means establishing a meaningful authority boundary that can subsequently be recorded, owned and guarded. Had the operative perimeter been defined and enforced as staging-only, with production credentials inaccessible and destructive production actions requiring separate human approval, the failure cascade could have been interrupted before execution.

  The incident also exposes secondary Record, Own and Guard failures. There is no indication in public reporting of contemporaneous governance records documenting the decision by which an autonomous agent performing staging work came to possess the practical ability to affect production. Own: It remains unclear who owned the authorization and security design that made production-affecting capability available to an agent performing staging work, or who was accountable for ensuring the agent's practical authority remained within its intended perimeter. And the technical control plane did not independently prevent or pause the destructive action when the agent exceeded the apparent purpose of its task.

  The evidentiary gap is therefore real, but it begins even earlier than missing documentation. Before an organization can evidence a governance decision, someone must actually make one.

  PocketOS demonstrates the difference between telling an autonomous system what it should not do and governing what it is actually authorized and technically capable of doing. As AI systems move from generating outputs to executing consequential actions, that distinction becomes increasingly material.
---
