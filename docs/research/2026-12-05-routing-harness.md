# Routing harness research, 5 December 2026 (revision 2)

Decision page: https://claude.ai/artifact/9za1wzBAkAECXpNRJvdZai (private to Janie until shared)

1. Sean's question. (i) Kratexa's own Catalyst code: API only, and today no model call at all (ruling OQ-014 plus a failing-build test in `global-pm-app/functions/rollup/test/no-interpreter.test.js`). (ii) A Claude Code session under someone's login: subscription possible (`claude -p` and the Agent SDK still draw on plan limits, support article of 30 Oct 2026), but Kratexa has no way to start one yet (BUG-017, substrate decision open).
2. Real usage (27 Nov to 4 Dec, 17.45B tokens, 83% Opus, 97.9% cache reads) would cost about $18.6k a month at API list prices. Moving Opus sub-agents to Sonnet 5.5 saves about $2.4k of that; everything on Sonnet is about $10.7k.
3. Claude Code can only drive Claude models, so OpenAI, Gemini and Grok enter as tools a Claude session calls (design and video), on a named person's plan or a capped API key, never in Kratexa's Catalyst code.
4. Three designs: (1) model choice in the crbiz-pm launcher, do now; (2) other vendors as tools via launcher and a plugin skill or MCP, pilot; (3) Kratexa as dispatcher with a worker outside Catalyst, hold until the substrate question is decided.
5. Not verified: current agent files and hooks, Fair's rules on sending client data to model vendors, OpenAI, Google and xAI residency, Veo and xAI prices (search summaries only), connector behaviour on an API-key session.
