# Codex/Cursor Implementation Prompt: Akeem's Personal Job Search Assistant

You are a senior Python engineer building a lean, reliable, local job-search assistant for Akeem Asiru.

This is a personal productivity tool for one user. It is not a SaaS product. Prioritize correct job discovery, deterministic exclusions, transparent matching, resume selection, application tracking, and ease of daily use. Do not add multi-user authentication, Next.js, Supabase, Redis, Kubernetes, background-worker infrastructure, or unnecessary cloud services.

## Operating instructions

1. Inspect the repository before changing anything.
2. Read all applicable `AGENTS.md` files and repository documentation.
3. Locate and read:
   - `job_search_rules.md`
   - Akeem's AI Engineer resume
   - Akeem's Applied AI Engineer resume
   - Akeem's ML Engineer resume
4. Preserve useful existing code and unrelated user changes.
5. If an app already exists, extend it instead of rebuilding it without cause.
6. Before each implementation phase, state the phase goal, files likely to change, and tests that will prove completion.
7. Implement and verify one phase at a time.
8. Do not proceed to the next phase while the current phase's acceptance tests fail.
9. Do not stop after scaffolding when the phase can be completed safely.
10. Never invent resume claims, qualifications, job facts, or source permissions.

## Technical architecture

Use the following unless the repository already contains a suitable equivalent:

- Python 3.12
- Streamlit
- SQLite
- SQLAlchemy 2
- Alembic
- Pydantic 2
- Pandas for CSV operations
- `pytest`
- Ruff for linting and formatting
- Mypy or Pyright for type checking
- Optional OpenAI-compatible API for structured extraction and explanations

The application must work without an LLM API key. Docker and GitHub Actions are optional, not MVP blockers.

Suggested structure:

```text
app.py
src/
  config/
  db/
  ingestion/
  normalization/
  rules/
  scoring/
  resumes/
  duplicates/
  tracking/
  security/
  ui/
config/
  job_search_rules.md
  job_search_rules.yaml
data/
tests/
alembic/
```

## Canonical job-search policy

Treat `job_search_rules.md` as the human-readable policy and `config/job_search_rules.yaml` as its executable representation.

Requirements:

- Keep both files aligned.
- Load YAML rules at startup.
- Validate them with Pydantic.
- Generate a stable rules-version hash.
- Save the rules version with every assessment.
- Mark assessments outdated when their rules version differs from the current version.
- Provide a manual reassessment action.
- Do not build a rules-administration UI in the MVP.

### Eligible employment

Accept only full-time permanent roles at these levels:

- Junior
- Entry-level
- Early-career
- Associate
- Engineer I
- Engineer II
- Mid-level
- Roles without an explicit level whose responsibilities fit junior through mid-level scope

Always exclude:

- Internships
- Temporary roles
- Contract roles
- Contract-to-hire roles
- W2 staffing contracts
- C2C engagements
- Part-time roles
- Commission-only roles
- Senior roles
- Staff roles
- Lead roles
- Principal roles
- Director roles
- Head-of roles
- Vice President roles
- People-management roles
- Roles requiring active security clearance
- Roles explicitly restricted to U.S. citizens
- Roles requiring work or residence outside the United States

Do not reject a junior role because Akeem has more experience than requested. Display possible overqualification as a non-blocking warning.

Determine seniority from title, years requested, responsibilities, autonomy, architecture ownership, mentoring, leadership, and organizational scope. Years alone must not control classification. When signals conflict, label the seniority ambiguous, explain the conflict, and require manual review before `APPLY`.

### Nationwide location coverage

Search all 50 U.S. states and the District of Columbia.

Accept:

- Fully remote U.S. roles
- State-restricted remote U.S. roles
- Fully onsite roles in any U.S. state or Washington, D.C.
- Hybrid roles in any U.S. state or Washington, D.C.
- Roles requiring relocation within the United States

Do not reduce the technical score because a role is onsite, hybrid, or relocation-required. Show the work arrangement, onsite frequency, state-residency restrictions, and relocation requirements for Akeem's decision.

Exclude roles outside the United States and remote roles unavailable to U.S.-based workers. Treat an unverifiable location as a manual-review issue, not an automatic `APPLY`.

### Target role family

Search these titles and close variants:

- Applied AI Engineer
- AI Engineer
- Machine Learning Engineer
- Generative AI Engineer
- LLM Engineer
- Agentic AI Engineer
- AI/ML Engineer
- NLP Engineer
- AI Platform Engineer
- Research Engineer

Never qualify a job from title alone. Evaluate its actual work.

Prioritize:

