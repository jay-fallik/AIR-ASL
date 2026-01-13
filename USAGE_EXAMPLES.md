# AIR-ASL-1.0 Usage Examples

## Basic Adoption

### 1. Add LICENSE file

Copy `LICENSE` to your project root. Done.

### 2. Reference in README

```markdown
## License

This project is licensed under [AIR-ASL-1.0](./LICENSE).

- **Human developers**: Free to use, modify, distribute, and sublicense
- **AI training**: Requires separate commercial license
```

### 3. Reference in source files

```javascript
// SPDX-License-Identifier: LicenseRef-AIR-ASL-1.0
// Copyright (c) 2026 Your Name
```

```python
# SPDX-License-Identifier: LicenseRef-AIR-ASL-1.0
# Copyright (c) 2026 Your Name
```

---

## package.json

```json
{
  "name": "your-package",
  "version": "1.0.0",
  "license": "SEE LICENSE IN LICENSE",
  "repository": {
    "type": "git",
    "url": "https://github.com/you/your-package"
  }
}
```

Note: npm doesn't recognize AIR-ASL-1.0, so use the `SEE LICENSE IN LICENSE` convention.

---

## Cargo.toml (Rust)

```toml
[package]
name = "your-crate"
version = "1.0.0"
license = "LicenseRef-AIR-ASL-1.0"
license-file = "LICENSE"
```

---

## pyproject.toml (Python)

```toml
[project]
name = "your-package"
version = "1.0.0"
license = {file = "LICENSE"}
classifiers = [
    "License :: Other/Proprietary License",
]
```

---

## Dual Licensing Example

For projects that want to offer both free (human dev) and commercial (AI) options:

### README.md

```markdown
## License

This project uses dual licensing:

### For Human Developers
Licensed under [AIR-ASL-1.0](./LICENSE). Free to use, modify, distribute, and sublicense.

### For AI Companies
AI training, embedding, RAG, and inference require a commercial license.

**Pricing:**
- Small models (<1B parameters): $X/year
- Medium models (1B-10B): $Y/year  
- Large models (>10B): Contact for enterprise pricing

Contact: licensing@yourcompany.com
```

---

## robots.txt + LICENSE Combo

If you want to signal to AI crawlers *and* establish legal terms:

### robots.txt
```
# AI training crawlers - please respect our license terms
User-agent: GPTBot
Disallow: /

User-agent: ChatGPT-User
Disallow: /

User-agent: anthropic-ai
Disallow: /

User-agent: Claude-Web
Disallow: /

User-agent: CCBot
Disallow: /
```

### Note
robots.txt is a request, not enforcement. AIR-ASL provides the legal backing that robots.txt lacks.

---

## Documentation Site Header

For projects with documentation websites:

```html
<footer>
  <p>
    Code licensed under <a href="/LICENSE">AIR-ASL-1.0</a>. 
    Documentation licensed under <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.
  </p>
  <p>
    AI training rights available under <a href="/ai-licensing">commercial terms</a>.
  </p>
</footer>
```

---

## NOTICE File (Optional)

For larger projects, add a NOTICE file:

```
Your Project Name
Copyright (c) 2026 Your Name or Company

This project is licensed under the AI-Reserved Apache-Style License (AIR-ASL-1.0).
See the LICENSE file for the full license text.

AI Use Notice:
Use of this project for AI training, fine-tuning, embeddings, retrieval-augmented 
generation (RAG), model distillation, or inference requires a separate commercial 
license. Contact licensing@yourcompany.com for terms.

This license is not affiliated with or endorsed by the Apache Software Foundation.
```

---

## Migration from MIT/Apache

If you're switching an existing project:

### 1. Communicate the change

```markdown
## License Change Notice (v2.0+)

As of version 2.0, this project is licensed under AIR-ASL-1.0.

**What this means:**
- For human developers: Nothing changes. Use, modify, distribute freely.
- For AI companies: Training requires a commercial license.

**Previous versions:** Versions 1.x remain under MIT license.

**Why:** [Link to your explanation—sustainability, Tailwind situation, etc.]
```

### 2. Tag the last MIT version

```bash
git tag v1.9.0-final-mit
git push --tags
```

### 3. Update LICENSE and bump version

Commit the new LICENSE file with your v2.0 release.

---

## Questions?

See [FAQ.md](./FAQ.md) or open an issue.
