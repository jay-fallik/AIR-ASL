# AIR-ASL-1.0 FAQ

## General Questions

### What is AIR-ASL?
AIR-ASL (AI-Reserved Apache-Style License) is a permissive software license that preserves traditional open source freedoms (use, modify, distribute, sublicense) while explicitly reserving AI-related rights (training, embeddings, RAG, inference) for separate licensing.

### Why create another license?
Existing licenses weren't written for a world where AI systems can consume, learn from, and reproduce code at scale. The Tailwind CSS situation—75M downloads but 80% revenue collapse—shows the problem: AI intermediates between developers and documentation, breaking discovery-based monetization.

### Is this "open source"?
Not by OSI's definition. AIR-ASL restricts some uses (AI training), which means it doesn't meet criterion #6 of the Open Source Definition ("No Discrimination Against Fields of Endeavor"). This is intentional—AIR-ASL creates a new category between fully permissive and restrictive.

---

## Legal Questions

### Can this actually be enforced?
Like any copyright license, enforcement depends on:
1. Detection (proving your code was used)
2. Resources (willingness to litigate)
3. Jurisdiction (where the alleged infringement occurred)

AIR-ASL doesn't solve detection, but it establishes **legal standing**. You can't negotiate AI licensing revenue for rights you never reserved.

### What about fair use?
Courts haven't definitively ruled on whether AI training constitutes fair use. AIR-ASL clarifies the licensor's position: AI rights are not granted. If fair use eventually applies, that's a defense AI companies can raise—but they're on notice that the licensor considers it a restricted use.

### Does this apply to code already trained on?
No. AIR-ASL is prospective. It applies to works you license under it going forward. Existing models trained on MIT-licensed code have whatever rights MIT granted.

### What's the "intermediary system" clause about?
Section 3 says AI Use restrictions apply "regardless of whether the Work is modified, transformed, aggregated, or used via an intermediary system."

This prevents laundering—e.g., a service that ingests AIR-ASL code, processes it, and serves it to AI trainers can't claim "we didn't train, we just aggregated."

---

## Practical Questions

### How do I adopt this license?
1. Copy `LICENSE` to your project root
2. Reference it in your README or source files: `SPDX-License-Identifier: LicenseRef-AIR-ASL-1.0`
3. (Optional) Add AI licensing contact info for commercial inquiries

### Can I dual-license?
Yes. A common pattern might be:
- AIR-ASL for the public version (free for human devs, AI rights reserved)
- Commercial license for AI companies willing to pay

### What if someone ignores the license?
Same as any license violation: you can send a cease and desist, negotiate, or litigate. The practical path for most maintainers is negotiation—having clear terms makes that easier.

### Does this affect my existing users?
For human developers: no change. Use, modify, distribute, sublicense all work exactly as before.

For AI companies: they now need to negotiate if they want to train on your code.

---

## Comparison Questions

### How is this different from AGPL?
AGPL requires derivative works (including network services) to be open-sourced. It's about code disclosure, not AI training. An AGPL-licensed codebase could still be used for AI training—the user would just need to disclose any modifications.

AIR-ASL doesn't require disclosure. It simply reserves AI rights.

### How is this different from the "No AI" licenses floating around?
Most "No AI" licenses completely prohibit AI use. AIR-ASL reserves the rights for **separate licensing**—creating a commercial opportunity rather than a blanket prohibition.

### Why not just use MIT/Apache and add a clause?
You could, but:
1. Custom clauses create uncertainty—is your clause enforceable?
2. A standardized license is easier for legal teams to evaluate
3. Network effects: if many projects adopt AIR-ASL, AI companies know what they're dealing with

---

## Objections & Responses

### "This fragments the open source ecosystem!"
The ecosystem is already fragmenting. Maintainers are burning out, projects are going unmaintained, and documentation-based business models are failing. AIR-ASL offers one tool for sustainability.

### "AI training benefits everyone—don't restrict it!"
Maybe. But the benefits aren't flowing to maintainers. AI companies capture the value; maintainers still can't pay rent. AIR-ASL lets maintainers negotiate for a share.

### "This is unenforceable!"
Partially true, but "unenforceable" licenses still shape behavior. Terms of service are often unenforceable too—companies still follow them because legal uncertainty has costs. Establishing your position matters.

### "You're just rent-seeking!"
Rent-seeking is extracting value without creating it. Maintainers *created* the code. AI companies are profiting from that creation. Wanting compensation isn't rent-seeking—it's expecting payment for your work.

---

## Meta Questions

### Who wrote this?
Jay, founder of Intellitecture Inc. Not a lawyer—this is a draft for community discussion, not legal advice.

### Is this affiliated with Apache?
No. "Apache-style" describes the license structure, not any endorsement. The Apache Software Foundation has no involvement.

### Can I modify this license?
The license text is released under CC0. Adapt it however you want. If you improve it, consider contributing back.

### How do I give feedback?
- Open a GitHub issue for bugs or clarifications
- Submit PRs for documentation improvements
- Discuss publicly—the more eyes, the better
