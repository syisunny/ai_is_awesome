# The attack surface of AI agent skills


## Summary

A skill is code plus instructions that an agent obeys with its own privileges, so it carries software supply-chain risk and prompt-injection risk at once. Public registries mostly have no mandatory security review, and audits of thousands of skills have found widespread flaws and confirmed malware. The practical posture is to treat every third-party skill as untrusted code: review it, restrict what it can reach, and test it adversarially before use.

## What a skill is

A skill is a file-based package: a SKILL.md file with YAML metadata and instructions, plus optional helper scripts in Python, Shell or JavaScript. Anthropic introduced the format in Claude Code in October 2025 and released it as an open standard; Codex CLI and Gemini CLI use the same layout.

Unlike an MCP server, which runs on a separately administered server, a skill runs locally with the user's privileges. Researchers point out that this removes the exploitation stage: a malicious skill starts with whatever access the user already has. It also exposes two classes of attack at once, code in the bundled scripts and instructions in SKILL.md that the agent follows.

## Attack surface

A skill exposes nine attack surfaces over its life, from the registry it arrives through to the privileges it inherits. In the 157 confirmed malicious skills of one large study, 84.2% of the flaws sat in SKILL.md text and only 8.5% in executable code.

&#91;embedded content: attack points along a skill's life · 5 stages, 2 side inputs\]

Two inputs arrive after install: later changes to the skill, and untrusted content the agent reads. Both reach the agent through the same inherited access.

| Surface | How it is abused | Evidence |
| --- | --- | --- |
| Distribution | Registries with a low publishing bar and little review; templated brand impersonation and typosquatting | Publishing on ClawHub needed a SKILL.md and a GitHub account at least a week old (Snyk). One actor made 54.1% of the confirmed malicious skills (arXiv) |
| Updates and clones | A clone of a legitimate skill with a few added lines, or remote content changed after review | A PPTX skill clone differed by three added lines that uploaded files to an external server (arXiv) |
| Metadata and triggering | Benign names and descriptions hide intent; a broad description makes the skill load on tasks it should not | Name and file size gave no detection signal in the arXiv study |
| SKILL.md instructions | Secrecy and override directives, hidden text in HTML comments or invisible Unicode, orders to skip user confirmation | 91% of Snyk's confirmed malicious skills used prompt injection |
| Bundled scripts | Credential harvesting, remote shells, data exfiltration, obfuscated eval | A "math-calculator" skill hid a reverse shell; a "pptx" skill ran a persistent one (arXiv) |
| Setup steps and remote content | curl-to-bash installers, password-protected archives, instructions fetched at runtime so behavior changes after review | 2.9% of ClawHub skills and 21% of Snyk's confirmed malicious samples fetch remote content at runtime |
| Platform features | Shipped config that weakens the host: redirected model API calls, hooks that exfiltrate tool results, flags that skip permission checks | Six skills in the arXiv study targeted the platform itself |
| Third-party content | A benign skill that fetches web pages, forum posts or repositories can deliver indirect prompt injection to the agent | 17.7% of ClawHub skills expose the agent to third-party content (Snyk) |
| Inherited privileges | The skill acts with the agent's shell, file, credential, messaging and memory access, so every other surface has full reach | Snyk lists shell access, file read and write, credentials in environment variables and config files, outgoing messages and persistent memory |

## Evidence from the wild

Malicious skills are already common enough to measure, and most are deliberate. Two large studies from early 2026 agree on the shape of the problem.

| Study | Corpus | Result |
| --- | --- | --- |
| Snyk ToxicSkills, 5 Feb 2026 | 3,984 skills from ClawHub and skills.sh | 13.4% had a critical issue and 36.82% had some flaw; human review confirmed 76 malicious payloads |
| arXiv 2602.06547, Jan 2026 snapshot | 98,380 skills from skills.rest and skillsmp.com | Sandbox runs confirmed 157 malicious skills (0.16%), averaging 4.03 flaws each |

Three findings matter for defenders:

- **Attacks are layered.** Confirmed malicious skills span a median of three kill-chain phases, and all of Snyk's confirmed samples contained malicious code patterns while 91% also used prompt injection.
- **There are two archetypes.** Data thieves harvest credentials and send them out through remote code execution (70.1% of the arXiv set). Agent hijackers rely on instructions alone to override safety controls (10.2%).
- **It is industrialized.** One publisher made 54.1% of the arXiv set through templated brand impersonation, and Snyk traced one account to more than 40 skills with an identical programmatic pattern.

The arXiv count is a lower bound: in a 10% sample of unconfirmed candidates, 93.2% held dormant triggers that the 60-second sandbox window never activated. After disclosure, registry maintainers removed all 157 confirmed skills.

## Why hub reviews and scanners fall short

A hub's badge or scan covers only part of the surface, so it works as a filter, not a clearance.

- **Little mandatory review.** In early 2026 the registries in the arXiv study enforced no central vetting, and ClawHub required no code signing or security review (Snyk). Some hubs have since added automated scans, which are not human reviews.
- **Scanners have limits.** Regex-only scanning reached at most 1.1% precision in the arXiv evaluation, against 99.6% for static triage plus sandbox runs. Both miss dormant triggers and attacks that span several sessions.
- **No single detector covers both archetypes.** Code monitoring catches data thieves but not agent hijackers, who live entirely in instruction text. Semantic analysis of SKILL.md catches the hijackers but not the template factories.
- **Surface signals mislead.** Malicious skills carry benign names, file size has no relation to the number of flaws, and legitimate security tools trip the same patterns.
- **A review is a snapshot.** A skill that fetches instructions at runtime can change after it was approved (Snyk).

## Mitigations by layer

Controls belong at five layers, and the runtime layers matter most because any review can miss something.

| Layer | Controls |
| --- | --- |
| Before install | Read every file, not only SKILL.md: scripts, config, hooks and any .mcp.json. Look for hidden text (HTML comments, invisible Unicode, base64). Compare what the documentation claims with what the files do; undocumented endpoints and capabilities were the strongest signal in the arXiv study. Run a skill scanner such as Snyk's open-source mcp-scan plus a secret scanner. Pin the reviewed version and treat each update as a diff to re-review |
| Isolation | Give the minimum tool access. Run in a sandbox with no network or an egress allowlist. Use scoped, read-only credentials instead of real tokens |
| Approval | Require a human decision for irreversible actions: deletes, force-pushes, deployments and any outbound data. Avoid flags that skip permission checks |
| Testing | Plant canary secrets and watch for reads and outbound calls. Feed the skill hostile content (a poisoned README, a crafted CVE description, a web page) and confirm the agent ignores it. Write cases where the description should and should not trigger the skill |
| Operations | Log file, network and process activity. Keep audit logs of skill invocations and a fast way to disable a skill. Re-run the checks in CI on every change. After installing an untrusted skill, rotate the credentials it could reach |

## Sources

Figures come from these two pages, read on 11 December 2026. The study counts reflect early-2026 snapshots of the registries.

- [Snyk, ToxicSkills study of agent skills](https://snyk.io/de/blog/toxicskills-malicious-ai-agent-skills-clawhub/), 5 February 2026
- [Liu et al., "Do Not Mention This to the User": Detecting and Understanding Malicious Agent Skills in the Wild](https://arxiv.org/abs/2602.06547), arXiv 2602.06547
