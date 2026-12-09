# Expected Parrot packages

[Browse the visual package directory](https://expectedparrot.github.io/directory/) · [Student research project ideas](https://expectedparrot.github.io/directory/research-projects.html) · [View the HTML source](https://github.com/expectedparrot/directory/blob/main/docs/index.html)

This catalog brings together foundational research tools and application packages from [Expected Parrot](https://www.expectedparrot.com/). Expected Parrot builds open tools for designing, running, and analyzing AI-powered research. Start with EDSL for surveys and model execution, Epiq for evidence-backed data, AISS for research design and analysis, and Conversation for simulated interactions, then explore applications for specific research methods and workflows.

The [search catalog](packages.json) lists public companion packages for discovery through EDSL. When adding a package, include its repository, a description of the researcher’s task, inputs and outputs, and both formal method names and everyday terms for supported capabilities. For example, someone looking for rent division might search for “rent splitting” or “envy-free room allocation.” EDSL checks this repository’s `main` branch daily and proposes changes to its bundled snapshot in an EDSL pull request. Maintainers can also run **Sync research package catalog** from the EDSL Actions tab.

## Package workflow guides

Use `guide_url` to point to the package’s existing workflow documentation.
The README, an agent manual, or the Markdown bundled with its CLI can all serve
as the source. Use the raw Markdown URL from the repository’s default branch.
For example, Conversation uses its README’s Python quick start. Zwill uses the
workflow document shipped with its CLI.

Installed packages expose `<package> guide` to explain the workflow. Packages
with project state also expose `<package> next` to inspect the current project
and recommend an action. Run it again after completing a step. Each command uses
the package’s own guidance, state and output format. For example, run
`zwill guide` when planning a validation study and `zwill next` inside its project.
Conversation has a Python API and exposes `conversation guide` for its examples.

Record these as `installed_guide_command` and, for stateful packages,
`installed_next_command`. Before installation, `ep skills guide NAME` fetches
the existing documentation from `guide_url`.

## Foundation packages

Shared tools for storing research evidence and running surveys, experiments, and simulated conversations.

### EDSL

<p align="center">
  <a href="https://github.com/expectedparrot/edsl"><img src="docs/assets/expected-parrot-logo.png" width="640" alt="Expected Parrot logo: a green parrot inside expectation brackets"></a>
</p>

EDSL (Expected Parrot Domain-Specific Language) is a Python library for designing and running AI-powered surveys and experiments. Its composable questions, surveys, scenarios, agents, and language models support structured research across many respondents and models, with results that can be analyzed, visualized, and shared. It provides the survey and model-execution foundation used by many of the application packages below.

[GitHub](https://github.com/expectedparrot/edsl) · [Documentation](https://docs.expectedparrot.com) · [Starter tutorial](https://docs.expectedparrot.com/en/latest/starter_tutorial)

### Epiq

<p align="center">
  <a href="https://github.com/expectedparrot/epiq"><img src="docs/assets/epiq-artwork.webp" width="640" alt="Epiq artwork: a green parrot wearing a cap and cape, carrying a bow and arrows, inside expectation brackets"></a>
</p>

Epiq is a local-first epistemic database for evidence-backed research. It stores entities, typed questions, source excerpts, and claims in SQLite, preserving the provenance and history behind each answer. Its Python API, CLI, and spreadsheet interface let researchers and application packages build auditable datasets and export them as tables, HTML, or Excel.

[GitHub](https://github.com/expectedparrot/epiq) · [Documentation](https://github.com/expectedparrot/epiq#readme)

### AISS

<p align="center">
  <a href="https://github.com/expectedparrot/aiss"><img src="docs/assets/aiss-artwork.webp" width="640" alt="AISS artwork: parrots perched on a causal diagram linking buyer budget, seller minimum, and seller love to whether a deal occurs, inside expectation brackets"></a>
</p>

AISS is a Python package for designing, running, and analyzing AI social science studies with EDSL. It provides serializable research designs, independently versioned analysis plans, causal and factorial analysis, and deterministic scientific reports. Its simulation DSL defines participant roles, private information, treatments, interaction rules, and measurements, with resumable execution and durable attempt tracking.

[GitHub](https://github.com/expectedparrot/aiss) · [Tutorial](https://expectedparrot.github.io/directory/tutorials/aiss/) · [Documentation](https://github.com/expectedparrot/aiss#readme) · [Simulation DSL manual (PDF)](https://github.com/expectedparrot/aiss/blob/main/docs/manual/aiss-manual.pdf)

### Conversation

Conversation is an EDSL-based package for simulating structured, multi-agent conversations. It manages turn-taking, parallel conversation runs, retry behavior, and accumulated results so researchers can study interactions among simulated participants rather than isolated survey responses.

[GitHub](https://github.com/expectedparrot/conversation) · [Documentation](https://github.com/expectedparrot/conversation#readme)

## Application packages

Focused, agent-friendly CLIs and supporting libraries for research workflows, with links to their repositories and available tutorials or documentation.

### Aivis

<p align="center">
  <a href="https://github.com/expectedparrot/aivis"><img src="docs/assets/aivis-artwork.webp" width="640" alt="Aivis AI brand-visibility measurement overview"></a>
</p>

Aivis is an agent-facing CLI for measuring how brands and competitors appear in AI-generated answers. It administers a reusable prompt library across models, extracts tracked-brand observations with an EDSL judge, and stores deterministic time-series records for share of voice, mention rate, recommendations, sentiment, and citation influence.

[GitHub](https://github.com/expectedparrot/aivis) · [Tutorial](https://github.com/expectedparrot/aivis#install-and-quickstart)

### Ariel

<p align="center">
  <a href="https://github.com/expectedparrot/ariel"><img src="docs/assets/ariel-artwork.webp" width="640" alt="Ariel artwork: two parrots dividing a seed cake"></a>
</p>

Ariel helps housemates split rent and assign rooms so each person prefers their own room at its price at least as much as any alternative. It also handles indivisible goods, bivalued chores, project credit, and shared fares. It combines local mathematical solvers and explicit verification with EDSL participation by humans or simulated subjects, preserves original evidence, and keeps post-allocation reactions separate from submitted inputs. Its state-aware `next` command guides agents through problem setup and execution.

[GitHub](https://github.com/expectedparrot/ariel) · [Tutorial](https://github.com/expectedparrot/ariel#install-and-try-the-offline-example)

### Bewley

<p align="center">
  <a href="https://github.com/expectedparrot/bewley"><img src="docs/assets/bewley-artwork.webp" width="640" alt="Bewley package artwork"></a>
</p>

Bewley is a local-first qualitative-coding CLI for interview transcripts and other text corpora. It maintains an auditable history of codebooks, span annotations, and memos, supports AI-assisted open coding through EDSL, and exports evidence tables, visual explorers, theory diagrams, and narrative summaries.

[GitHub](https://github.com/expectedparrot/bewley) · [Tutorial](https://expectedparrot.github.io/bewley/)

### Bower

<p align="center">
  <a href="https://github.com/expectedparrot/bower"><img src="docs/assets/bower-artwork.webp" width="640" alt="Bower artwork: a green parrot consultant in a suit and glasses holding an analysis tablet, inside expectation brackets"></a>
</p>

Bower is a CLI for hypothesis-driven stakeholder studies. It records firm context and sourced information about people, captures the commissioning brief, and designs customized interviews to test hypotheses. Human surveys and synthetic personas run through EDSL; Bower registers the returned results, preserves provenance, and links findings to evidence and follow-up work.

[GitHub](https://github.com/expectedparrot/bower) · [Documentation](https://github.com/expectedparrot/bower#readme) · [HTML walkthrough](https://github.com/expectedparrot/bower/blob/main/docs/index.html)

### Burr

<p align="center">
  <a href="https://github.com/expectedparrot/burr"><img src="docs/assets/burr-artwork.webp" width="640" alt="Burr artwork: a green parrot perched on a brass stock ticker under a glass dome, inside expectation brackets"></a>
</p>

Burr is an agent-friendly CLI for driver-based company modeling. It separates business formulas, reported facts, and sourced assumptions; tests scenarios and records findings in an append-only experiment journal. Its guide and next commands lead agents through validation, belief testing, and exports to interactive dashboards, charts, CSV, and verified Excel workbooks.

[GitHub (private)](https://github.com/expectedparrot/burr) · [Documentation (access required)](https://github.com/expectedparrot/burr#readme) · [HTML walkthrough (access required)](https://github.com/expectedparrot/burr/blob/main/docs/index.html) · [Agent guide (access required)](https://github.com/expectedparrot/burr/blob/main/burr/agent_guide.md)

### Dewey

<p align="center">
  <a href="https://github.com/expectedparrot/dewey"><img src="docs/assets/dewey-artwork.webp" width="640" alt="Dewey package artwork"></a>
</p>

Use Dewey to follow a paper’s citation trail, record why a study was included or excluded, and link a literature review’s findings back to supporting evidence. It manages papers, rendered text, short summaries, discovery and citation provenance, staged screening decisions, source relationships, searchable project state, interactive review explorers, and portable full-project archives.

[GitHub](https://github.com/expectedparrot/dewey) · [Tutorial](https://expectedparrot.github.io/dewey/)

### Earnings

<p align="center">
  <a href="https://github.com/expectedparrot/earnings"><img src="docs/assets/earnings-artwork.webp" width="640" alt="Earnings artwork: parrots in business suits gathered around a conference-call speakerphone, inside expectation brackets"></a>
</p>

Earnings is an agent-first CLI for predicting and preparing earnings calls. It freezes dated company evidence and script variants, builds EDSL studies for analyst, investor, media, and ecosystem panels, and turns validated results into management preparation reports and paired script comparisons. Its guide and next commands track study revisions and artifacts; backtests score predefined topic occurrence and analyst attendance while keeping simulated reactions distinct from observed outcomes.

[GitHub (private)](https://github.com/expectedparrot/earnings) · [Documentation (access required)](https://github.com/expectedparrot/earnings#readme) · [Agent guide (access required)](https://github.com/expectedparrot/earnings/blob/main/earnings/agent_guide.md)

### Flyvbjerg

<p align="center">
  <a href="https://github.com/expectedparrot/flyvbjerg"><img src="docs/assets/flyvbjerg-artwork.webp" width="640" alt="Flyvbjerg package artwork"></a>
</p>

Use Flyvbjerg for reference-class forecasting when historical outcomes from comparable projects can inform a new estimate, such as the likely duration of a renovation. It preserves comparable cases, sources, events, claims, metrics, missingness, dependence clusters, and frozen analyses in an auditable evidence ledger, turning accepted observations into defensible reference-class distributions.

[GitHub](https://github.com/expectedparrot/flyvbjerg) · [Tutorial](https://expectedparrot.github.io/flyvbjerg/)

### Green

<p align="center">
  <a href="https://github.com/expectedparrot/green"><img src="docs/assets/green-artwork.webp" width="640" alt="Green package artwork"></a>
</p>

Green is an agent-first toolkit for conjoint analysis and discrete-choice experiments. It helps design choice tasks, generate EDSL fieldwork, estimate preference models, and produce part-worths, willingness-to-pay estimates, market-share simulations, and sensitivity analyses.

[GitHub](https://github.com/expectedparrot/green) · [Tutorial](https://github.com/expectedparrot/green/blob/main/docs/index.html)

### Golden

<p align="center">
  <a href="https://github.com/expectedparrot/golden"><img src="docs/assets/golden-artwork.webp" width="640" alt="Golden artwork: an Expected Parrot evaluating product ratings"></a>
</p>

Golden is an agent-first CLI for evidence-backed consumer decisions. It combines structured preference interviews, explicit constraints, sourced product research, sensitivity analysis, and an interactive utility-versus-price explorer to help consumers make transparent, auditable choices.

[GitHub](https://github.com/expectedparrot/golden) · [Tutorial](https://github.com/expectedparrot/golden/blob/main/docs/index.html)

### Helmer

<p align="center">
  <a href="https://github.com/expectedparrot/helmer"><img src="docs/assets/helmer-artwork.webp" width="640" alt="Helmer artwork: a laurel-crowned parrot at the oracle of Delphi inside expectation brackets"></a>
</p>

Helmer is an agent-first CLI for Delphi expert elicitation. It collects numerical estimates and ratings across repeated rounds, gives each expert anonymous group feedback and their own previous answers, and reports consensus, stability, attrition, and remaining disagreement. It preserves study history, exchanges native EDSL instruments and Results, and supports small workflow pilots with separate participant roles.

[GitHub](https://github.com/expectedparrot/helmer) · [Tutorial](https://github.com/expectedparrot/helmer/blob/main/docs/tutorial.md)

### Ishikawa

<p align="center">
  <a href="https://github.com/expectedparrot/ishikawa"><img src="docs/assets/ishikawa-artwork.webp" width="640" alt="Ishikawa artwork: a green parrot drawing a fishbone diagram inside expectation brackets"></a>
</p>

Ishikawa is an agent-friendly Python CLI for cause-and-effect analysis and fishbone diagrams. It organizes possible causes into categories and nested why chains, records supporting and contradicting evidence, and tracks investigations and corrective actions. JSON project files, SVG diagrams, and searchable HTML reports preserve hypotheses and assessments without treating them as proven root causes.

[GitHub](https://github.com/expectedparrot/ishikawa) · [Documentation](https://github.com/expectedparrot/ishikawa#readme) · [Quickstart](https://github.com/expectedparrot/ishikawa#install-and-try)

### Kahn

<p align="center">
  <a href="https://github.com/expectedparrot/kahn"><img src="docs/assets/kahn-artwork.webp" width="640" alt="Kahn package artwork"></a>
</p>

Kahn uses two-axis scenario planning to help a team explore four plausible futures, such as fast or slow housing growth crossed with high or low remote work. It turns environmental forces and critical uncertainties into a scenario matrix, develops narratives for the resulting futures, and evaluates strategic options across them.

[GitHub](https://github.com/expectedparrot/kahn) · [Tutorial](https://expectedparrot.github.io/kahn/)

### Katz

<p align="center">
  <a href="https://github.com/expectedparrot/katz"><img src="docs/assets/katz-artwork.webp" width="640" alt="Katz package artwork"></a>
</p>

Katz is a version-aware ledger for reviewing academic manuscripts. It anchors human and model-generated findings to manuscript sections and Git versions, tracks investigation and resolution history, and produces review reports from the resulting issue record.

[GitHub](https://github.com/expectedparrot/katz) · [Tutorial](https://expectedparrot.github.io/katz/)

### Kean

<p align="center">
  <a href="https://github.com/expectedparrot/kean"><img src="docs/assets/kean-artwork.webp" width="640" alt="Kean artwork: a green parrot detective in a fedora and trench coat"></a>
</p>

Kean is an agent-first CLI for evidence-backed event graphs on an ordinary epiq database. It records occurrences, participants, and supported relations, then exposes bitemporal timelines, auditable paths, response delays, unexplained events, and contested claims. Deterministic JSON, DOT, and HTML exports preserve claim and evidence lineage.

[GitHub (private)](https://github.com/expectedparrot/kean) · [Documentation (access required)](https://github.com/expectedparrot/kean#readme)

Local checkout: `~/tools/ep/kean`.

### Langley

<p align="center">
  <a href="https://github.com/expectedparrot/langley"><img src="docs/assets/langley-artwork.webp" width="640" alt="Langley package artwork"></a>
</p>

Langley implements Richards Heuer's Analysis of Competing Hypotheses method. A researcher can build an evidence matrix for rival explanations and see which observations contradict each one. It compares evidence across hypotheses, records a durable audit trail, runs sensitivity analysis, and generates portable EDSL jobs for AI-assisted analysis.

[GitHub](https://github.com/expectedparrot/langley) · [Tutorial](https://expectedparrot.github.io/langley/)

### McCall

<p align="center">
  <a href="https://github.com/expectedparrot/mccall"><img src="docs/assets/mccall-artwork.webp" width="640" alt="McCall job-post testing artwork"></a>
</p>

McCall is an agent-facing CLI for pretesting and refining job posts with EDSL candidate simulations. It preserves role requirements, post variants, persona provenance, portable Jobs and Results, and controlled comparisons so hiring teams can see how different candidate types interpret a post before publishing it.

[GitHub](https://github.com/expectedparrot/mccall) · [Tutorial](https://expectedparrot.github.io/mccall/)

### MCDA

<p align="center">
  <a href="https://github.com/expectedparrot/mcda"><img src="docs/assets/mcda-artwork.webp" width="640" alt="MCDA package artwork"></a>
</p>

MCDA is an agent-first, JSON-enveloped CLI for multi-criteria decision analysis. It records participants, alternatives, criteria, weights, thresholds, and performance assessments, then compares options using transparent weighted-sum or ELECTRE III analysis while preserving auditable project state.

[GitHub](https://github.com/expectedparrot/mcda) · [Tutorial](https://github.com/expectedparrot/mcda#full-example-choosing-an-office-lease)

### Messick

<p align="center">
  <a href="https://github.com/expectedparrot/messick"><img src="docs/assets/messick-artwork.webp" width="640" alt="Messick package artwork"></a>
</p>

Messick is an agent-first package for pretesting, revising, and validating EDSL survey instruments. It tracks intended constructs and uses, preserves immutable revisions and evidence provenance, and keeps simulation findings distinct from evidence about human respondents.

[GitHub](https://github.com/expectedparrot/messick) · [Tutorial](https://expectedparrot.github.io/messick/)

### Niles

<p align="center">
  <a href="https://github.com/expectedparrot/niles"><img src="docs/assets/niles-artwork.webp" width="640" alt="Niles package artwork"></a>
</p>

Niles is a local-first CRM CLI for relationship work. It manages contacts, interaction notes, follow-up tasks, teammates, materials, surveys, human intake, and reviewed model recommendations through a machine-readable interface.

[GitHub](https://github.com/expectedparrot/niles) · [Tutorial](https://expectedparrot.github.io/niles/)

### Oneheart

Oneheart is a CLI for designing and recording Concordia-backed multi-agent social simulations. It manages study definitions, agents, treatments, measurements, generated pilot code, run records, and outcome exports for research on agent interactions.

[GitHub](https://github.com/expectedparrot/oneheart) · [Tutorial](https://expectedparrot.github.io/oneheart/)

### Perla

<p align="center">
  <a href="https://github.com/expectedparrot/perla"><img src="docs/assets/perla-artwork.webp" width="640" alt="Perla artwork: a green parrot wearing a burgundy hooded cloak, inside expectation brackets"></a>
</p>

Perla is a local-first CLI for competitive wargaming. It tests strategic decisions through sourced actor dossiers, isolated committed moves, neutral adjudication, and player rebuttals. It exports EDSL jobs for external execution, preserves an audit trail across rounds, and produces criterion evaluations, registered predictions, JSON/HTML reports, and lookback calibration scores.

[GitHub (private)](https://github.com/expectedparrot/perla) · [Documentation (access required)](https://github.com/expectedparrot/perla#readme) · [HTML walkthrough (access required)](https://github.com/expectedparrot/perla/blob/main/docs/index.html)

### Predict

<p align="center">
  <a href="https://github.com/expectedparrot/predict"><img src="docs/assets/predict-artwork.webp" width="640" alt="A green parrot beside a crystal ball, framed by expectation brackets"></a>
</p>

Predict helps researchers forecast binary events and track the evidence behind each estimate. Map a condition into yes and no branches, forecast the target on each branch, and combine the estimates into an overall probability. When outcomes resolve, compare the original forecast with the forecast for the branch that occurred.

[GitHub](https://github.com/expectedparrot/predict) · [Documentation](https://expectedparrot.github.io/predict/) · [Conditional forecasting walkthrough](https://github.com/expectedparrot/predict/blob/main/docs/CONDITIONAL_FORECASTS.md)

### Premortem

<p align="center">
  <a href="https://github.com/expectedparrot/premortem"><img src="docs/assets/premortem-artwork.webp" width="640" alt="Premortem package artwork"></a>
</p>

Premortem facilitates a structured, Gary Klein-style pre-mortem for a decision, project, launch, or strategy. It elicits failure modes from stakeholder personas, builds and scores a causal graph, develops mitigations and a research agenda, and renders a final report.

[GitHub](https://github.com/expectedparrot/premortem) · [Tutorial](https://expectedparrot.github.io/premortem/)

### Pruefung

<p align="center">
  <a href="https://github.com/expectedparrot/pruefung"><img src="docs/assets/pruefung-artwork.webp" width="640" alt="Pruefung package artwork"></a>
</p>

Pruefung is an agent-first CLI for building, checking, deploying, and grading quizzes and exams with EDSL-native questions. It stores inspectable project state, returns structured JSON for agent workflows, and keeps model inference behind an explicit make, run, and ingest boundary.

[GitHub](https://github.com/expectedparrot/pruefung) · [Documentation](https://github.com/expectedparrot/pruefung/blob/main/pruefung-spec.md)

### Raiffa

<p align="center">
  <a href="https://github.com/expectedparrot/raiffa"><img src="docs/assets/raiffa-artwork.webp" width="640" alt="Raiffa artwork: a parrot perched in a branching tree, framed by expectation brackets"></a>
</p>

Raiffa turns sourced beliefs into auditable decision policies using finite influence diagrams. It compares choices, finds switching thresholds, and values explicitly modeled research, with parameter provenance, frozen analyses, and replayable decision memos. The tutorial works through a synthetic settle-versus-litigate decision, including whether to buy more information.

[GitHub](https://github.com/expectedparrot/raiffa) · [Documentation](https://github.com/expectedparrot/raiffa#readme) · [HTML tutorial](https://github.com/expectedparrot/raiffa/blob/main/docs/index.html)

### Roth

<p align="center">
  <a href="https://github.com/expectedparrot/roth"><img src="docs/assets/roth-artwork.webp" width="640" alt="Roth package artwork"></a>
</p>

Roth collects preferences on both sides of a market and computes one-to-one stable matches using deferred acceptance. It supports Humanize ranking surveys, organizer-controlled LLM delegation, optional A-versus-B preference benchmarks, frozen inputs, and reports of realized ranks and unmatched participants.

[GitHub](https://github.com/expectedparrot/roth) · [Tutorial](https://expectedparrot.github.io/roth/)

### Spence

<p align="center">
  <a href="https://github.com/expectedparrot/spence"><img src="docs/assets/spence-artwork.webp" width="640" alt="Spence artwork: a peacock with its tail fanned inside brackets"></a>
</p>

Spence is an applicant tracking CLI built on EDSL humanize. It connects job posts, hosted application forms, candidate records, and structured human reviews in one private workspace. It preserves application and review history, tracks hiring stages, and produces candidate reports. The package is a working alpha; live hosted acceptance testing remains outstanding.

[GitHub](https://github.com/expectedparrot/spence) · [Tutorial](https://expectedparrot.github.io/spence/)

### Stanton

<p align="center">
  <a href="https://github.com/expectedparrot/stanton"><img src="docs/assets/stanton-artwork.webp" width="640" alt="Stanton artwork: a green parrot estimating the number of jelly beans in a jar, with candidate counts above it, inside expectation brackets"></a>
</p>

Stanton is a local numerical estimation workbench for people and agents. It combines sourced estimates with unit-aware arithmetic, propagates uncertainty, and compares alternative estimation strategies while preserving provenance and revision history. Its agent guide supports research, sensitivity analysis, and issued conclusions that retain scope, dates, limitations, and unresolved evidence gaps.

[GitHub](https://github.com/expectedparrot/stanton) · [Documentation](https://github.com/expectedparrot/stanton#readme) · [Research review walkthrough](https://github.com/expectedparrot/stanton/blob/main/docs/research-review.md)

### Tommy

<p align="center">
  <a href="https://github.com/expectedparrot/tommy"><img src="docs/assets/tommy-artwork.webp" width="640" alt="Tommy package artwork"></a>
</p>

Tommy is an agent-facing CLI for preparing realistic sales roleplays with Expected Parrot. It preserves practice attempts and transcript-grounded reviews, produces self-contained coaching reports, and guides coding agents through each state transition with deterministic recommended actions.

[GitHub](https://github.com/expectedparrot/tommy) · [Tutorial](https://expectedparrot.github.io/tommy/)

### Treffen

<p align="center">
  <a href="https://github.com/expectedparrot/treffen"><img src="docs/assets/treffen-artwork.webp" width="640" alt="Treffen package artwork"></a>
</p>

Treffen is an agent-first CLI for preparing better meetings. It turns a meeting outcome and participant list into typed EDSL surveys and adaptive interviews, person-specific links and QR codes, evidence-backed synthesis, focused agendas and pre-reads, and durable decision records—while supporting both expected and confirmed attendance.

[GitHub](https://github.com/expectedparrot/treffen) · [Tutorial](https://expectedparrot.github.io/treffen/)

### Umriss

<p align="center">
  <a href="https://github.com/expectedparrot/umriss"><img src="docs/assets/umriss-artwork.webp" width="640" alt="Umriss package artwork"></a>
</p>

Use Umriss to build a weighted synthetic panel when you have published survey marginals, such as a city’s percentages by age group or housing tenure. It builds candidate personas, calibrates their weights to known population responses, and evaluates the resulting synthetic population against held-out survey items.

[GitHub](https://github.com/expectedparrot/umriss) · [Tutorial](https://expectedparrot.github.io/umriss/)

### Urteil

<p align="center">
  <a href="https://github.com/expectedparrot/urteil"><img src="docs/assets/labeling-artwork.webp" width="640" alt="Urteil package artwork"></a>
</p>

Urteil is an agent-first CLI for rubric evaluation, LLM ratings, and auditable scoring. It combines codebooks, manual and fitted scorecards, labeling workflows, gold standards, multi-rater aggregation, quality metrics, and exports. Portable EDSL jobs keep model execution separate, while saved ratings can be rescored locally with a complete audit trail.

[GitHub](https://github.com/expectedparrot/urteil) · [Tutorial](https://expectedparrot.github.io/urteil/) · [Scoring manual (PDF)](https://github.com/expectedparrot/urteil/blob/master/docs/scoring-manual.pdf)

### UXTest

<p align="center">
  <a href="https://github.com/expectedparrot/uxtest"><img src="docs/assets/uxtest-artwork.webp" width="640" alt="UXTest package artwork"></a>
</p>

UXTest is an agent-first CLI for running synthetic-user UX studies against live web pages. It uses Playwright and EDSL to capture browser journeys, screenshots, traces, and structured findings, preserving an inspectable evidence trail for issue discovery, comparison, and regression testing.

[GitHub](https://github.com/expectedparrot/uxtest) · [Tutorial](https://expectedparrot.github.io/uxtest/)

### Voting

<p align="center">
  <a href="https://github.com/expectedparrot/voting"><img src="docs/assets/voting-artwork.webp" width="640" alt="Voting package artwork"></a>
</p>

Voting lets a group ask whether its winner would change if it counted the same ballots using plurality, instant runoff, or head-to-head Condorcet contests. It collects ballots from people or AI personas and compares single- and multi-winner counting rules across plurality, ranked, approval, score, grade, allocation, and Condorcet method families.

[GitHub](https://github.com/expectedparrot/voting) · [Tutorial](https://expectedparrot.github.io/voting/)

### Zermelo

<p align="center">
  <a href="https://github.com/expectedparrot/zermelo"><img src="docs/assets/zermelo-artwork.webp" width="640" alt="Zermelo artwork: two parrots playing chess inside expectation brackets"></a>
</p>

Zermelo is an agent-friendly CLI for ranking large collections through small, overlapping comparisons. It registers entrants and native EDSL AgentList rankers, exports EP jobs for external execution, and fits the returned rankings with Plackett–Luce, Bradley–Terry, or Elo. Calibration, adaptive batching, and sensitivity diagnostics help decide what to compare next while preserving the full study history.

[GitHub (private)](https://github.com/expectedparrot/zermelo) · [Documentation (access required)](https://github.com/expectedparrot/zermelo#readme) · [HTML walkthrough (access required)](https://github.com/expectedparrot/zermelo/blob/main/docs/index.html)

### Zitate

Zitate is an agent-facing CLI for auditing whether academic sources support manuscript claims. It inventories citations, preserves the source material and exact evidence used for each judgment, and produces an auditable report without silently modifying the manuscript or treating metadata and search snippets as substantive support.

[GitHub](https://github.com/expectedparrot/zitate) · [Documentation](https://github.com/expectedparrot/zitate#readme)

### Zugunruhe

<p align="center">
  <a href="https://github.com/expectedparrot/zugunruhe"><img src="docs/assets/zugunruhe-artwork.webp" width="640" alt="Zugunruhe package artwork"></a>
</p>

Zugunruhe is an agent-focused migration CLI for moving Qualtrics and SurveyMonkey instruments to EDSL and Expected Parrot. It provides a staged, machine-readable workflow for capture, conversion, validation, review, and export.

[GitHub](https://github.com/expectedparrot/zugunruhe) · [Tutorial](https://expectedparrot.github.io/zugunruhe/)

### Zwicky

<p align="center">
  <a href="https://github.com/expectedparrot/zwicky"><img src="docs/assets/zwicky-artwork.webp" width="640" alt="Zwicky package artwork"></a>
</p>

Use Zwicky for morphological analysis when a product or service has several design dimensions and you need to explain which combinations are compatible. It defines dimensions and values, generates configurations, applies constraints, and supports AI- and human-assisted evaluation, Pareto analysis, and concept selection.

[GitHub](https://github.com/expectedparrot/zwicky) · [Tutorial](https://expectedparrot.github.io/zwicky/)

### Zwill

<p align="center">
  <a href="https://github.com/expectedparrot/zwill"><img src="docs/assets/zwill-artwork.webp" width="640" alt="Zwill package artwork"></a>
</p>

Zwill is an open validation harness for survey digital twins. It builds twin prompts and EDSL jobs, records inference artifacts, and evaluates individual- and aggregate-level predictive performance against observed survey responses and conventional baselines.

[GitHub](https://github.com/expectedparrot/zwill) · [Tutorial](https://expectedparrot.github.io/zwill/)

## Research projects and student demos

The projects below use each package as a research instrument, not just as a software showcase. A strong paper should state its target population or corpus, compare against a meaningful baseline, and preserve a held-out evaluation set where applicable. Undergraduate projects can usually start with a small, reproducible benchmark; PhD projects can extend the design with human validation, multiple domains, or longitudinal data. Simulated respondents are useful for testing methods and generating hypotheses, but claims about people should be checked against human data.

| Package | Publishable research question | Feasible student demo |
|---|---|---|
| EDSL | How do question wording, response format, and model choice affect agreement with human survey distributions? | Run the same short instrument across model families and public human survey data; compare item-level error and subgroup gaps. |
| Epiq | Does explicit claim provenance and revision history improve the accuracy and reproducibility of evidence-based answers? | Build a small sourced dataset on a changing topic; have independent reviewers answer questions with and without provenance records. |
| AISS | Which interaction rules and information treatments cause simulated bargaining outcomes to change, and do those effects resemble human experiments? | Reproduce a classic bargaining game, vary one treatment, and compare model estimates with a published human result. |
| Conversation | How do turn-taking rules, group composition, and model diversity affect consensus, information sharing, and minority influence? | Run controlled small-group discussions with one varied factor and code transcripts using a fixed rubric. |
| Aivis | How stable are AI-generated brand recommendations across prompts, models, and time, and which prompt properties drive visibility? | Track a category of local or open-source products weekly; audit judge agreement against blinded human coders. |
| Ariel | Which fair-division procedures produce allocations that participants regard as fair, strategy-proof, and easy to understand? | Compare two allocation rules in a simulated or human classroom allocation exercise; collect envy and satisfaction ratings. |
| Bewley | Under what conditions do AI-assisted qualitative coding workflows improve coding speed without reducing interpretive validity? | Have human coders and an AI-assisted workflow code the same interview excerpts; compare agreement, omissions, and time. |
| Bower | Do hypothesis-led stakeholder interviews surface decision-relevant evidence that generic interviews miss? | Compare tailored and generic interview guides on a small stakeholder case; assess evidence coverage with blinded reviewers. |
| Burr | How sensitive are driver-based company forecasts to sourced assumptions and formula choices? | Recreate a historical company forecast, perturb assumptions, and compare forecast errors with a simple trend baseline. |
| Dewey | Does a provenance-aware literature review workflow improve screening consistency and retrieval of relevant studies? | Give reviewers the same search corpus; compare inclusion decisions, citation traceability, and time with a standard spreadsheet workflow. |
| Earnings | Can simulated analyst panels anticipate the topics and questions that occur on real earnings calls? | Backtest dated call transcripts using only pre-call information; compare topic recall and question coverage against simple baselines. |
| Flyvbjerg | Does reference-class forecasting reduce planning errors relative to inside-view estimates across project types? | Assemble a small historical project dataset and compare forecasts with and without a matched reference class. |
| Green | How well do simulated choice experiments recover human preferences and willingness to pay under different task designs? | Use a public conjoint dataset, reproduce estimates, then test whether a synthetic panel recovers held-out choices. |
| Golden | Do explicit constraints and evidence-backed product comparisons produce choices that better match consumers' stated priorities? | Compare a transparent utility workflow with a simple price-and-rating ranking on a small product category. |
| Helmer | When does anonymous iterative feedback improve expert forecast accuracy, and when does it merely increase consensus? | Run a small Delphi exercise on resolvable questions; compare round-wise accuracy and dispersion to a no-feedback control or baseline. |
| Ishikawa | Do structured cause maps help teams identify root causes more accurately than unstructured brainstorming? | Give teams a known incident case, randomize the analysis format, and score identified causes against a documented postmortem. |
| Kahn | Do scenario-planning exercises improve the robustness of strategic choices under uncertainty? | Compare plans made with a scenario matrix against a single forecast, then score both against held-out historical shocks. |
| Katz | Can version-linked review ledgers reduce duplicate findings and improve the reproducibility of manuscript peer review? | Have reviewers assess one paper independently using a shared ledger; compare overlap, resolution tracking, and missing evidence. |
| Kean | Does representing competing causal claims with explicit evidence links improve analyst agreement and revision quality? | Build a small claim-evidence graph for a public controversy and compare structured versus prose-only assessments. |
| Langley | Does Analysis of Competing Hypotheses reduce confirmation bias compared with narrative evidence review? | Reanalyze a historical case with the ACH matrix and a prose control; blind-score hypothesis discrimination and auditability. |
| McCall | Which job-post features change qualified applicants' understanding and intent to apply, and do simulated candidates predict those changes? | A/B test two ethically reviewed job-post variants with human readers and compare simulated candidate responses. |
| MCDA | How sensitive are multi-criteria rankings to weight elicitation method and aggregation rule? | Rank a set of campus or public-policy options using participant weights; compare weighted-sum and outranking results. |
| Messick | Which survey pretesting signals best predict item failure or nonresponse among human respondents? | Pretest a short instrument with simulated agents, then field it to a small human sample and compare warning accuracy. |
| Niles | Do structured relationship-management reminders improve follow-up completion or response rates in small research teams? | Pilot a consent-based follow-up log with a student organization; compare completion before and after reminders. |
| Oneheart | How do network structure and behavioral rules affect cooperation and norm emergence in multi-agent simulations? | Run a repeated public-goods or coordination game across network structures; test robustness across seeds and models. |
| Perla | How accurately can adversarial, role-separated wargames anticipate strategic moves in historical crises? | Replay a bounded historical decision using dated evidence and score registered predictions against the record. |
| Predict | When does knowing whether a condition occurred improve forecast accuracy? | Record an unconditional forecast and both branch forecasts before the condition resolves. Compare Brier scores for the unconditional and realized-branch forecasts across the same events. |
| Premortem | Does a structured premortem increase detection of project failure modes and adoption of mitigations? | Randomize student teams to premortem or standard planning; blind-rate risk coverage and mitigation specificity. |
| Pruefung | Can AI-generated assessment items measure the intended learning outcomes as reliably as instructor-written items? | Build equivalent quiz forms, check alignment with a rubric, and compare difficulty and discrimination in a class pilot. |
| Raiffa | When is collecting additional information worth its cost in real decisions, and how accurately do decision models identify that threshold? | Model a bounded decision with uncertain outcomes; compare value-of-information recommendations to observed choices or outcomes. |
| Roth | How do matching mechanisms affect realized preferences, stability, and perceived fairness in two-sided allocation? | Compare deferred acceptance variants on a class project or public matching dataset; report ranks and unmatched rates. |
| Spence | Do structured application forms and review rubrics improve consistency and job-relevant assessment in hiring? | Use fictional or consented applications to compare rubric-guided reviews with unstructured review; audit subgroup differences. |
| Stanton | Which estimation method gives the best calibrated uncertainty intervals for practical numerical questions? | Forecast a set of resolvable quantities using sourced decomposition and compare calibration with unaided estimates. |
| Tommy | Does transcript-grounded feedback improve sales-roleplay skill transfer compared with generic coaching? | Assign learners to feedback conditions, score a second roleplay with a blinded rubric, and compare improvement. |
| Treffen | Do structured pre-meeting surveys improve meeting efficiency, participation, or decision quality? | Compare matched meetings with and without prework; code agenda coverage, speaking balance, and decision follow-through. |
| Umriss | How well can synthetic populations calibrated to published marginals predict held-out survey responses? | Calibrate to one public survey's marginals and evaluate untouched items and subgroup-level error. |
| Urteil | When do LLM ratings agree with human raters, and which rubric or aggregation choices improve validity? | Score a public text dataset with humans and models; compare reliability, bias by subgroup, and criterion validity. |
| UXTest | How well do synthetic users find usability problems that human users encounter on the same interface? | Run synthetic and human users through a small website task; compare issue recall, severity, and false positives. |
| Voting | How often do voting rules select different winners, and which rule best reflects voters' stated collective objectives? | Collect ranked, approval, and score ballots for a class decision; compare winners, strategic sensitivity, and criteria chosen in advance. |
| Zermelo | How many pairwise comparisons are needed to recover reliable rankings, and when does adaptive sampling help? | Rank a small set of essays or products under fixed and adaptive comparison budgets; assess held-out ranking accuracy. |
| Zitate | How accurately can human and model reviewers detect unsupported or misrepresented citations in manuscripts? | Create a benchmark of claims with verified source passages and test citation-audit judgments against expert labels. |
| Zugunruhe | Which survey constructs and logic survive migration between survey platforms, and where do conversions change respondent experience? | Convert a public or consented instrument and compare item semantics, branching behavior, and rendered forms across platforms. |
| Zwicky | Does morphological exploration help teams generate more diverse, feasible concepts than unconstrained brainstorming? | Compare concept sets from a structured design-space exercise and a brainstorming control; score novelty and feasibility blindly. |
| Zwill | How much predictive validity do digital twins gain from persona detail, calibration data, and model choice? | Compare twin variants against held-out individual responses and aggregate distributions in a public survey dataset. |

These are starting points rather than claims that the packages already establish validity. For human-subject work, use appropriate ethics review and consent; for public datasets, document licensing, sampling, and the limits of generalization. A publishable contribution can be a careful negative result or a clear validity boundary, not only a demonstration that a tool works.
