# Ligand-Shell Seen Traces with Epidemic Cue Exchange for Cross-App and Cross-Device Re-Finding

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Knowledge Discovery](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=knowledge-discovery)

---

### Why We Invented This Technology
Almost everyone with a smartphone or computer (roughly 5 billion people) regularly knows they have already seen a piece of information - a recipe, an article, a product page, a screenshot, a message with an address - but cannot find it again, because it is scattered across browser history, chat apps, photo rolls, email and social feeds that cannot be searched together. Each person loses a minute or more per day re-searching, scrolling back through chats, or giving up and settling for a worse answer; office workers lose far more, and the cost of doing nothing is billions of wasted hours a year plus the quiet loss of things people meant to act on. The existing fixes (bookmarks, read-later apps, always-on screen recorders) either demand that people file things in advance, which they do not do, or capture everything in a way many find invasive, so the problem stays normalized as 'I know I saw it somewhere.'

### The Innovation
## Abstract
Every item a user attends to on any device is logged as a small immutable "seen trace" (locator, snippet, a dozen rare cue tokens). The new step is that each trace carries a fixed-capacity cue shell, modelled on the ligand monolayer of a capped nanoparticle. Traces that touch in time or by transfer (copy, share, screenshot, link-open) swap cues through a bounded epidemic push-pull exchange with rumor-style loss of interest. Shell occupancy follows a competitive Langmuir isotherm. Context words thereby become ordinary index terms of neighbouring items, so "Anna flight" finds a PDF containing neither word. Traces spread between a user's devices by serverless anti-entropy gossip, and shells are recomputed deterministically so replicas converge.

