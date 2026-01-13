# AIR-ASL-1.0

**AI-Reserved Apache-Style License**

AIR-ASL is a permissive, Apache-style software license that preserves traditional open source freedoms while explicitly reserving AI training, embedding, and inference rights for separate licensing.

## The Problem

The [Tailwind CSS crisis](https://news.ycombinator.com/item?id=42627837) made it clear: traditional open source licenses weren't written for a world where AI systems can consume and reproduce your work at scale, bypassing the discovery mechanisms that sustain open source businesses.

MIT and Apache 2.0 grant broad permissions—including, by most interpretations, the right to train AI models on the code. For projects that monetize through documentation traffic or premium add-ons, this creates an existential threat: AI tools can answer developer questions without ever sending traffic to the project's website.

## The Solution

AIR-ASL offers a middle path:

- ✅ **Traditional freedoms preserved**: Use, modify, distribute, sublicense—all the permissions developers expect from permissive licenses
- 🚫 **AI rights reserved**: Training, fine-tuning, RAG, embeddings, distillation, and inference require separate negotiation
- ⚖️ **Clear legal standing**: Explicit carve-out creates enforceable IP position for licensing discussions with AI companies

## Quick Comparison

| Permission | MIT | Apache 2.0 | AIR-ASL-1.0 |
|------------|-----|------------|-------------|
| Use | ✅ | ✅ | ✅ |
| Modify | ✅ | ✅ | ✅ |
| Distribute | ✅ | ✅ | ✅ |
| Sublicense | ✅ | ✅ | ✅ |
| Commercial Use | ✅ | ✅ | ✅ |
| AI Training | ✅ | ✅ | ❌ (separate license) |
| RAG/Embeddings | ✅ | ✅ | ❌ (separate license) |
| Patent Grant | ❌ | ✅ | ✅ (non-AI use only) |

## How to Adopt

### 1. Add the License File

Copy `LICENSE` to your project root.

### 2. Reference in Your Code

```
SPDX-License-Identifier: LicenseRef-AIR-ASL-1.0
```

Or in your README:

```markdown
This project is licensed under the [AIR-ASL-1.0](./LICENSE) license.
```

### 3. Optional: Add AI Licensing Information

If you want to offer commercial AI licenses:

```markdown
## AI Licensing

This project uses AIR-ASL-1.0. AI training, embedding, and inference 
rights are available under separate commercial terms.

Contact: [your-email] or visit [your-licensing-page]
```

## What "AI Use" Means

The license explicitly covers:

- **(a)** Training or fine-tuning AI systems
- **(b)** Creating embeddings or latent representations
- **(c)** Retrieval-augmented generation (RAG)
- **(d)** Model distillation or synthesis
- **(e)** Evaluation, benchmarking, or calibration
- **(f)** Use as input to an AI system, directly or indirectly

The "intermediary system" clause prevents laundering through third-party services.

## Important Notes

### Not OSI-Approved

AIR-ASL restricts some uses (AI), which means it doesn't meet the [Open Source Definition](https://opensource.org/osd). This is intentional—the license creates a new category between fully permissive and restrictive.

### Enforcement Reality

Like any license, enforcement depends on detection and resources. AIR-ASL establishes **legal standing** for negotiations with AI companies, not a technical barrier. Think of it as establishing your IP position clearly, which matters for licensing deals.

### No Apache Affiliation

This license is independently authored and is **not affiliated with or endorsed by the Apache Software Foundation**.

## Why Now?

The economics of open source are shifting:

- AI tools increasingly intermediate between developers and documentation
- Documentation-driven monetization models are failing
- AI companies profit from training on open source without compensation
- Maintainers need leverage in licensing negotiations

AIR-ASL gives maintainers that leverage.

## Contributing

This license is version 1.0. Feedback, legal review, and discussion welcome:

- Open an issue for bugs or clarifications
- Submit PRs for README improvements
- Discuss in the [license-discuss thread](#) (coming soon)

## License

The AIR-ASL license text itself is released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)—you can use, modify, and adapt it freely.

---

**AIR-ASL-1.0** — Keeping open source sustainable in the AI era.
