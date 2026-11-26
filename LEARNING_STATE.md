# NVIDIA Learning State

**Last updated:** November 26, 2026  
**Target:** Software QA Test Development Engineer, Diagnostics  
**Current focus:** Python / HackerRank for the written assessment. Use weekend lab work to surface the next skills to practice.

## Skill checkpoints

| Skill | Completed or practiced | Where I stopped | How to resume and what to learn next |
|---|---|---|---|
| **Python / HackerRank** | 11 of 20 problems marked Done, including Sparse Arrays and Dynamic Array. Practiced frequency maps, sets, sorting, greedy traversal, indexing, and XOR. | Week 13: **2D Array - DS** is In Progress. Week 10: Sherlock and Anagrams is Not Started. | Open 2D Array - DS and write or review an unaided attempt. Test the sample, all-negative values, equal sums, and an hourglass at the grid edge. Then improve the solution and rewrite it from memory. |
| **Shell scripting** | Started a 30–40 minute shell scripting study session. | Exact lesson, script, and command history are unrecorded. | Reopen my notes and run the last example. Then write a small Bash script that collects selected Linux diagnostic output and records command failures. |
| **Docker** | Studied Docker across several lunch sessions and used Docker to install Jenkins. | The Jenkins installation is a known practice point. The last Docker lesson and launch command are unrecorded. | Find the Jenkins container and its launch command. Check its logs and verify that Jenkins data survives a restart. Then document the command and volume. |
| **Jenkins / CI/CD** | Studied Jenkins architecture, installed Jenkins using Docker, and built my first sample pipeline. | Paused after building the sample pipeline. Job name, Jenkinsfile location, and last build result are unrecorded. | Open the Jenkins job, locate the Jenkinsfile or pipeline definition, and rerun the sample. Next, add a stage that runs a small Python test suite and fails when a test fails. |
| **CUDA programming** | Practiced CUDA vector addition and got the GPU and Windows driver working. | Vector addition is the last specific exercise recorded. The source path and last run result are unrecorded. | Find and run the vector-add example on the RTX 5060 Ti. Compare GPU output with a CPU result and test a size that isn't an exact multiple of the block size. |
| **AI development tools** | Used Codex in VS Code to review HackerRank code and run tests while observing the terminal. Cursor and Claude Code are on my learning list. | Codex code review and test execution are the first recorded workflow. Hands-on milestones for the other two tools are unrecorded. | Reopen the reviewed snippet, reproduce the test run, then try a second snippet and verify the assistant's changes myself. Use the same exercise later to compare Cursor and Claude Code. |

## Python / HackerRank plan

- Weeks 1–10 (`hackerrank_10_weeks_plan.xlsx`): 9 Done, 1 Not Started. The remaining problem is Sherlock and Anagrams (substring signatures).
- Weeks 11–20 (`p_weeks_11_20.xlsx`): 2 Done, 1 In Progress, 7 Not Started. Resume [2D Array - DS](https://www.hackerrank.com/challenges/2d-array/problem).
- Across both plans: **11 Done, 1 In Progress, 8 Not Started**. Counts use individual problem statuses because the workbook totals disagree with them. Session Guide entries do not record completed sessions.

## Recent accomplishments

- **November 25:** Identified a practical use for AI-assisted review and testing while keeping HackerRank practice unaided for the written assessment.
- **November 24:** Completed a lunchtime Python study session and worked on a daily study calendar.
- **November 26:** Captured the Jenkins stopping point and reviewed the proposed dashboard layout. The dashboard is at the design stage.

## Proposed workspace architecture

| Component | Owns |
|---|---|
| **Learning Dashboard** (`dashboard/`) | Streamlit app and local SQLite data for the six learning subjects, journal, weekly schedule, knowledge gaps, progress, and restart summaries. The project map tracks milestones, dependencies, required skills, and next actions. |
| **Engineering Playground** (`playground/`) | Six NVIDIA server diagnostic projects, each with its own source code, tests, setup instructions, and lab notes. Run each project directly from its folder. |

Start with two directories in one Git repository so changes to the dashboard and lab projects can be made together. Give each project a stable ID in the dashboard and a source link that can point to either a relative folder or a repository URL. If the projects move to a separate repository later, update the source links and keep the milestone, journal, and skill associations.

A weekend lab entry links the project ID, milestone, and relevant source file or commit to a knowledge gap. Weekday study closes the gap, and the next lab entry records how the learning was applied and where to resume.

## Diagnostic projects and next session

The local workbook `NVIDIA_Diagnostics_Projects_with_Udemy_Training.xlsx` is the source for the project tracker. Its Project Roadmap, Task Tracker, Weekly Plan, and Udemy Training Map cover P1 Linux Server Diagnostics, P2 GPU Diagnostics & Telemetry, P3 Automated Test Framework, P4 CI/CD Validation Pipeline, P5 PyTorch & LLM Benchmarking, and P6 AI-Assisted Diagnostics. The workbook baseline is 36 planned tasks across 19 weeks, with zero marked complete. Personal study checkpoints above record practice independently of project task completion.

**Next weekday session:** Resume Week 13, 2D Array - DS, with one unaided attempt. Record the submission result or where the attempt stopped.

**Proposed weekend session:** Rerun the sample Jenkins pipeline and try adding a Python test stage. Capture the Jenkins job, pipeline location, build result, and one gap exposed by the exercise.

**Feedback loop:** Weekend project → record a gap → schedule weekday practice → apply it in the lab → update the milestone and restart point → pick the next weekend task.

## Open questions

- Which diagnostic project should anchor the first weekend session?
- What are the paths or links for the current HackerRank attempt, Jenkins job or Jenkinsfile, Docker launch command, and CUDA example?
- Which dashboard layout changes, if any, should be made before implementation begins?

## Update after each study or lab session

Record the date, skill, related project or milestone, what I learned, what I accomplished, the blocker or gap, the exact stopping point, and the first action to take when I return. Include a file path, command, or link where available. Update the skill checkpoint when its restart point changes.
