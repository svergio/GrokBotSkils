---
name: paper-hunting
description: >-
  Use when the user asks how to find, triage, critically read, reproduce,
  summarize or track ML/LLM research papers (NeurIPS and other proceedings,
  OpenReview, arXiv, Hugging Face Papers, Semantic Scholar, citation graphs) or
  set up recurring paper watches.
---
# Paper hunting and reading

## Freshness and evidence rules
- Service statuses below were checked in December 2026. Sites, APIs and leaderboards change or shut down; re-check before recommending one.
- Paper claims (benchmarks, speedups, "state of the art") are the authors' claims until independently reproduced.
- Don't invent citations. If a paper or its venue can't be verified, say so.

## What to ask first
1. Goal: understand a method, find prior work, choose a technique to implement, reproduce results, or stay up to date?
2. Topic, keywords, time window, and preferred depth (survey vs one key paper).
3. Constraints: need code/weights? compute budget for reproduction? language?

## Where to look (status as of Dec 2026)
- **Conference proceedings:** NeurIPS (https://proceedings.neurips.cc/), ICML (PMLR, https://proceedings.mlr.press/), ICLR and many others on OpenReview (https://openreview.net/). ACL, EMNLP, NAACL etc. in the ACL Anthology (https://aclanthology.org/). All reachable in Dec 2026.
- **OpenReview:** submissions, reviews, rebuttals and decisions, including rejected papers. Reviews help judge weaknesses. ICLR: https://openreview.net/group?id=ICLR.cc
- **arXiv:** preprints, often before or without peer review; check version history.
  - Listings: https://arxiv.org/list/cs.CL/recent, https://arxiv.org/list/cs.LG/recent (also cs.AI, cs.CV, stat.ML).
  - Search syntax (API and site): field prefixes `ti:` title, `au:` author, `abs:` abstract, `co:` comment, `jr:` journal ref, `cat:` category, `all:`; Boolean AND/OR/ANDNOT; date range `submittedDate:[YYYYMMDDTTTT+TO+YYYYMMDDTTTT]`; API params `sortBy=submittedDate|lastUpdatedDate|relevance`, `sortOrder`. Example: `search_query=cat:cs.CL+AND+abs:"reward hacking"`. Source: https://info.arxiv.org/help/api/user-manual.html
- **Hugging Face Daily Papers:** community-curated daily list with upvotes, links to models/datasets/code; trending page https://huggingface.co/papers/trending. Active in Dec 2026: https://huggingface.co/papers
- **Semantic Scholar:** search, citation counts, references, "highly influential citations", recommendations; API available (key for higher limits): https://www.semanticscholar.org/product/api
- **Connected Papers:** visual graph of related papers from one seed paper: https://www.connectedpapers.com/
- **Papers with Code:** shut down by Meta in July 2025; paperswithcode.com now redirects to Hugging Face Trending Papers. Its last public dataset snapshot is archived at https://huggingface.co/pwc-archive. Alternatives: HF Papers (with linked code), HF model/dataset pages linking papers, GitHub search, leaderboards.
- **alphaXiv:** discussion/annotation layer over arXiv papers: https://www.alphaxiv.org/ (status not deeply checked ⚠️).
- **Google Scholar:** broad coverage including non-arXiv venues; alerts by query or author by email: https://scholar.google.com/

## Search strategy
1. Start with a survey or recent strong paper on the topic; read its related-work section.
2. Go backward: key references. Go forward: papers citing it (Semantic Scholar, Google Scholar).
3. Expand sideways: Connected Papers graph; same authors' later work.
4. Combine keyword variants (e.g. "abliteration", "refusal direction", "uncensoring") and category filters.
5. Prefer peer-reviewed versions when they exist, but check whether results changed from the preprint.

## Triage (minutes per paper)
1. **Abstract:** problem, claimed contribution, headline numbers.
2. **Figures and tables:** main results, architecture diagram, scaling curves; look for missing baselines.
3. **Results:** which benchmarks, which baselines, margins, variance/seeds.
4. **Method:** only if the paper survives the first steps; read enough to know whether it could work and what it costs.
5. Decide: skip, skim, read fully, or reproduce.

## Critical reading checklist
- **Baselines:** are comparisons against strong, current, equally tuned baselines? Same compute/data budget?
- **Contamination:** could benchmark data be in training data? Do authors check or report it?
- **Compute and data:** training tokens, hardware, hyperparameters; are gains from more compute or data rather than the method?
- **Ablations:** does each claimed component contribute? Are negative results reported?
- **Statistics:** multiple seeds, confidence intervals, variance; small gains may be noise.
- **Evaluation setup:** prompt templates, decoding settings, LLM-judge biases, benchmark saturation.
- **Generalization:** number of models/tasks; cherry-picked examples.
- **Reproducibility:** code, weights, data, exact configs available?
- **Reviews:** OpenReview reviews and community discussion can reveal issues.

## Reproducing
1. Find official code (paper links, HF Papers page, authors' GitHub) and weights/datasets.
2. Pin versions; record environment, seeds, hardware.
3. Reproduce the main table first on the smallest setting; then vary one factor.
4. Measure on available hardware; don't assume reported memory/speed holds.
5. Report deviations honestly.

## Tracking code and weights
- Check the paper page for linked repositories; search GitHub by title/method name.
- Check HF model and dataset pages that cite the arXiv ID.
- Note licenses of code, weights and data before reuse.
- Watch for unofficial reimplementations; verify they match the paper.

## Summarizing
- One paragraph: problem, method, key result, limitations, relevance to the user's task.
- Separate authors' claims from your assessment.
- Record: title, authors, year, venue/status (preprint vs accepted), link, code link, date read.

## Recurring watches
- Daily: arXiv new listings for cs.CL/cs.LG, HF Daily Papers.
- Weekly: HF trending papers, Semantic Scholar/Google Scholar alerts for saved queries and followed authors.
- Per conference: OpenReview pages and proceedings after decisions/release.
- Keep a reading list with triage status; periodically prune.
- Automations (RSS from arXiv listings, scheduled digests) need the user's approval before being set up.

## Sources
- NeurIPS proceedings: https://proceedings.neurips.cc/
- PMLR (ICML): https://proceedings.mlr.press/
- OpenReview: https://openreview.net/
- ACL Anthology: https://aclanthology.org/
- arXiv API manual: https://info.arxiv.org/help/api/user-manual.html
- HF Daily Papers: https://huggingface.co/papers
- Semantic Scholar API: https://www.semanticscholar.org/product/api
- Connected Papers: https://www.connectedpapers.com/
- Papers with Code shutdown: https://www.centerconsulting.com/ai-library/stories/paperswithcode-shutdown ; archive: https://huggingface.co/pwc-archive
- Google Scholar: https://scholar.google.com/