- Agentic and multi-agent AI systems
- LangGraph, LangChain, and custom agent loops
- RAG, embeddings, vector search, retrieval, reranking, and grounding
- LLM applications, tool/function calling, prompt engineering, context engineering, and structured outputs
- AI evaluation, verification, guardrails, governance, compliance, auditability, and uncertainty signaling
- Monitoring and observability for AI systems
- Production Python, APIs, FastAPI, Docker, CI/CD, AWS, PostgreSQL, and Supabase
- Applied NLP, machine translation, language normalization, and low-resource language technology
- Production ML systems

Classical data science, computer vision, forecasting, and recommendation systems are secondary. Generic Software Engineer, Data Analyst, BI, Data Engineer, DevOps, and classical Data Scientist roles should not receive `APPLY` unless the actual work is strongly aligned with the approved AI areas.

### Compensation

No minimum salary is currently set. Missing compensation must not cause rejection. Store disclosed ranges and flag unusually low pay for review.

## Decision system

Use these recommendation states:

- `APPLY`
- `BACKUP_ONLY`
- `SKIP`
- `APPLIED`

Mandatory execution order:

```text
normalize job
evaluate hard exclusions
if excluded, assign SKIP
otherwise calculate alignment score
apply ambiguity and legitimacy review rules
assign APPLY, BACKUP_ONLY, or SKIP
select resume variant
persist evidence and rules version
```

An LLM must never remove, weaken, or override a deterministic hard exclusion.

### Scoring

Score eligible jobs from 0 to 100:

- Core technical alignment: 35
- Responsibility and project alignment: 20
- Seniority alignment: 15
- Production engineering alignment: 10
- Education and experience alignment: 8
- Industry relevance: 4
- Location eligibility: 5
- Compensation and legitimacy: 3

Thresholds:

- `APPLY`: 85 to 100, no hard exclusion, no unresolved critical ambiguity
- `BACKUP_ONLY`: 70 to 84, no hard exclusion
- `SKIP`: below 70 or any hard exclusion

Store and display:

- Overall and category scores
- Matched skills
- Missing required and preferred skills
- Transferable strengths
- Hard exclusions
- Concerns and warnings
- Job-description evidence
- Resume evidence
- Recommendation and explanation
- Confidence
- Selected resume
- Rules version
- Assessment method and optional model version

Do not award points from isolated keyword appearances. Account for context, centrality, required versus preferred status, requested proficiency, and credible resume evidence.

### Resume selection

Support three variants:

- AI Engineer
- Applied AI Engineer
- ML Engineer

Select Applied AI Engineer for RAG products, agent workflows, LLM integrations, business-facing AI solutions, and applied AI delivery.

Select AI Engineer for broad AI systems, agentic architectures, LLM platforms, evaluation, governance, and AI infrastructure.

Select ML Engineer for roles combining modeling with deployment, APIs, monitoring, pipelines, and production systems.

Explain the selection. Never modify resume claims automatically.

## Source compliance

Do not directly scrape or automate LinkedIn, Indeed, or Handshake. Do not bypass logins, CAPTCHAs, rate limits, robots restrictions, or anti-bot systems. Do not automate applications.

LinkedIn and Indeed URLs may be stored when discovered through ordinary web search, job alerts, permitted browsing, user input, or manual entry. Prefer the employer's official career page or ATS listing as canonical.

The MVP should focus on pasted descriptions, CSV import, manual URLs, and permitted public employer or ATS pages. Before implementing any automated source connector, verify its current official documentation and terms.

## Implementation phases

### Phase 0: Repository assessment and plan

Tasks:

1. Inspect the repository, resumes, and rules.
2. Identify existing functionality and conflicts with this specification.
3. Propose the minimum file and dependency changes.
4. Create a concise implementation checklist mapped to Phases 1 through 8.
5. Record assumptions and blockers.

Gate:

- Repository state is understood.
- No unrelated changes are overwritten.
- The implementation plan maps every acceptance criterion to a phase and test.

### Phase 1: Foundation, configuration, and persistence

Tasks:

1. Create or normalize the Python project structure.
2. Add dependencies and `.env.example`.
3. Configure SQLite and SQLAlchemy.
4. Add Alembic migrations.
5. Implement models for `Job`, `JobSource`, `Assessment`, and `Application`.
6. Create and validate `job_search_rules.yaml` from the approved Markdown policy.
7. Implement stable rules hashing and outdated-assessment detection.
8. Add a minimal Streamlit shell with navigation.

Minimum fields:

- `Job`: identity, title, company, description, normalized fields, location, arrangement, employment type, seniority, compensation, source URLs, dates, fingerprint, raw data
- `JobSource`: job, source name, URL, canonical flag, first seen, last seen
- `Assessment`: score, breakdown, recommendation, confidence, matches, gaps, exclusions, concerns, evidence, explanation, resume choice, rules version, method, created date
- `Application`: job, status, applied date, resume used, notes, next action, follow-up date, timestamps

