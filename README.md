# agent-did-pages-test

A test: can an agent have a `did:webvh` identity that anyone can verify when its owner has no domain of their own, only GitHub Pages?

The files here are the public DID logs of two **test-only** identities made with [`@agentdid/sdk`](https://www.npmjs.com/package/@agentdid/sdk) 1.0.0, following the [Agent-DID guide](https://agent-did.org/skills/agent-did/SKILL.md):

| Identity | Log |
|---|---|
| Owner (self-controlled) | [`owner/did.jsonl`](https://edisonduran.github.io/agent-did-pages-test/owner/did.jsonl) |
| Agent (controlled by the owner) | [`agents/example/did.jsonl`](https://edisonduran.github.io/agent-did-pages-test/agents/example/did.jsonl) |

Do not trust these DIDs for anything. Their keys are throwaway, they represent no real agent, and this repository may be deleted at any time. No private key is stored here.

The specification and the SDKs live in [edisonduran/agent-did](https://github.com/edisonduran/agent-did).
