# Security + AI Glossary

Starter definitions from Day 1 news. Rewrite each one in my own words as I learn more.

## Vulnerability terms

- **CVE**: a public ID for a specific security flaw, like CVE-2026-61500. Lets everyone refer to the same bug.
- **CVSS**: a 0-10 score for how severe a flaw is. 9.0 and above is critical.
- **CISA KEV**: the US government list of flaws that are being exploited right now. Defenders patch these first.
- **Zero-day**: a flaw attackers exploit before a fix exists.
- **RCE (remote code execution)**: an attacker can run their own commands on a machine from afar. Usually the worst kind.

## Attack terms

- **Persistence**: how an attacker keeps access after the first break-in, for example adding their own SSH key to a server.
- **Supply chain attack**: attacking the software or packages that people trust and install, instead of attacking the victim directly.
- **Typosquatting**: publishing a malicious package with a name almost identical to a popular one.
- **MSP (managed service provider)**: a company that runs IT for other companies. Breaking into one can give access to many victims.
- **Remote access tool**: software like ScreenConnect that lets someone control a computer remotely. Useful for IT, abused by attackers.

## AI security terms

- **LLM**: large language model, the AI behind chatbots.
- **Prompt injection**: tricking an AI into following an attacker's instructions instead of the developer's. Direct: the attacker types it. Indirect: it hides in a web page, email or document the AI reads.
- **Jailbreaking**: getting a model to ignore its safety rules. Different from prompt injection, which targets the app built around the model.
- **LLMjacking**: stealing access to someone's AI service or API keys to run models on their bill.
- **AI agent**: an AI that can use tools and take actions, not just chat. More power means more damage if it is tricked.
- **Sandbox**: a restricted environment so that a mistake or attack cannot harm the real machine.

## Networking terms (add from TryHackMe)

- (fill in: network, IP address, router, switch, protocol)
## Case study: Django / GeoDjango CVEs (Day 3)

- **CVE-2026-15307**: the initial vulnerability. Could let attackers write files on the server through GeoDjango raster parsing.
- **CVE-2026-87890**: an incomplete fix. Addressed the earlier issue but left another weakness that could enable SSRF.
- **CVE-2026-124827 (Django4Shell)**: critical. Found another weakness in the RasterField assignment process, potentially allowing arbitrary file writes and RCE.
- **SSRF (server-side request forgery)**: tricking a server into making requests on the attacker's behalf, for example to internal systems.
- **Incomplete fix**: a patch that closes one path but leaves a related weakness, so the same bug family comes back as a new CVE.
- **Least privilege**: give each account only the access it needs. Roles help, but a low-privilege account must not be able to reach code execution.
