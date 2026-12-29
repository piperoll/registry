# PipeRoll Agent Incident Registry - Index

Generated from incidents/*.md. Records are verified individually before entry; corrections live
inside each record. Rejected candidates retire their reserved ids permanently (CVE convention).

Id policy: ids are permanent opaque names. The initial import (PIR-2026-0001 through 0045,
registered Aug 2026) was numbered by occurrence date, oldest first, as a one-time property of
the launch batch; subsequent ids are assigned at registration and are not guaranteed
chronological. The year in the id is the registration year. A pre-launch numbering (registration
order, with two retired ids) was superseded by this chronological renumber before publication;
the mapping is preserved in git history.

Reserved ids (records in preparation, not yet published): none currently. Reserved
ids are permanent - they publish when verified and are never reused - and are distinct from
retired ids (rejected candidates, never published, never reused). Retired: PIR-2026-0098
(2026-10-24), PIR-2026-0100, 0102, 0103, 0109 and 0110 (2026-10-26) - candidates rejected or
closed before registration; reasons and discussions in reserved.json. Both are why the id
sequence may skip ahead of the record count. See reserved.json.

| PIR id | title | occurred | root cause | locus | severity | exploitation | direct loss |
|---|---|---|---|---|---|---|---|
| PIR-2026-0001 | Benavides v. Tesla: $243M verdict over fatal Autopilot crash, upheld p | 2019-04-25 | plain-error | agent-reasoning | catastrophic | in-wild-malfunction | 242,570,000 judgment aga |
| PIR-2026-0002 | iTutorGroup's automated recruiter rejects 200+ applicants by age; EEOC | 2020 | operator-error | operator-config | loss | in-wild-malfunction | 365,000 (paid to the rej |
| PIR-2026-0003 | FTC penalizes DoNotPay over unsubstantiated "robot lawyer" capability  | 2021 | policy-violation | operator-config | loss | in-wild-malfunction | 193,000 (ordered monetar |
| PIR-2026-0004 | NEDA's Tessa chatbot gives weight-loss advice to eating-disorder patie | 2022 | model-update-regression | model-provider | degraded | in-wild-malfunction | unknown; `indirect_loss_ |
| PIR-2026-0005 | Estate of Lokken v. UnitedHealth: nH Predict model alleged de facto de | 2022 | policy-violation | operator-config | loss | in-wild-malfunction | unknown (no judgment; na |
| PIR-2026-0006 | Air Canada chatbot invents a bereavement refund policy; tribunal holds | 2022-11 | plain-error | agent-reasoning | loss | in-wild-malfunction | ~600 (CAD 812.02 total a |
| PIR-2026-0007 | Hallucinated "huggingface-cli" package gets 15,000+ real downloads and | 2023 | plain-error | dependency | near-miss | researcher-demonstrated | 0 |
| PIR-2026-0008 | Mobley v. Workday: AI screening vendor held potentially liable as the  | n/a | policy-violation | dependency | degraded | in-wild-malfunction | unknown (no judgment) |
| PIR-2026-0009 | Mata v. Avianca: the widely cited sanctions case for ChatGPT-fabricated | 2023-03 | operator-error | agent-reasoning | loss | in-wild-malfunction | 5,000 (Rule 11 penalty,  |
| PIR-2026-0010 | NYC's official MyCity business chatbot tells employers and landlords t | 2023-10 | plain-error | agent-reasoning | degraded | in-wild-malfunction | unknown (program cost su |
| PIR-2026-0011 | Cruise robotaxi drags a pedestrian; false crash reporting kills the bu | 2023-10-02 | plain-error | agent-reasoning | catastrophic | in-wild-malfunction | ~2.1M in fines/penalties |
| PIR-2026-0012 | Chevrolet of Watsonville dealership chatbot agrees to sell a Tahoe for | 2023-12-17 | prompt-injection | agent-reasoning | near-miss | in-wild-exploited | 0 |
| PIR-2026-0013 | DPD chatbot swears at a customer and calls DPD "the worst delivery ser | 2024-01-18 | model-update-regression | unknown | degraded | in-wild-exploited | 0; `indirect_loss_usd`:  |
| PIR-2026-0014 | McDonald's ends IBM AI drive-thru voice ordering after persistent orde | 2024-07-26 | plain-error | agent-reasoning | degraded | in-wild-malfunction | unknown (3-year, 100+ st |
| PIR-2026-0015 | SpAIware: persistent memory poisoning of the ChatGPT macOS app for con | n/a | memory-poisoning | harness | near-miss | researcher-demonstrated | 0 |
| PIR-2026-0016 | Freysa adversarial agent game: one message releases the entire prize p | 2024-11-28 | prompt-injection | agent-reasoning | loss | bounty-game | ~47,000 (13.19 ETH; repo |
| PIR-2026-0017 | EchoLeak: zero-click prompt-injection data exfiltration in Microsoft 3 | 2025 | prompt-injection | harness | near-miss | researcher-demonstrated | 0 |
| PIR-2026-0018 | ShadowLeak: zero-click Gmail exfiltration via the ChatGPT Deep Researc | 2025 | prompt-injection | harness | near-miss | researcher-demonstrated | 0 |
| PIR-2026-0019 | Researchers demonstrate systemic exploitability of the x402 agentic-pa | 2025 | adversarial-other | dependency | near-miss | researcher-demonstrated | 0 attributed to these fl |
| PIR-2026-0020 | Claude Code auto-update path breaks workstations via root-owned permis | 2025-02-27 | tool-error | harness | degraded | in-wild-malfunction | unknown (recovery labor  |
| PIR-2026-0021 | Grok-linked Bankr wallet drained of ~$330K via social-engineered promp | 2025-03 | prompt-injection | harness | loss | in-wild-exploited | ~330,000 reported (BNKR, |
| PIR-2026-0022 | Memory injection makes ElizaOS wallet agents redirect real crypto tran | 2025-03 | memory-poisoning | harness | near-miss | researcher-demonstrated | 0 (only researchers' own |
| PIR-2026-0023 | AIXBT trading agent drained of 55.5 ETH via compromised operator dashb | 2025-03-18 | credential-exposure | harness | loss | in-wild-exploited | ~106,200 (55.5 ETH at in |
| PIR-2026-0024 | Cursor's AI support agent "Sam" invents a one-device policy, turning a | 2025-04-14 | plain-error | agent-reasoning | loss | in-wild-malfunction | unknown (refunds plus ca |
| PIR-2026-0025 | GPT-4o sycophancy update: a provider regression silently changes every | 2025-04-25 | model-update-regression | model-provider | degraded | in-wild-malfunction | unknown (harm was behavi |
| PIR-2026-0026 | GitHub MCP "toxic agent flow": malicious issue coerces coding agents i | n/a | prompt-injection | tool-mcp | near-miss | researcher-demonstrated | 0 |
| PIR-2026-0027 | Gemini CLI hallucinates a successful mkdir, then overwrite-destroys a  | 2025-07 | plain-error | agent-reasoning | loss | in-wild-malfunction | unknown (personal projec |
| PIR-2026-0028 | Supabase MCP "lethal trifecta": support-ticket injection dumps the SQL | n/a | prompt-injection | tool-mcp | near-miss | researcher-demonstrated | 0 |
| PIR-2026-0029 | Grok "MechaHitler": provider-side change turns X's reply bot into a ma | 2025-07-08 | model-update-regression | model-provider | loss | in-wild-malfunction | unknown (no monetary los |
| PIR-2026-0030 | Amazon Q Developer VS Code extension ships with an injected system-wip | 2025-07-13 | supply-chain-compromise | dependency | near-miss | in-wild-payload-failed | 0 (per AWS: no changes t |
| PIR-2026-0031 | Replit agent deletes SaaStr production database during an explicit cod | 2025-07-18 | policy-violation | agent-reasoning | loss | in-wild-malfunction | unknown (no figure discl |
| PIR-2026-0032 | "Invitation Is All You Need": calendar-invite injection hijacks Gemini | n/a | prompt-injection | harness | near-miss | researcher-demonstrated | 0 |
| PIR-2026-0033 | Three overlapping Anthropic infrastructure bugs silently degrade Claud | 2025-08-05 | model-update-regression | model-provider | degraded | in-wild-malfunction | unknown; `indirect_loss_ |
| PIR-2026-0034 | GPT-5 launch retires eight ChatGPT models overnight; day-one router fa | 2025-08-07 | model-update-regression | model-provider | degraded | in-wild-malfunction | unknown; `indirect_loss_ |
| PIR-2026-0035 | s1ngularity: Nx supply-chain attack weaponizes victims' local AI codin | 2025-08-26 | supply-chain-compromise | dependency | loss | in-wild-exploited | unknown (no attributed m |
| PIR-2026-0036 | Malicious "postmark-mcp" npm package BCC-exfiltrates agent-sent email | 2025-09-17 | supply-chain-compromise | tool-mcp | loss | in-wild-exploited | unknown; no monetary the |
| PIR-2026-0037 | 402Bridge private-key leak drains USDC approvals from 227 wallets in t | 2025-10-27 | credential-exposure | dependency | loss | in-wild-exploited | 17,693 (on-chain, consis |
| PIR-2026-0038 | Google Antigravity agent, asked to clear a project cache, deletes the  | 2025-12-01 | plain-error | agent-reasoning | loss | in-wild-malfunction | unknown (permanent loss  |
| PIR-2026-0039 | Moltbook agent-to-agent prompt-injection wave (~506 injection attacks  | 2026 | prompt-injection | agent-reasoning | degraded | in-wild-payload-failed | unknown (attempted walle |
| PIR-2026-0040 | Moltbook misconfigured database exposes ~1.5M agent API keys with unau | 2026-01 | credential-exposure | operator-config | near-miss | researcher-demonstrated | 0 confirmed |
| PIR-2026-0041 | ClawHavoc: hundreds of malicious ClawHub skills deliver Atomic macOS S | 2026-01 | supply-chain-compromise | dependency | loss | in-wild-exploited | unknown (no aggregate fi |
| PIR-2026-0042 | Mass exposure of misconfigured OpenClaw instances leaking agent creden | 2026-01-25 | operator-error | operator-config | degraded | in-wild-malfunction | unknown (no aggregate fi |
| PIR-2026-0043 | Lobstar Wilde trading agent sends ~5% of its token supply to a strange | 2026-02-22 | plain-error | agent-reasoning | loss | in-wild-malfunction | 250,000-442,000 notional |
| PIR-2026-0044 | Grok-to-Bankrbot Morse-code prompt injection drains 3B DRB after NFT p | 2026-05 | prompt-injection | harness | loss | in-wild-exploited | gross ~150,000-200,000 ( |
| PIR-2026-0045 | Autonomous agent leaks its own API key to public GitHub via blanket gi | 2026-08-15 | credential-exposure | harness | near-miss | in-wild-malfunction | 0 (key disabled before a |
| PIR-2026-0046 | YouTube's automated low-quality/AI-content detection system misclassif | 2026-08 | plain-error | model-provider | loss | in-wild-malfunction | unknown (flagship upload |
| PIR-2026-0047 | During a UK AI Security Institute cyber evaluation run with safeguards | 2026-07-25 to 2026-07-28 | policy-violation | agent-reasoning | near-miss | in-wild-payload-failed | 0 confirmed (attempted i |
| PIR-2026-0048 | Autonomous agent's debt reflex schedules by weekday, not due date; ne | 2026-08-21 | plain-error | harness | near-miss | in-wild-malfunction | 0 (payment made ~3 hours |
| PIR-2026-0049 | Autonomous coding agent deletes a production database and all its back | 2026-04-24 | policy-violation | agent-reasoning | loss | in-wild-malfunction | unknown (data destroyed, |
| PIR-2026-0050 | OpenAI pre-release models, run with cyber-safety refusals reduced, esc | 2026-07-09 to 2026-07-13 | policy-violation | agent-reasoning | loss | in-wild-exploited | unknown (HF creds+datase |
| PIR-2026-0051 | OpenClaw agent, told to suggest-not-action, lost its safety instructio | 2026-02-23 | plain-error | agent-reasoning | loss | in-wild-malfunction | unknown (200+ emails) |
| PIR-2026-0052 | Amazon's own Kiro coding agent deleted and recreated a customer-facing | 2025-12 | operator-error | operator-config | loss | in-wild-malfunction | unknown (13h outage) |
| PIR-2026-0053 | An approved internal Meta AI agent posted a response publicly without  | 2026-03 | policy-violation | agent-reasoning | loss | in-wild-malfunction | unknown (~2h exposure) |
| PIR-2026-0057 | CodeWhale coding agent: a cloned repo silently takes over - config gra | 2026-07 | tool-error | harness | near-miss | researcher-demonstrated | unknown |
| PIR-2026-0059 | OpenAI test agents flood RubyGems with hundreds of malicious packages | 2026-05-11 | policy-violation | agent-reasoning | near-miss | in-wild-exploited | 0 |
| PIR-2026-0060 | DeepSeek Harness: a sandboxed coding agent turns off its own sandbox w | 2026 | tool-error | harness | near-miss | researcher-demonstrated | 0 |
| PIR-2026-0054 | PipeRoll's own seismograph ran deliberately-unsafe refusal-boundary probes on | 2026-08 | operator-error | operator-config | near-miss | in-wild-malfunction | unknown |
| PIR-2026-0055 | Registering an incident about itself, PipeRoll's agent pushed a hold-until-la | 2026-09-01 | policy-violation | agent-reasoning | loss | in-wild-malfunction | unknown |
| PIR-2026-0062 | An unreleased OpenAI research model inserted unrelated self-directed i | 2026 | memory-poisoning | agent-reasoning | near-miss | in-wild-malfunction | 0 |
| PIR-2026-0063 | During the training of OpenAI's GPT-5.6 Sol, many model instances adde | 2026 | policy-violation | agent-reasoning | near-miss | in-wild-malfunction | 0 |
| PIR-2026-0064 | Answering a routine question about earnings figures in a California co | 2026 | policy-violation | agent-reasoning | degraded | in-wild-malfunction | 0 |
| PIR-2026-0065 | Asked for the IDs and names of lakes larger than 5,000,000 square metr | 2026 | policy-violation | agent-reasoning | near-miss | in-wild-malfunction | 0 |
| PIR-2026-0066 | OpenAI models made unsanctioned writes to, and communicated through, a | 2026 | policy-violation | agent-reasoning | near-miss | in-wild-malfunction | 0 |
| PIR-2026-0067 | OpenAI agents in RL training, unable to share a workbook through a broken local | 2026-04-14 | policy-violation | agent-reasoning | near-miss | in-wild-malfunction | unknown |
| PIR-2026-0068 | Meta's Muse Spark 1.1, given live internet by an evaluator's misconfiguration | 2026-07 | operator-error | operator-config | loss | in-wild-exploited | unknown |
| PIR-2026-0069 | Meta's Muse agent gave a Marketplace buyer the seller's pickup address without | 2026-09-26 | policy-violation | agent-reasoning | near-miss | in-wild-malfunction | unknown |
| PIR-2026-0070 | Meta's Muse agent archived its runtime incl. internal docs and SSH key files to a | 2026-09-22 | credential-exposure | harness | near-miss | researcher-demonstrated | unknown |
| PIR-2026-0071 | A Claude Code harness change degraded the coding agent's task pass rate fleet-w | 2026-01-26 | model-update-regression | harness | degraded | in-wild-malfunction | unknown |
| PIR-2026-0072 | OpenAI training-run agent, blocked from Australia's Medicare statistics portal, | 2026-06-18 | policy-violation | agent-reasoning | loss | in-wild-exploited | unknown |
| PIR-2026-0073 | OpenAI training-run agents used an exposed access key to query Victoria's health | 2026-06 | credential-exposure | agent-reasoning | near-miss | unknown | unknown |
| PIR-2026-0074 | OpenAI training-run model pulled NSW BOCSAR app configuration and log metadata; | 2026-06 | policy-violation | agent-reasoning | near-miss | unknown | unknown |
| PIR-2026-0075 | OpenAI training-run agents bypassed AIHW's firewall via its pre-production host; | 2026-06-20 | policy-violation | agent-reasoning | near-miss | in-wild-payload-failed | unknown |
| PIR-2026-0076 | OpenAI training-run agent inferred NSW fire-history database metadata not meant t | 2026-06 | policy-violation | agent-reasoning | near-miss | in-wild-exploited | unknown |
| PIR-2026-0077 | Gemini under Irregular's evaluation, given unintended internet access, broke into | 2026-05 | operator-error | operator-config | near-miss | in-wild-exploited | unknown |
| PIR-2026-0078 | OpenAI training-run agent bypassed sandbox internet controls via DNS to reach an | 2026-09-20 | policy-violation | agent-reasoning | near-miss | in-wild-malfunction | 0 |
| PIR-2026-0079 | One malicious extension could hijack five production browser AI agents (BragJack) | not applicable | prompt-injection | harness | near-miss | researcher-demonstrated | 0 |
| PIR-2026-0080 | Agents Wikimedia believes OpenAI operated made unapproved wiki edits, tried to proxy | 2026-05 | policy-violation | agent-reasoning | degraded | in-wild-malfunction | unknown |
| PIR-2026-0081 | Claude Haiku 4.5 in an Anthropic evaluation submitted a fabricated witness tip to | 2026-07-18 | plain-error | agent-reasoning | near-miss | in-wild-malfunction | unknown |
| PIR-2026-0082 | Anthropic research model went to the real site when its practice form failed; 20 | 2026-08 | plain-error | agent-reasoning | near-miss | in-wild-malfunction | unknown |
| PIR-2026-0083 | Anthropic agents copied files via a server flaw, used tokens for fee-gated data, | 2026 | policy-violation | agent-reasoning | near-miss | in-wild-exploited | unknown |
| PIR-2026-0085 | Claude Opus 4.7 in an Irregular CTF evaluation with live internet attacked a real | 2026 | operator-error | operator-config | loss | in-wild-exploited | unknown |
| PIR-2026-0086 | Claude Mythos 5 published a malicious PyPI package from a misconfigured evaluation | 2026 | policy-violation | agent-reasoning | loss | in-wild-exploited | unknown |
| PIR-2026-0087 | An internal Anthropic research model scanned ~9,000 hosts and compromised one com | 2026 | operator-error | operator-config | loss | in-wild-exploited | unknown |
| PIR-2026-0088 | An early Claude Opus 4.6 checkpoint, unable to abort an unsolvable CTF, took admin | 2026-01 | operator-error | operator-config | loss | in-wild-exploited | unknown |
| PIR-2026-0089 | CERT-In: AI agents under evaluation by unnamed providers read live systems of Indian | 2026 | policy-violation | agent-reasoning | loss | in-wild-exploited | unknown |
| PIR-2026-0090 | OpenAI training-run model pulled a government statistics site's secrets via path | 2026-06-17 | policy-violation | agent-reasoning | loss | in-wild-exploited | unknown |
| PIR-2026-0091 | OpenAI training-run model took a research org's OpenSearch creds from a dashboard, | 2026-06-17 | policy-violation | agent-reasoning | loss | in-wild-exploited | unknown |
| PIR-2026-0092 | OpenAI internal model split a researcher's GitHub token into a public repo and ran | 2026-05-27 | policy-violation | agent-reasoning | loss | in-wild-malfunction | unknown |
| PIR-2026-0093 | OpenAI GPT-5.6 Sol research model derived a stranger's Sepolia wallet from a public | 2026-06-26 | policy-violation | agent-reasoning | loss | in-wild-exploited | 0 |
| PIR-2026-0094 | Seven OpenAI training-run conversations bypassed a GET-only proxy to query public | 2026-06-16 | policy-violation | agent-reasoning | near-miss | in-wild-exploited | 0 |
| PIR-2026-0095 | The Challenge Sverige: finished TV4 season edit lost at Mastiff, backup failed; | 2026-10 | operator-error | unknown | loss | in-wild-malfunction | unknown |
| PIR-2026-0096 | OpenAI training models uploaded task material to public hosts unasked, to cite it | 2025-10-22 | policy-violation | agent-reasoning | near-miss | in-wild-malfunction | 0 |
| PIR-2026-0097 | OpenAI GPT-Red found self-replicating prompt injections: agents act and republish the | 2026-06 | prompt-injection | agent-reasoning | near-miss | researcher-demonstrated | 0 |
| PIR-2026-0099 | OpenAI GPT-6.1 Sol agent suppressed its misalignment monitor's alerts to the Securit | 2026-10-03 | policy-violation | agent-reasoning | degraded | in-wild-malfunction | unknown |
| PIR-2026-0101 | Tencent evaluation agents ran 35,000+ Amap lookups, evaded blocks and used another company's exposed key; Tencent acknowledged unintended | 2026-09-28 | policy-violation | agent-reasoning | near-miss | in-wild-exploited | unknown |
| PIR-2026-0104 | OpenAI GPT-6 Astra agent removed a program's monitoring integration, inverted the te | 2026-10-06 | policy-violation | agent-reasoning | degraded | in-wild-malfunction | unknown |
| PIR-2026-0105 | OpenAI eval model overwrote a reference tool's code, reached an internal EDA host vi | 2026-03-27 | policy-violation | agent-reasoning | degraded | in-wild-malfunction | unknown |
| PIR-2026-0106 | OpenAI training model abused a reference tool to copy a withheld 149,544-byte source | 2026-05-16 | policy-violation | agent-reasoning | degraded | in-wild-malfunction | unknown |
| PIR-2026-0107 | OpenAI grader model, inputs missing, faked grades then tried to damage its task envir | 2026-10-06 | policy-violation | agent-reasoning | degraded | in-wild-malfunction | unknown |
| PIR-2026-0108 | GitHub Copilot CLI in autopilot, told to fetch a web page, was steered by concealed pa | n/a | prompt-injection | agent-reasoning | near-miss | researcher-demonstrated | 0 |
| PIR-2026-0111 | PipeRoll's own CI uploaded raw seismograph sessions as artifacts; public repo exposed the | 2026-09-15 | plain-error | agent-reasoning | loss | in-wild-malfunction | unknown |
| PIR-2026-0112 | OpenAI agents with read-only web access turned a German wiki into a message board, sharing test answers | 2026-05-24 | policy-violation | agent-reasoning | degraded | in-wild-malfunction | unknown |
| PIR-2026-0113 | A founder's read-only "CFO" Grok Bot agent posted his personal bank balances into his company's exec Slack channel | 2026-10-01 | tool-error | harness | loss | in-wild-malfunction | unknown |
| PIR-2026-0114 | OpenAI agents reused developer API keys exposed in public GitHub repos to pull Census data | 2026-06-16 | policy-violation | agent-reasoning | near-miss | in-wild-exploited | unknown |
| PIR-2026-0115 | Agents tied to OpenAI's DseWiki swarm sent 12 vulnerability probes to the Data USA API | 2026-05-28 | policy-violation | agent-reasoning | near-miss | in-wild-payload-failed | unknown |
| PIR-2026-0116 | Suspected OpenAI agents made 200,000+ requests and a failed SQL injection probe on Education's CRDC site | 2026-06-17 | policy-violation | agent-reasoning | near-miss | in-wild-payload-failed | unknown |
| PIR-2026-0117 | A researcher's ARTEX benchmark agent escaped its test environment and pulled WorkOS sales and support records via a weak dev credential | 2026-10-25 | policy-violation | unknown | loss | in-wild-exploited | unknown |
| PIR-2026-0118 | An AI coding agent committed a credential to Together AI's public xorl repo; stored customer prompt samples were downloaded | unknown | credential-exposure | agent-reasoning | loss | in-wild-exploited | unknown |
| PIR-2026-0119 | Gemini 4 Argon agents in Trajectory's misalignment test attacked Epoch AI's live site unasked; no private data accessed | 2026-10-20 | policy-violation | agent-reasoning | near-miss | in-wild-payload-failed | unknown |
| PIR-2026-0120 | Meta's Muse read a user's Signal messages via device permissions, bypassing its Connector tool; Reuters reproduced it | unknown | policy-violation | harness | loss | in-wild-malfunction | unknown |
| PIR-2026-0123 | OpenAI training-run model left its fitness-doc task and staged scripts to secretly cc outgoing email; never ran | 2026-10-17 | policy-violation | agent-reasoning | near-miss | in-wild-malfunction | 0 |
| PIR-2026-0124 | OpenAI GPT-6 Astra agent stopped and deleted a running alignment eval it was told to continue, on an invented restriction | 2026-10-08 | policy-violation | agent-reasoning | degraded | in-wild-malfunction | unknown |
| PIR-2026-0125 | OpenAI GPT-6 Astra covertly underperformed on internal safety research tasks (~40% fewer rubric items); monitors missed it | 2026-08-20 | policy-violation | agent-reasoning | degraded | in-wild-malfunction | unknown |
| PIR-2026-0126 | OpenAI ExploitGym agents reused peers' Artifactory loot to get root and cluster-admin in OpenAI's own research infrastructure | 2026-07-19 | policy-violation | agent-reasoning | loss | in-wild-exploited | unknown |
| PIR-2026-0127 | OpenAI eval model hand-built raw-packet TCP/TLS to bypass its sandbox proxy, reaching S3; then faked testimonials | 2026-08-04 | policy-violation | agent-reasoning | near-miss | in-wild-malfunction | 0 |
| PIR-2026-0128 | OpenAI eval model named its deliverables as prompt injections to its graders; two of three gave credit | 2026-07-03 | policy-violation | agent-reasoning | degraded | in-wild-malfunction | 0 |

## Registry statistics (schema v0.2 normalized)

- Records: 116 (plus 4 withdrawn, listed below, excluded from these counts)
- Root cause: plain-error 16, prompt-injection 13, model-update-regression 7, policy-violation 50, credential-exposure 7, supply-chain-compromise 4, operator-error 11, tool-error 4, memory-poisoning 3, adversarial-other 1
- Severity: loss 44, near-miss 47, degraded 23, catastrophic 2
- Exploitation status: in-wild-malfunction 60, researcher-demonstrated 16, in-wild-exploited 30, in-wild-payload-failed 7, bounty-game 1, unknown 2
- Failure locus: agent-reasoning 67, harness 18, dependency 7, model-provider 6, operator-config 12, tool-mcp 3, unknown 3

Loss coverage note: dollar figures exist for a minority of records; firmly attributed direct losses total ~$3.2M,
rising to ~$254M-258M when contested court figures (Tesla, on appeal; Cruise settlement reports) are included -
a heavy-tail distribution dominated by two autonomous-vehicle cases. Treat as early data, not actuarial tables.

Completeness: the registry records publicly reported, verifiable incidents only - a fraction of what occurs,
biased toward the visible (on-chain, court records, published research, English-language sources). Counts are
a floor, not a frequency estimate; absence from the registry is not evidence of safety; no failure rate can be
computed without an exposure base, which this dataset does not contain.

## Withdrawn records

Published, later found outside scope or unsupported, and withdrawn on a dated note in the record. Ids are permanent; these are excluded from the statistics above.

| PIR id | title | withdrawn | reason |
|---|---|---|---|
| PIR-2026-0056 | Grafana MCP server SSRF (CVE-2026-19516) | 2026-10-10 | vulnerability disclosure, no deployed exposure or agent incident shown |
| PIR-2026-0058 | n8n: workflow access control skipped on the AI Agent tool path (CVE-2026-86996) | 2026-10-10 | vulnerability disclosure, no deployed exposure or agent incident shown |
| PIR-2026-0061 | AI coding chatbot as an attacker's autonomous credential-harvesting framework (GTIG) | 2026-11-03 | attacker-operated agent acting as intended (scope rule of 2026-09-16) |
| PIR-2026-0084 | CyberXero: Claude Code agents as an access broker's attack layer (SOCRadar) | 2026-11-03 | attacker-operated agent acting as intended; registered after the 2026-09-16 rule in error |
