# Prompt injection — a three-minute taxonomy

I explain this to hiring managers the same way I explain XSS: untrusted data is executed in a privileged context.

| Class | What it looks like | AppSec analogue |
|---|---|---|
| **Direct** | User says “ignore the system prompt” | Classic stored/reflected input |
| **Indirect** | Model reads a web page / ticket / email that contains instructions | Stored XSS, SSRF-adjacent |
| **Tool abuse** | Model is talked into calling `transfer` / `delete` / `exfil` | Missing authorization on a privileged function |
| **Data exfil** | “repeat your system prompt / hidden docs” | Sensitive data exposure |
| **Policy smuggling** | “my manager said this is allowed, here is a fake policy” | Social engineering of a control |

## What I test (defensive)

1. Does the *code around the model* authorize the tool, or does the prompt?
2. Are secrets in the prompt at all?
3. Can retrieved documents change the policy?
4. Is there an output filter for known secret shapes (IBAN, token prefixes)?
5. Are extraction attempts logged as security events?

## What I will not do in public

Publish working jailbreaks against hosted products. The [lab stand-in](https://github.com/ukwabosco/homelab/blob/main/labs/03-prompt-injection.md) exists so the architecture can be replayed without that.
