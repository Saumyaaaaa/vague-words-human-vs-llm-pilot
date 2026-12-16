DATA PACKAGE - vague-words pilot study
Snapshot: 39 survey responses received 9-14 Dec 2026; 34 retained after the reliability screen.

Files
human_responses_anonymized.csv   One row per respondent (39). No names, emails or timestamps. Free-text fields (most annoying word, comments) removed.
                                 reliability_flag = 'retained' (34 rows) or 'excluded_inverted_scale' (5 rows: 'almost certain' rated <= 'slight chance').
                                 Columns starting p_ = probability percent (0-100); t_ = time items (multiple choice); q_ and f_ = quantity/frequency items (collected, not analyzed in the paper).
llm_probability_runs.csv         4 models x 10 fresh-chat sessions; integer percent for the 8 probability sentences (run on 10-11 Dec 2026).
llm_time_runs.csv                4 models x 10 fresh-chat sessions; option chosen for the 4 time items (run on 14-15 Dec 2026).

Methods notes
- Statistics: median and IQR (linear-interpolation quartiles, same as the spreadsheet QUARTILE function). No inferential tests (sample too small).
- LLMs were used through public web chat interfaces with default settings. Model versions and generation settings were not recorded.
- The exact prompts are in prompts.md and the survey wording is in survey_questions.md (repository root).

License: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)
