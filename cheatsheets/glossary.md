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
