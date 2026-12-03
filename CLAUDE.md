# Metazense project rules

- Metazense is a platform that makes an evidence-based architecture model (Digital Blueprint) of an enterprise. Requirements: `docs/01-requirements.md`.
- Separation rule: never read files in `../autosure` or `../metazense-eval`. Metazense must not contain knowledge of the test enterprise (requirement BR-10). Use neutral examples (for example an "order" domain).
- Workflow: requirements → specifications → code. Do not write code before the specification for that part is approved.
- Writing style for documents and chat: ASD-STE100, approximately 80%.