## Background & Prior Work
Unified personal indexes (Stuff I've Seen, 2003; US20070112742A1) and screen-history tools (Microsoft Recall, Rewind, screenpipe) index what an item contains. People often remember what surrounded it instead.

Context-aware search exists. Connections (Soules & Ganger, SOSP 2005) links files accessed within about 30 s and expands content hits by a graph walk at query time. Shah et al. (USENIX 2007) add causality and report "supernode" files linked to everything. US7707146B2 relates objects by time proximity on an activity timeline. US9582543 expands the query from temporal neighbours of initial hits. US20130262439A1 stores current-activity keywords beside a document's index.

None of these, as found, describes a bounded, competitive, multi-hop, write-time exchange of cues between items, with an epidemic stopping rule and a deterministic derivation that converges across devices. That combination is the contribution here.

## Competitive Landscape & Strategic Edge
- **Microsoft Recall:** targets NPU-equipped PCs and a single device.
- **Apple Spotlight:** depends on apps donating content.
- **Google:** offers Pixel Screenshots and has filings on answering queries from user history.
- **screenpipe and OpenRecall:** capture desktop frames with OCR into local SQLite; screenpipe's device sync appears to be an opt-in, cloud-tied feature.

Three blind spots follow. Incumbents compete on capture fidelity and LLM answers, not on the mismatch between remembered cues and item content. Screenshot and embedding pipelines exclude low-end phones, where most of the five billion users are. Cross-device recall presumes a cloud account. This design uses text-only traces of about 0.5 kB, no ML model, no server and a flat full-text index.

## Core Concept
**1. Seen trace (core).** A background capturer on each device listens for foreground-window changes through the platform accessibility interface (UI Automation on Windows, AXUIElement on macOS, AT-SPI on Linux, AccessibilityService on Android, a WebExtension in browsers). When an item holds focus for at least 3 s, or takes part in a transfer event, the capturer writes one immutable record:
- a 128-bit id = hash(device, start time, locator);
- start time, dwell and app;
- locator (URL, file path, deep link, or app plus thread title);
- title and a snippet of at most 280 characters;
- a 64-bit SimHash of the visible text;
- up to 12 core cues.

Cues are tokens of the visible text plus typed tokens (@correspondent, ~place cell, ^device). They are ranked by personal affinity A_x = ln(N/n_x), where N is the trace count and n_x the number of traces whose core holds x. A revisit (same locator, or SimHash Hamming distance ≤ 3) appends a timestamp instead of creating a trace. No pixels are stored. Password fields, private windows and a user denylist are skipped.

**2. Contacts.** Two traces are in contact if either condition holds:
- their attention intervals, on any of the user's devices, are separated by a gap Δt ≤ τ = 120 s, with weight w = exp(−Δt/τ);
- a transfer event links them (copy then paste, share, link-open, screenshot-of, download-from), with w = 1.

Each trace keeps its D = 6 heaviest contacts.

**3. Epidemic place exchange.** The model is thiol place exchange between monolayer-protected gold clusters, where colliding particles swap surface ligands.
- **Round 1:** each trace i pushes its m = 4 highest-affinity core cues to every contact j and pulls j's in return. A donor has unit mass per cue, split over its contacts: c_ij = w_ij / max(1, Σ_k w_ik). An always-open inbox therefore donates almost nothing to any single neighbour.
- **Rounds 2 to H (H = 3):** a holder forwards each ligand copy received in the previous round to its f = 2 heaviest contacts other than the sender, with c′ = β·w·c and β = 0.5.
- **Stopping:** the counter variant of rumor mongering with feedback. Each copy carries a counter, incremented whenever it is pushed to a trace already holding that cue. At 2 the copy is removed.
- **Saturation cap:** cues held by more than 2% of traces are never pushed.

Ubiquitous cues die within a hop, while rare cues coat their neighbourhood. This directly targets the supernode weakness reported for temporal-locality graphs.

**4. Langmuir shell.** Each trace has K = 24 shell sites. For a received cue x with summed concentration c_x, coverage is

θ_x = A_x·c_x / (1 + Σ_y A_y·c_y),

the multicomponent Langmuir isotherm with affinity as binding constant. The K cues with largest θ are retained. Because Σθ < 1, a trace seen amid many companions holds each context cue weakly, and a trace seen with one distinctive companion holds it strongly.

The shell is written to a second column of an SQLite FTS5 table, each cue repeated ⌈4θ⌉ times, so stock BM25 term frequency carries binding strength. Column weights are 1.0 for core and 0.6 for shell (starting values to tune). Retrieval is one flat lookup with no graph traversal at query time.

**5. Device gossip.** Devices pair once by QR code (X25519 keys, Noise handshake). Each device's records form an append-only numbered log. Whenever two paired devices are mutually reachable (mDNS on a LAN, or Bluetooth LE), and at least every 10 minutes, they exchange a version vector (one integer per origin device) and send the missing ranges. This includes records that originated on third devices, so a phone carries home-PC traces to an office PC. A ciphertext-only relay mailbox is an optional embodiment for devices that never meet.

The record set is a grow-only set. Shells are never transmitted. Each device recomputes them as a deterministic function of the records (ties broken by id), and when a late record arrives only traces within H contact hops are recomputed.

**6. Reinforcement and entry.** When the user opens a result, query terms absent from that trace's core are written as a gossiped "chemisorption" record and bound to up to 8 permanent sites. The user's own words for an item then retrieve it on every device.

Entry is a global hotkey or home-screen widget. An optional embodiment detects typing in any app's own search field and overlays the top cross-app hit, so no new habit is needed. Results open the locator; where an app exposes no deep link, the snippet is shown and the app is launched.

## Physics & Logical Feasibility
The method is purely computational.
- **Write cost:** per new trace, at most D·m = 24 ligand copies in round 1, then 48 and 96, so 168 copies in total. Write-time work is a small constant.
- **Storage:** at an assumed 800 traces per day and 0.6 kB each, growth is about 175 MB per year uncompressed (estimate).
- **Bounded shells:** Σθ < 1 follows algebraically from the isotherm.
- **Convergence:** set union is commutative, associative and idempotent, and shells are a pure function of the set. Devices holding equal record sets therefore hold identical indexes.

Assumptions:
- The OS exposes on-screen text to an authorised accessibility client.
- Device clocks agree to within a few seconds, which network time normally provides and τ = 120 s tolerates.
- Version-vector reconciliation requires each device's log to be forwarded as contiguous ranges.

## Implementation Readiness & Key Constraints
One shared core (Rust, SQLite FTS5, encrypted at rest) with thin platform shims.
- **Months 1–2:** trace writer, exchange engine, desktop shims and browser extension.
- **Month 3:** Android accessibility service and screenshot observer.
- **Month 4:** pairing and gossip.
- **Month 5:** an ablation study with volunteers, timing scripted re-finding tasks with shells enabled and disabled. This is planned and no results exist.

About five engineer-months fits within $50,000 at contractor rates (estimate), with no server cost.

Constraints:
- iOS forbids background screen reading. That embodiment is limited to a Safari extension, a share extension and photo-library screenshot OCR, plus traces gossiped from other devices.
- App-store policies restrict accessibility-service use.
- Many apps lack per-item deep links.

## Utility & Purpose
The target is the daily re-finding loop: opening several apps and scrolling for something already seen. The brief estimates this at 1–2 minutes per person per day.

A typical case: a user chats with Anna about a trip, then opens a fare PDF on a laptop, then screenshots a seat map on a phone. Typing "Anna" on either device returns all three, although only the chat contains the word.

Beneficiaries are ordinary phone and PC users, people who work across personal and work machines, and users with memory or executive-function difficulties. Friction is reduced as far as capture permissions allow. Complete elimination is a design goal, not a demonstrated result.

## Potential Applications & Impact
- **Consumer:** a universal "seen" search on phones and PCs.
- **Screenshots:** recovering the source of a screenshot from its transfer contact.
- **Knowledge work:** reconstructing which sources informed a document from causal contacts.
- **Accessibility:** cue-based recall aids.
- **Research:** an open, text-only benchmark format for personal re-finding.

As an enabling layer, cue shells give any keyword or vector index an inexpensive context channel. Local assistants could retrieve by episode without storing screenshots. The Langmuir-plus-rumor rule is a general recipe for bounded, self-limiting label diffusion on activity graphs, which may transfer to log analysis, lab notebooks and provenance tracking. The record-set and derived-view split also offers a pattern for local-first indexes that need no index synchronisation.

## Market/Adoption Feasibility (If Applicable)
Marginal cost per user is near zero: there is no backend, no model download and no special hardware. The stack is commodity (SQLite FTS5, OS accessibility APIs, standard key exchange), and the design runs on low-end Android devices.

Barriers:
- store review of accessibility permissions;
- user trust in an always-on reader;
- iOS restrictions;
- OS vendors shipping partial equivalents.

Open publication lets OS vendors, browser makers and launcher developers adopt the trace format and exchange rule directly. That is the most plausible route to billions of users, with the standalone app serving as reference implementation.

## Risk & Counterarguments
- **Spurious cues:** interleaved multitasking may attach unrelated context. Mass-conserving donation, the 2% cap and Langmuir dilution mitigate but do not eliminate this, and precision needs measurement.
- **Skipped context:** short dwell thresholds may miss glanced-at items that later matter.
- **Privacy:** the trace log is highly sensitive and includes other people's messages. Encryption at rest, a denylist, a visible capture indicator and one-tap purge are mandatory.
- **Covert monitoring:** the tool could be misused on someone else's device. Pairing must require physical confirmation on both devices.
- **Regulation:** workplace and data-protection rules may restrict deployment.
- **Obviousness:** an examiner may argue this combines known context search with known gossip.

## Open Questions & Future Research Directions
- What are the best τ, H, β and K across usage styles, and should they adapt per user?
- Does write-time exchange match the query-time graph expansion of Connections in recall, at lower latency?
- How should shells treat revisits spanning months?
- Can contact inference work on iOS from the limited signals available?
- Would a ripening rule, where weak traces dissolve into strong neighbours, give a fixed-size lifetime index?
- Can cue shells be exchanged privately between consenting people for shared-project recall?
- How large is the shell's marginal gain when embeddings are also available?

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art is as follows:
- [Connections](https://www.researchgate.net/publication/220909938_Connections_Using_context_to_enhance_file_search) uses a query-time relation-graph walk.
- [US20130262439A1](https://patents.google.com/patent/US20130262439) stores activity keywords with a document's index, in a single hop and without bounds.
- [US9582543](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9582543) expands the query, not the index.
- [US7707146B2](https://patents.google.com/patent/US7707146) links objects by time proximity.

New relative to these:
1. a fixed-capacity shell whose occupancy follows a competitive Langmuir isotherm;
2. multi-hop, mass-conserving push-pull exchange with rumor-mongering loss of interest as the anti-supernode rule;
3. shells as a deterministic derived view of a gossiped grow-only record set, including cross-device temporal contacts.

Only three searches were run, so earlier disclosure elsewhere cannot be excluded.

## References & Prior Art Checks
Recalled from memory (not retrieved):
- Demers et al., "Epidemic Algorithms for Replicated Database Maintenance," PODC 1987.
- Langmuir, J. Am. Chem. Soc. 40, 1361 (1918).
- Hostetler, Templeton & Murray, "Dynamics of Place-Exchange Reactions on Monolayer-Protected Gold Cluster Molecules," Langmuir 15 (1999).
- Dumais et al., "Stuff I've Seen," SIGIR 2003.

Found by search:
- [Soules & Ganger, Connections, SOSP 2005](https://www.researchgate.net/publication/220909938_Connections_Using_context_to_enhance_file_search)
- [Shah et al., USENIX 2007](https://www.pdl.cmu.edu/PDL-FTP/ABN/usenix07.pdf)
- [US7707146B2](https://patents.google.com/patent/US7707146)
- [US9582543](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9582543)
- [US20130262439A1](https://patents.google.com/patent/US20130262439)
- [US20070112742A1](https://patents.google.com/patent/US20070112742A1/en)
- [screenpipe](https://github.com/screenpipe/screenpipe)

**Prior art searched:**
1. Query: `Soules Ganger "Connections" context-enhanced file search temporal locality relation graph propagate personal search`. Used: Connections (SOSP 2005); Shah et al. (USENIX 2007); the survey [Searching Personal Collections](https://arxiv.org/pdf/2412.12330).
2. Query: `personal activity history search index propagate keywords between temporally co-occurring items across apps "document expansion" context cues re-finding screen history patent`. Used: US7707146B2; US9582543/9582544; US20130262439A1; US20070112742A1; [US20180196812A1](https://patents.google.com/patent/US20180196812A1/en); [WO2019217214A1](https://patents.google.com/patent/WO2019217214A1/en).
3. Query: `gossip anti-entropy sync local-first cross-device personal screen history search index Recall Rewind screenpipe open source`. Used: screenpipe repository; [screensearch](https://github.com/nicolasestrem/screensearch); [OpenRecall alternatives](https://alternativeto.net/software/openrecall). No result described gossip-based replication for such indexes.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/ligand-shell-seen-traces-with-epidemic-cue-exchange-for-cross-app-and-cross-device-re-finding)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-ligand-shell-seen-traces-with-epidemic-cue-exchange-for-cross-app-and-cross-device-re-finding)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-ligand-shell-seen-traces-with-epidemic-cue-exchange-for-cross-app-and-cross-device-re-finding)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Ligand-Shell-Seen-Traces-with-Epidemic-Cue-Exchange-for-Cross-App-and-Cross-Device-Re-Finding.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Ligand-Shell-Seen-Traces-with-Epidemic-Cue-Exchange-for-Cross-App-and-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Ligand-Shell-Seen-Traces-with-Epidemic-Cue-Exchange-for-Cross-App-an.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/8SSObfh5sPqDqwU4EcuMYNLntB84g45SD5WiHuF7cgE)
- [View Implementation Guide on Arweave](https://arweave.net/DoqHlG1tOORzcUh0Gk2lN2-zDA4FYo0b2PwPc570M80)

**Suggested Citation:**
> Unpatentable.org (2026). *Ligand-Shell Seen Traces with Epidemic Cue Exchange for Cross-App and Cross-Device Re-Finding.* Defensive Publication Series.
> https://unpatentable.org/innovation/ligand-shell-seen-traces-with-epidemic-cue-exchange-for-cross-app-and-cross-device-re-finding

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Knowledge Discovery",
  "published": "2026-12-09",
  "arweave_main_tx": "8SSObfh5sPqDqwU4EcuMYNLntB84g45SD5WiHuF7cgE",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "DoqHlG1tOORzcUh0Gk2lN2-zDA4FYo0b2PwPc570M80",
  "value_unlocked": "$48B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
