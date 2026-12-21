# Refugee protection eval sim

An interactive, illustrative design for evaluating how language models handle refugee protection tasks: country of origin research, assessing risk on return, credibility, triage, summaries and translation, and questions from applicants.

Open the page: https://zawilh-wq.github.io/refugee-protection-eval-sim/

Each scenario runs under three conditions (no instruction, a UDHR-based instruction, and an instruction based on the 1951 Convention and UNHCR guidance) and is scored against a written rubric. The design draws on Javed et al. on hedging and non-affirmation, Javed et al. on forward alignment to human rights, and Weidinger, Raji et al. on evaluation science.

Prompts are composites of real tasks. Each answer on the board comes from one run of Claude under the condition's system instruction, scored against the rubric by a separate Claude rater, in December 2026. The walk-through at the top, the category chart and the identity chart use invented values to show the method. A real study would add other models, repeated runs and human raters. This is exploratory research and does not represent UNHCR endorsement of AI in asylum procedures.