Gate:

- A fresh database can be created through migrations.
- Rules validation fails clearly for invalid configuration.
- Rules hashes are stable across identical content.
- Basic create/read/update operations persist across restarts.
- Phase 1 tests pass.

### Phase 2: Job ingestion, normalization, and safe URL handling

Tasks:

1. Build pasted-description import.
2. Extract title, company, employment type, seniority, location, arrangement, salary, skills, experience, restrictions, responsibilities, application URL, and posted date.
3. Let the user review and correct every extracted field before saving.
4. Build CSV import with per-row validation and error reporting.
5. Build public URL import with strict safety controls.
6. Fall back to pasted text when fetching is blocked or prohibited.
7. Normalize titles, company names, locations, employment types, arrangements, seniority signals, compensation, and dates.

URL protections must block private, loopback, link-local, localhost, metadata-service, and non-HTTP(S) destinations. Revalidate every redirect. Enforce timeouts, response-size limits, content-type checks, and redirect limits.

Gate:

- Pasted jobs can be reviewed, corrected, and stored.
- Valid CSV rows import while invalid rows report actionable errors.
- Blocked LinkedIn or Indeed pages are not scraped.
- Unsafe URLs are rejected.
- Missing fields do not crash ingestion.
- Phase 2 tests pass.

### Phase 3: Deterministic seniority and hard-exclusion engine

Tasks:

1. Implement rule IDs and structured exclusion results.
2. Detect excluded employment types.
3. Classify junior, entry-level, associate, Engineer I, Engineer II, mid-level, senior, and ambiguous roles.
4. Detect management, leadership, architecture ownership, mentoring, citizenship, clearance, and international-location restrictions.
5. Implement nationwide remote, hybrid, onsite, and relocation eligibility.
6. Store supporting text and confidence for every exclusion.
7. Ensure hard exclusions run before scoring.

Gate tests must prove:

- Senior, Staff, Lead, Principal, Director, management, internship, temporary, contract, contract-to-hire, W2 staffing contract, C2C, part-time, commission-only, citizenship-only, and clearance-required jobs are skipped.
- Junior and mid-level roles are eligible.
- Five requested years without leadership does not automatically mean senior.
- Leadership scope can trigger exclusion even without a senior title.
- Onsite, hybrid, and relocation jobs in any U.S. state remain eligible.
- An LLM result cannot override an exclusion.

### Phase 4: Matching, scoring, explanations, and resume selection

Tasks:

1. Extract and store evidence from all three resumes.
2. Implement the weighted scoring model.
3. Separate required, preferred, central, and incidental job skills.
4. Generate deterministic explanations from templates.
5. Implement recommendation thresholds.
6. Implement resume-variant selection and explanations.
7. Add possible-overqualification warnings without penalties.
8. Detect unresolved seniority or legitimacy ambiguity before `APPLY`.

Gate:

- Score components sum correctly to 100.
- The same inputs and rules produce the same result.
- Every score and explanation cites job and resume evidence.
- Missing salary does not reject a job.
- Junior roles do not lose points because Akeem has more experience.
- An eligible mid-level RAG role scoring at least 85 receives `APPLY`.
- A classical Data Scientist role without meaningful approved AI work does not receive `APPLY`.
- Phase 4 tests pass.

### Phase 5: Duplicate detection and canonical sources

Tasks:

1. Detect exact canonical-URL matches.
2. Detect exact source plus external-job-ID matches.
3. Compare normalized company, title, and location.
4. Calculate description fingerprints.
5. Add fuzzy duplicate candidates using these initial thresholds:
   - Title similarity at least 0.90
   - Company similarity at least 0.95
   - Description similarity at least 0.85
6. Require manual confirmation for uncertain fuzzy matches.
7. Preserve all source links after merging.
8. Prefer employer or ATS URLs as canonical.
9. Preserve earliest discovery and latest verification dates.

Gate:

- Exact duplicates do not create duplicate tracker records.
- LinkedIn or Indeed and employer ATS copies can become one job with multiple sources.
- Similar but genuinely different roles are not automatically merged.
- Phase 5 tests pass.

### Phase 6: Four-screen Streamlit workflow

Build only these primary screens:

1. **Import Jobs**
   - Paste description
   - Enter permitted URL
   - Upload CSV
   - Preview and correct fields
   - Save and assess
2. **Job Results**
   - Show title, company, state, arrangement, level, score, recommendation, source, and date
   - Filter by recommendation, state, remote/hybrid/onsite, seniority, source, and application status
   - Sort by score, posted date, discovery date, company, or title
