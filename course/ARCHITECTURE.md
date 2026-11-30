# How the course system works

This guide describes the **course implementation on `main`**, using the standard `.env` setup. Start with the [setup and launcher table](pre-work/SETUP.md#start-and-stop), then use this page alongside Studio. The existing technical reference remains in [`system/ARCHITECTURE.md`](../system/ARCHITECTURE.md).

The course builds one estate across four examples: assess a CV, curate a wiki, adopt an EVE interviewer, then review a persistent business result. A capability is a job the system can ask for; an Agentic Unit is the runtime responsible for fulfilling its contract. A model is one possible implementation component inside that boundary.

## Components and responsibilities

![Course components and their responsibilities](diagrams/components.svg)

| Component | What it actually does here | What to inspect |
|---|---|---|
| **Studio** | Accepts input, forwards intents/reviews, displays registry changes, decisions, results and traces. It does not plan the work. | `http://localhost:8080`; capability summary/JSON, AU selection and run review |
| **Runtime registry** | A real HTTP service. Receives cards from running AUs/tools, persists them in `cards.json`, lists capabilities and broadcasts updates. | `http://localhost:7100/list`; each card's ID, purpose, inputs, outputs and lifecycle |
| **Planner service** | Constructs a bounded task plan, allocates AUs, validates composition, orchestrates calls and controls result release. These distinct responsibilities share one Python process. | `http://localhost:7200/healthz`; proposal source, allocation evidence and accepted plan |
| **Decision service** | Calls TypeSafe, a local System One decision model such as Clef, or the explicitly unscored Ollama chat baseline. Returns a choice and available provenance. The caller decides whether to accept it. | `http://localhost:7250/healthz`; choice, eligible alternatives, provider/model and latency in the trace |
| **Python AUs** | Parser, evaluator and reporter codebases deployed with particular cards, instructions and Agent IDs. Specialists are separate evaluator runtimes. | The selected card and its `instructions.md`, `skills_hash`, inputs, outputs and signals |
| **EVE AU** | The learner's TypeScript agent running in the real EVE runtime, behind a course-owned adoption bridge. | Native `eve dev` terminal UI; adopted card at `http://localhost:7311/.well-known/agent-card.json` |
| **Tool bridges** | Deterministic capabilities for files, document extraction and wiki storage. Registered HTTP bridges call the local MCP implementations. | `kind: tool`; tool invocations within the AU trace |
| **Case store** | SQLite snapshots and ordered events, used to restore runs and commit exact-result review. | Saved case, status, result digest and review; `system/services/planner/traces/cases.sqlite3` |
| **AGNTCY Directory** | A real Directory daemon and CLI in Docker. In Sessions 3–4 it supplies AU discovery for every new plan; a course adapter publishes running AUs and retrieves OASF records. | Published record, content ID, search/pull result and comparison with a local card |

These URLs refer to the machine running the course. For a remote Docker host, use its address or your configured port forwarding; `localhost` on a different laptop is a different machine. Directory exposes loopback port 8890 for the CLI and [8891 for its upstream catalogue](http://localhost:8891); its CLI and helper run inside the container through `directory.sh/.bat`. The helper reaches `registry:7100` on the course Docker network. Directory records are separate from Studio's runtime-registry pane and persist under `.course-data/directory`. Open exported/pulled `.course-data/*.json` files to inspect the full OASF descriptions. Automatic runtime records embed actual A2A cards and appear in the catalogue. Manual template-only exports remain CLI/editor-readable; see [viewing OASF descriptions](sessions/session-03-eve/DIRECTORY.md#view-the-oasf-descriptions).

The registry is deliberately small: lifecycle actors are seeded and registration defaults to approved. This makes the mechanics visible; it does not implement independent publisher verification or an enterprise approval workflow. Likewise the planner is real executable planning/orchestration code, but is not itself a separately registered Planner AU.

## Session 1: proposing work and choosing an AU

![Task proposal, contract eligibility, decision selection, validation and execution](diagrams/cv-selection.svg)

The CV intent contains document paths and an **assessment emphasis**. The planner reads registry cards and proposes the required parsing, assessment and reporting tasks. In Sessions 1–2 the default strategy is `hybrid`: a generation model proposes a plan; invalid or failed proposals use an explicit, recorded course fallback. The workflow catalogue already defines the required responsibilities. This is not unrestricted discovery of arbitrary business processes.

The allocation code compares each proposed task with a reference contract. It filters for approved AU lifecycle, required inputs and compatible outputs. With one eligible AU it binds directly. With several, it asks the decision model to choose among them, including `no_suitable_capability`. A low probability, no fit, unavailable provider or invalid response stops allocation before application work. The hosted probability threshold is a teaching policy, not a calibrated quality guarantee.

The entire resolved composition then passes a further check: every required responsibility remains, and each task consumes the right upstream evidence. Only afterwards does the trace record accepted bindings. Execution is sequential in this teaching implementation, even though the plan contains explicit dependencies.

The general, data and frontend evaluators have compatible public contracts and different instructions. Choosing the data evaluator changes the runtime doing the assessment, not the parser or reporter contract. Compare actual results before concluding that the choice improved quality. The course records observations; it does not automatically train the selector or maintain a measured-quality marketplace.

**Inspect in Studio:** proposal source → eligible candidates → returned choice → composition validation → accepted AU → actual output. Continue with the [CV exercise](sessions/session-01-cv-fit/WALKTHROUGH.md).

### Follow the calls

![CV request and response sequence](diagrams/sequence-cv.svg)

The sequence groups the repeated application calls: the planner invokes the
parser, waits for its output, invokes the chosen evaluator, then the reporter.
Tools and model calls within an AU remain that AU's responsibility. The CV and
job text are untrusted evidence; they do not grant permission to read other
documents or use additional tools. The lab checks suitability and composition.
An enterprise deployment must also authenticate the caller and authorise its
requested operation and data access.

## Session 2: the decision is the AU's main model output

![Wiki extraction, bounded promotion judgement and conditional publication](diagrams/wiki-decision.svg)

`parser-notes` uses generation to extract a note. `evaluator-promote` uses the decision service for `promote`, `reject` or `review`. Code constructs the existing promotion output from the parsed fields. Retained passage quotes are not rewritten by a second generation call. This preserves the parser's text; checking that extraction faithfully represents the original source is still necessary.

`reporter-ingest-summary` calls the wiki store only when promotion is true. Uncertain material is recorded and withheld; there is no separate human promotion queue. The query workflow remains `parser-query → evaluator-wiki-query → reporter-answer`, with retrieval and ranking over the stored passages.

This is a separate use of a decision model from AU allocation: the judgement is the core work of this AU. Continue with the [wiki exercise](sessions/session-02-wiki/WALKTHROUGH.md).

![Wiki extraction, decision and publication sequence](diagrams/sequence-wiki.svg)

The write boundary sits in the reporter, after the evaluator returns its
promotion result. The lab demonstrates conditional publication, not separate
authenticated submitter and publisher roles. Production permissions should
distinguish submitting a source, promoting it, publishing it and retrieving
stored knowledge. Preserve the source reference and compare extracted quotes
with the original: passage through a model or another AU does not establish
source truth.

## Session 3: adopting another framework and using external discovery

![EVE native authoring, AOA adoption and independent AGNTCY Directory discovery](diagrams/eve-adoption.svg)

The course uses real EVE and AGNTCY components, with explicit integration code between them and AOA. EVE supplies the agent framework and runtime. AGNTCY Directory stores portable descriptions. The course bridge adds the local capability contract, identity, invocation surface and trace boundary. From Session 3 onwards, AGNTCY supplies the discovered AU records. The local registry remains the authority for adoption, contract, runtime binding and lifecycle; it also retains tool lookup. The planner requires both a current Directory publication and an approved matching local AU.

Follow the complete [Session 3 walkthrough](sessions/session-03-eve/WALKTHROUGH.md). The optional [adoption explanation](sessions/session-03-eve/ADOPTION.md) covers the actual invocation, three descriptions, evidence at each boundary and work still required to adopt an externally owned agent.

![Directory discovery, adopted binding checks and EVE request/reply sequence](diagrams/sequence-eve.svg)

The planner first obtains current local cards, then requests published records
through the course Directory adapter. The adapter searches and pulls from
AGNTCY. The planner matches those records to adopted local bindings before
allocating the plan. EVE runs only after the preceding CV tasks supply its
inputs. Directory is not in the invocation path. Hash equality checks record
consistency; it neither authenticates a publisher nor grants delegated authority
to a caller. Those require explicit controls when crossing an enterprise or
supplier boundary.

## Session 4: a result that survives the process

![Eligibility, execution, held result, restart and exact-result review](diagrams/durable-case.svg)

Before application invocation, the deterministic governance evaluator checks the selected cards, use context and release policy. The wiki supplies inspectable policy evidence. Once eligible, the CV AUs produce a draft; SQLite stores that exact output and its digest. A planner restart restores a held draft for review without regenerating it.

Review binds to the exact result digest and requires notes. Approval releases the same payload; rejection quarantines it. Snapshot and review/release events commit in one SQLite transaction. An identical retry returns the recorded outcome; a conflicting review is rejected. JSONL is regenerated from the stored events for the original audit tools.

A restart during execution marks the case interrupted. The implementation cannot know whether an external effect occurred, so it does not automatically replay that invocation. The course uses a single planner process, not a distributed workflow engine or Cloudflare Durable Objects deployment. Its configured reviewer ID is a classroom actor label, not authenticated reviewer identity. The [Session 4 walkthrough](sessions/session-04-compliance/WALKTHROUGH.md) teaches wiki-backed governance first and offers restart recovery as an optional extension.

![Held result, review and release request/reply sequence](diagrams/sequence-review.svg)

The human inspects the saved result before submitting a decision, digest and
notes. A production review boundary must establish who that person is and
whether they may approve this action for this case. The lab checks the result
and review consistency but supplies the reviewer name from configuration.
Authentication, delegated authority and revocation are additional production
requirements, not properties of the digest.

## Security at each handoff

Use the sequences to ask four questions: who is acting, whose authority they
use, what operation and resource that authority permits, and what evidence
records the decision. A registered Agent ID is a declared identifier. A trusted
runtime, a suitable capability and permission for this particular action are
separate judgements.

| Course boundary | Inspectable control in the lab | Additional production decision |
|---|---|---|
| CV request and AU allocation | Contract eligibility, bounded choice, whole-plan check and recorded invocation | Authenticate the caller; scope CV/data and tool access; treat document instructions as untrusted |
| Wiki publication | Promotion decision, retained source references, conditional store write | Separate submit/promote/publish/read permissions and protect provenance |
| EVE adoption and discovery | Current OASF record matched to an approved local runtime binding | Verify publisher and service identity; constrain delegated invocation and credentials |
| Held-result review | Exact draft/digest, required review notes, atomic release/quarantine and retry protection | Authenticate the reviewer; verify their authority over this case/action; apply expiry and revocation |

The refusal exercises use existing controls: inspect a held allocation in
Session 1, a withheld write in Session 2, a mismatched discovery record in
Session 3 and a wrong-digest review in Session 4. They demonstrate specific
boundaries, not a complete authentication or authorisation system.

## What changes between sessions

| Session | Task proposal | AU allocation | Main addition | Result handling |
|---|---|---|---|---|
| 1 · CV | Hybrid LLM proposal with recorded fallback | Contract checks then decision model when several eligible | General/data/frontend evaluator choice | Normal completion; saved case and trace |
| 2 · wiki | Hybrid LLM proposal with recorded fallback | Same allocation path | Decision-powered promotion and wiki tools | Conditional publication; saved case and trace |
| 3 · EVE | Fixed course plan | Same allocation path after adoption | Real EVE runtime, adoption bridge, AGNTCY AU discovery | Interview questions; saved case and trace |
| 4 · compliance | Fixed course plan | One compatible CV evaluator; contract checks and governance eligibility | Evidence AUs and exact-result review | Held employment result, release/quarantine and restart recovery |

Sessions 3 and 4 deliberately fix task planning to keep attention on adoption and governance. Session 3 can still use the decision model for specialist AU allocation. Session 4 exposes only the general CV evaluator; the sole eligible contract is selected without a model call. `PLANNER_STRATEGY`, `ALLOCATION_MODE` and `DURABLE_CASES` control different things; inspect `/healthz` rather than inferring behaviour from a single model setting.

## Files that explain the implementation

| Question | Source |
|---|---|
| What starts in each session? | [`compose.sh`](../scripts/compose.sh) and its [Windows counterpart](../scripts/compose.bat); [`docker-compose.yml`](../system/docker-compose.yml) |
| Where are the task plans and execution loop? | [`planner.py`](../system/services/planner/planner.py) |
| Where are eligibility, choice and composition checked? | [`allocation.py`](../system/services/planner/allocation.py) |
| What actually calls TypeSafe or Ollama? | [`decision.py`](../system/services/decision/decision.py) |
| What builds the wiki promotion result? | [`decisions.py`](../system/agents/_base/decisions.py) |
| What survives restart? | [`case_store.py`](../system/services/planner/case_store.py) |
| How do capabilities register? | [`registry.py`](../system/services/registry/registry.py) and the [AU scaffold](../system/AGENTS.md) |
| Where is third-party adoption implemented? | [EVE adoption guide](sessions/session-03-eve/ADOPTION.md#follow-the-integration-in-code) |

Source links work in the repository or a local editor. Studio serves the learner `course/` documentation and diagrams; it does not expose arbitrary repository source files.

For the verification already performed and its limits, see the [validation record](VALIDATION.md). These diagrams describe code and configuration, not a claim that every diagrammed path has been rehearsed on both learner laptops.
