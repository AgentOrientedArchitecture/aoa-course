# Architecture diagrams

These SVGs describe the course implementation. They are ordinary repository files, viewable in a Markdown preview or browser, with accessible titles/descriptions. They do not require Mermaid or an external rendering service.

- `components.svg`: the running components and their responsibilities.
- `cv-selection.svg`: proposal, eligibility, choice, validation and execution.
- `wiki-decision.svg`: bounded promotion judgement inside an AU.
- `eve-adoption.svg`: EVE authoring, local adoption and external discovery.
- `eve-invocation.svg`: the real EVE session behind the AOA bridge.
- `durable-case.svg`: eligibility, held result, restart and review.

The sequence diagrams show time from top to bottom. Solid arrows are requests;
dashed arrows are replies. They distinguish checks implemented by the lab from
identity and permission controls that a production deployment would need.

- `sequence-cv.svg`: input, registry context, task proposal, conditional AU selection, composition checks and execution.
- `sequence-wiki.svg`: extraction, bounded judgement and the reporter's conditional write.
- `sequence-eve.svg`: publication before a run, Directory retrieval, local binding checks and EVE invocation.
- `sequence-review.svg`: eligibility, saved draft, exact-result review and transactional release/quarantine.

Edit `scripts/render-course-diagrams.py` from the repository root and run `python3 scripts/render-course-diagrams.py` to regenerate them using the Python standard library. The [architecture guide](../ARCHITECTURE.md) supplies the explanatory text and implementation references; the [adoption guide](../sessions/session-03-eve/ADOPTION.md) expands Session 3.