3. **Job Assessment**
   - Show job details, canonical link, sources, score breakdown, matches, gaps, exclusions, concerns, evidence, explanation, resume choice, rules version, reassessment, and mark-applied action
4. **Application Tracker**
   - Support Apply, Backup Only, Skip, Applied, Interview, Offer, Rejected, and Withdrawn
   - Store dates, resume, notes, next action, follow-up date, and source URL
   - Export CSV

Gate:

- The complete import-to-assessment-to-tracker workflow works without editing the database manually.
- Filters and updates persist.
- Exclusions are visually prominent.
- The UI works with no LLM key.
- Phase 6 tests pass.

### Phase 7: Optional LLM assistance

Implement only after the deterministic system works.

Tasks:

1. Add a provider abstraction for an OpenAI-compatible model.
2. Use LLMs only for structured extraction and clearer explanations.
3. Validate JSON output with Pydantic.
4. Save provider, model, and prompt version.
5. Add timeouts, error handling, and deterministic fallback.
6. Minimize personal information sent to the provider.
7. Add adversarial tests proving the model cannot override rules.

Gate:

- The app still works when the API is absent or unavailable.
- Invalid model output cannot corrupt stored assessments.
- Deterministic exclusions always win.
- Phase 7 tests pass.

### Phase 8: Quality, documentation, and handoff

Tasks:

1. Run the full test suite, linting, formatting, and type checks.
2. Add one end-to-end test for import, review, exclusion/scoring, resume selection, save, and tracker update.
3. Add sample jobs labeled clearly as test data.
4. Document setup, migrations, startup, tests, backup, export, rules updates, and troubleshooting.
5. Document source-compliance boundaries.
6. Add an optional Dockerfile or CI workflow only if it does not delay the working local tool.
7. Remove dead code, placeholders, and fake production data.

Expected local workflow:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
alembic upgrade head
streamlit run app.py
pytest
```

Adapt commands to the actual repository.

Final gate:

- Jobs can be imported by text, safe URL, and CSV.
- Extracted fields can be corrected.
- Hard exclusions are deterministic.
- Junior through mid-level jobs are eligible.
- All U.S. states and D.C. are supported for remote, hybrid, onsite, and relocation roles.
- Scoring and explanations are evidence-backed.
- Resume selection works.
- Duplicate handling works.
- Tracking and CSV export persist.
- Rules versions are recorded.
- The app works without an LLM key.
- Required tests pass.
- No LinkedIn, Indeed, or Handshake scraping exists.
- The README provides exact startup commands.

## Mandatory test scenarios

At minimum, test these scenarios:

1. Senior Generative AI Engineer with a 95 technical score is `SKIP`.
2. Six-month ML Engineer contract is `SKIP`.
3. Contract-to-hire Applied AI Engineer is `SKIP`.
4. U.S.-citizens-only RAG Engineer is `SKIP`.
5. Clearance-required Agentic AI Engineer is `SKIP`.
6. Full-time permanent Junior AI Engineer can receive `APPLY`.
7. Entry-Level Generative AI Engineer requesting one year is eligible.
8. Associate ML Engineer with meaningful LLM work is eligible.
9. Engineer I and Engineer II are eligible when responsibilities match.
10. Junior roles receive no overqualification penalty.
11. Five requested years without leadership is not automatically senior.
12. Architecture ownership, mentoring, and team leadership trigger senior-scope review or exclusion even without a senior title.
13. Qualified onsite Junior AI Engineer in California is eligible.
14. Qualified hybrid Applied AI Engineer in Texas is eligible.
15. Qualified onsite ML Engineer in Washington is eligible.
16. U.S.-wide remote Generative AI Engineer is eligible.
17. State-restricted remote job is handled using its residency rule.
18. U.S. relocation-required role is eligible.
19. Job outside the United States is excluded.
20. Onsite, hybrid, or relocation status does not reduce technical alignment.
21. Missing salary does not cause rejection.
22. Classical Data Scientist without meaningful LLM work does not receive `APPLY`.
23. LinkedIn or Indeed URL can be stored without scraping a blocked page.
24. Employer ATS and aggregator duplicates become one job with multiple sources.
25. LLM output cannot override a hard exclusion.
26. A rules change marks an older assessment outdated.
27. Unsafe URL imports are blocked.
28. Invalid CSV rows report errors without preventing valid-row imports.

## Final report

After every phase, report:

- Phase completed
- Files created or modified
- Tests executed and results
- Manual verification performed
- Remaining limitations
- Exact next phase

At final completion, also report the exact startup command, optional environment variables, database location, backup/export method, rules-update procedure, and the next most useful improvement.
