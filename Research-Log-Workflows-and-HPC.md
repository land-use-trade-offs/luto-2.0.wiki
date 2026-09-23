# Research log: Workflows and HPC

Running, resuming, re-writing and comparing runs, locally and on a cluster.

8 entries, newest first. Back to the [[Research Log]].

| Date | Entry |
|---|---|
| 2026-09-15 | Solving and evaluating on the cluster, and bringing back only small artefacts |
| 2026-09-15 | Keeping an explainer deck honest with a register that fails when its sources change |
| 2026-08-26 | Everything that went wrong submitting a few hundred runs in one day |
| 2026-08-14 | The pre-solve IIS diagnosis did not scale to national-scope runs |
| 2026-07-22 | Output writing memory scaled with worker count, not with copies of the data object |
| 2026-06-22 | Regenerating outputs and dashboards for archived runs with newer writer code |
| 2026-06-12 | Explaining a changed result by diffing the settings archived with each run |
| 2026-05-30 | Per-year checkpoints so wall-time-killed cluster runs can resume |

---

### 2026-09-15 — Solving and evaluating on the cluster, and bringing back only small artefacts

**Question.** A national multi-scenario batch of several hundred runs leaves a checkpoint of about 1 GB (and archives of up to 20 GB) per run. How do we evaluate every run against thousands of species and vegetation layers without moving checkpoints to a workstation?

**What was tried.**
- A pilot of five one-step runs before the full batch, to check that every setting survives the generator and to measure time and memory.
- One cluster-side reader per run (`extract_run.py`). It builds one per-cell habitat vector per component, then scores each layer family with one sparse matrix-vector product, so no species layer is ever made dense. It writes a lens table, indicators and national layers.
- One cluster job per run, all in parallel, and a fetch script that brings back only the small artefacts.

**What went wrong or surprised us.**
- The pilot used the wrong design: single-step solves, when the study needed the seven-step path. All 73 runs were deleted and resubmitted; the pilot still proved settings, extraction arithmetic and memory.
- The conda environment on the shared data filesystem used 40 % of the project's inode quota. It was rebuilt on scratch, and two packages missing from `requirements.yml` were found in the process.
- The submit script tested archives with `unzip -t`, which CRC-checks all 20 GB on the login node. `zipinfo -1` reads only the central directory.
- Without the prebuilt GBF8 spatial-match cache (10 GB) on the cluster, every parallel job would have rebuilt it at once; a killed pilot had already left a partial `.tmp` file.
- A fetch loop with one ssh call per run took minutes per run.
- Some jobs landed on busy shared nodes and ran 8–13x slower at every stage. The walltime was cut to 30 minutes so that a slow placement fails fast instead of being billed.
- One wave was generated from a stale checkout on the cluster; it was deleted and regenerated after syncing.

**What was found.**
- The sparse evaluator matched the model's own dense path to 1e-9 on test species. All lenses for one run took 92 s; a full extraction took about 5 minutes per run.
- Unzipping all archives in parallel on the cluster and streaming the result back as one tar took 55 s for 73 runs (about 3.5 minutes for 330).

**What changed.**
- The study pattern: the cluster solves and evaluates, and the workstation only fetches small artefacts and draws.

**Lesson.** Move the analysis to the data, fetch in one stream, and set walltimes so that slow nodes fail fast.

---

### 2026-09-15 — Keeping an explainer deck honest with a register that fails when its sources change

**Question.** We wanted an explainer and slide deck on two solver changes (exact transitions, and the model built as one sparse matrix), using only numbers that earlier studies had already produced. How do we stop the deck from quietly quoting numbers those studies have since revised?

**What was tried.**
- A numbers register (`collect_numbers.py`) with two kinds of entry and no third. PARSED entries are read by a small parser from a log or CSV. QUOTED entries are a literal stored beside the exact text it came from, and are refused if that text is no longer in the source document.
- One script per figure, so every figure reads the register or a small copied table, never a model run.
- A slide builder that refuses to write a slide naming a figure missing from `plots/`.
- Rendering the finished deck in a headless browser and checking screenshots.

**What went wrong or surprised us.**
- The QUOTED guard fired five times on its first run: five numbers had moved in their source documents since they were first noted.
- The screenshot check caught a duplicated table header, a figure clipped inside its own box, and several label collisions inside figures that did not show up in the source files.
- Figures carried their own titles, which repeated the slide header; a switch (`FIG_FOR_SLIDES=1`) now suppresses the figure title for slides.

**What was found.**
- 19 registered numbers, 19 figures (15 new, 4 reused), 28 slides, built in one pass from the register.
- Nothing in the project solves a model, so rebuilding the whole deck takes minutes, and any change in a source study shows up as a failed run instead of a stale slide.

**What changed.**
- No change to `luto/`. The register-and-guard pattern is reused for later study write-ups.

**Lesson.** When a document quotes results from elsewhere, store each number with the exact text it came from and fail the build when that text disappears.

---

### 2026-08-26 — Everything that went wrong submitting a few hundred runs in one day

**Question.** A multi-scenario batch of about 240 one-step runs had to be generated and submitted to the HPC cluster in waves, under a cap of about 200 queued jobs. What breaks when a run generator is driven remotely at that scale?

**What was tried.**
- The task generator (`create_tasks_*.py`) run over an ssh call from a local workstation, copying `luto/` into each run directory and submitting each job.
- A local watcher that waited for queue room and then launched the next wave.
- A repair loop that re-submitted runs whose `run_std.log` was empty.

**What went wrong or surprised us.**
- The ssh call was cut off after 10 minutes while the generator was still copying folders. 76 directories were created and one job submitted. A detached relaunch then died from launching 94 parallel workers on a login node.
- Submissions from a detached shell were rejected because the shell had no project variable set. Even with the variable exported, 94 of 96 were rejected in a later wave. Writing the project into each job script directly fixed it.
- The repair loop keyed on an empty `run_std.log`, but the scheduler empties that file when a job starts, so 14 running jobs were submitted twice. Two duplicate pairs ran into the same directories.
- The shared filesystem hit its block quota mid-batch: 183 of 188 run archives were truncated.
- A rename pass (`'USER_DEFINED'` to `'CSV_DEFINED'`) also renamed an unrelated `case` in `data.py`, and 48 runs died at data load.
- Shell scripts written from Windows carried CRLF line endings and broke on the cluster. A quota waiter used `bc`, which Git Bash lacks, so it never fired.

**What was found.**
- Most failures were in the workflow, not the model: every affected run solved once it was resubmitted cleanly.
- Resubmission could be selective: 24 runs only needed re-archiving, and 160 needed a full re-solve.

**What changed.**
- `--skip-existing` in the generator, job-script project lines, a worker cap of 16, launching from a foreground session with the environment set, and a repair rule that never keys on a file the scheduler rewrites.

**Lesson.** Treat run submission as code: make it resumable, never infer job state from log files the scheduler rewrites, and check disk quota before a large write phase.

---

### 2026-08-14 — The pre-solve IIS diagnosis did not scale to national-scope runs

**Question.** Four national-scope runs used their whole 5 h walltime without solving a single year. Gurobi reported zero barrier and zero simplex iterations. Where was the time going?

**What was tried.**
- Read process state (CPU use, memory) and Gurobi's counters for the stuck jobs.
- Timed each phase of the pre-solve feasibility spectrum on one national model (4.57M rows, 42.7M nonzeros): model build, the copy of the model made for diagnosis, and a single `computeIIS` call.
- Compared with regional-scope runs.

**What went wrong or surprised us.**
- The runs were not in the solver. They were inside the pre-solve feasibility spectrum, which copies the model and runs `computeIIS` over up to 20 rounds × 3 levels, single-threaded (about 100 % CPU against about 1000 % for barrier).
- The function's docstring said the copy was the dominant cost and each extra IIS took seconds. At national scale it was the opposite: the copy took 42 s, and one IIS ran for more than 3 h 45 m without finishing.
- The diagnosis copy sets `OutputFlag = 0`, so an idle Gurobi log did not mean Gurobi was idle.
- One progress message was printed without `flush=True`. With stdout buffered to a file, a run stuck in the spectrum looked stuck one step earlier, at model build. Together these misled two diagnoses.
- Even healthy national runs paid about 85 min of diagnosis per year, against about 65 s regionally and roughly 16 min for the solve itself.
- A `time_limit` argument existed but was never passed. It would not have helped anyway, since a capped IIS returns nothing useful and up to 60 calls multiply the cap.

**What was found.**
- IIS is a combinatorial search. It finished in seconds on regional models, slowly on national models with few rows, and never on national models with dense species and GBF2 rows.

**What changed.**
- Diagnosis was switched off for the national runs (`DROP_UNREACHABLE_CONSTRAINTS = []`, `INFEASIBILITY_DIAGNOSIS_GROUPS = []`), which left the two halves of the grid on different diagnosis settings. This was recorded. The diagnose-and-drop flow was later removed; its replacement, bound propagation in `solvers/row_bounds.py`, is plain arithmetic on the row and column tables and needs no solver search.

**Lesson.** Time each phase of a pipeline at the largest scale you will run, and do not trust a docstring's cost claims or a silent log as evidence of where the time goes.

---

### 2026-07-22 — Output writing memory scaled with worker count, not with copies of the data object

**Question.** Writing the outputs of an annual run (41 years) peaked at about 258 GB of RAM, three times the ~83 GB of a 5-yearly run and well above the ~100 GB of the solve itself. What drives the write peak?

**What was tried.**
- Matched the memory log against the run log: the peak fell at the end of `write_data`, during `write_crosstab`, a function whose own working memory is ~36 MB.
- First hypothesis: each parallel worker receives the whole `Data` object and pickles a private 10–15 GB copy, and `get_n_jobs` budgets only each task's working arrays, so light tasks fan out to many workers.
- Designed a fix around it: dump `data` once uncompressed and have workers load it read-only with `mmap_mode='r'`. An AST scan of all 70 writer functions found no in-place mutation of `data`, so read-only sharing was safe.
- A/B test of old and new dispatch on a 16-year checkpoint, then a worker-count scaling run, then per-worker private memory (USS).

**What went wrong or surprised us.**
- The copy hypothesis was wrong. With a 58.7 GB data object and 6 workers, the old code peaked at 82.8 GB, not ~350 GB: joblib's loky backend already memory-maps the large arrays and the workers share them. The memmap fix measured 79.0 GB, no real gain, and was not ported.
- 15 workers peaked at 104 GB: memory grew linearly with workers (about 3 GB each for this tier), but a bare worker's private overhead was only ~0.4 GB.
- The worker cap existed only for Windows. On the Linux cluster the pool defaulted to the CPU count (~200 threads).
- Harness trap: a writer creates `out_<year>` directories only after the first tier has run, so a standalone test failed with a Windows `PermissionError` rather than "file not found".

**What was found.**
- Peak ≈ the data object resident in the parent (grows with years and resolution) + Σ over concurrent workers (task working memory + ~0.4 GB) + accumulated per-layer magnitude lists.

**What changed.**
- `get_n_jobs` in `luto/tools/write.py` now budgets against the total: live parent RSS is subtracted from `WRITE_REPORT_MAX_MEM_MB`, and each worker costs its task peak plus a fixed ~500 MB. The setting now means the whole RAM allocation.
- Still open at the time: apply the worker cap on every platform.

**Lesson.** Measure before you engineer around a memory hypothesis; joblib already shares large arrays, so count the parent and the number of workers first.

---

### 2026-06-22 — Regenerating outputs and dashboards for archived runs with newer writer code

**Question.** A batch of ten annual RES4 runs had finished solving and been archived before a series of fixes to the writer and the reporting interface. Those fixes included a double-annualisation fix, renewable CAPEX, split-file map layers and new report views. Could we produce current outputs without re-solving?

**What was tried.**
- For each run: unzip the archive (which holds the solved data object), copy the current `luto/` over the run's frozen copy of `luto/`, and re-apply the run-specific settings: input path, `RESFACTOR`, annual `SIM_YEARS`, and renewables on.
- A small `redo_write.py` script that loads the pickled data object, fills in attributes the newer code expects, and calls `write_data` and `create_report`.
- Ran two or three runs at a time (15–30 minutes each at RES4 with annual steps), then checked that each `DATA_REPORT/index.html` existed.

**What went wrong or surprised us.**
- A pickled data object carries the attributes its code version had. New code that reads an attribute added after the run was saved fails with `AttributeError`. Here there were two: a connectivity score added to `Data.__init__`, which could be recomputed from inputs, and the per-arc transition arrays of a newer transition option, which could not.
- The missing transition arrays were avoided by setting that option off in the patched settings, so the writer skipped the branch that needed them. This only worked because the original runs had not used that option.
- The current default `SIM_YEARS` uses 5-year steps. Keeping it would have silently mismatched the annual data object.

**What was found.**
- Every run could be re-written from its data object alone. The saved solution does not depend on the code version, and only the derived attributes needed patching. The data object and the old archive were left untouched, and the new report exists only in the extracted output folder.

**What changed.**
- No model change. The procedure became a reusable template: extract, copy `luto/`, patch settings, fill in the missing attributes, re-write. It is also documented as a skill for re-running failed writes.

**Lesson.** When re-running newer writers on an old checkpoint, list the `Data` attributes added since the checkpoint was saved, and recompute or bypass each one explicitly rather than finding them one crash at a time.

---

### 2026-06-12 — Explaining a changed result by diffing the settings archived with each run

**Question.** A regional scenario was re-run about a month after its first delivery, and the land-use mix changed noticeably. Was it the code, the inputs, or the settings?

**What was tried.**
- Extracted the `luto/settings.py` bundled inside each run's `Run_Archive.zip`, instead of trusting the current repository or the task-run CSVs.
- Diffed every key (63 differed). Running and infrastructure keys (paths, walltime, solver tolerances, threading) were set aside because they do not change the optimisation itself.
- Grouped the rest into scenario and resolution, non-ag and ag-management economics, and biodiversity targets.

**What went wrong or surprised us.**
- A naive key-by-key diff was misleading. Between the two model versions several settings had been renamed or restructured, not just changed: `BIODIVERSITY_TARGET_GBF_*` became `GBF*_TARGET`; the flat GBF3 target dict became per-year ramps; GBF4 "on" became a user-defined mode with an explicit dict; and the class names gained prefixes (`MVS` became `NVIS_MVS`). A renamed key appears as "removed" plus "added", which hides the fact that the value was the same.
- Many changes were not the scenario definition: resolution (RES3 to RES5), start year, `IMPORT_TREND`, `DYNAMIC_PRICE`, `CARBON_EFFECTS_WINDOW`, the reversibility and ceiling of HIR, the per-land-use biodiversity contribution factors, and an expanded list of excluded species.

**What was found.**
- The likely main drivers were resolution, HIR reversibility plus its higher ceiling, the lower biodiversity credit for carbon plantings and agroforestry (which made them less competitive), and the restructured GBF4 targets with more exclusions.
- Most of the differences were model-default drift between versions, not deliberate scenario choices.

**What changed.**
- No code change. The practice stuck: every run archives its own code and settings, and comparisons start from those copies.

**Lesson.** When two runs of "the same scenario" disagree, diff the settings archived with each run and map renamed keys first; default drift between model versions often explains more than the scenario levers do.

---

### 2026-05-30 — Per-year checkpoints so wall-time-killed cluster runs can resume

**Question.** Multi-year simulations on the HPC cluster often ran out of wall time before finishing all years. Every retry meant reloading the whole data object (about 320 GB at full resolution) and starting again from the first year. Could a run continue from the last year it solved?

**What was tried.**
- `solve_timeseries()` gained a `checkpoint_path`. After each solved year it writes `data_<year>.lz4` atomically (write to `.tmp`, then `os.replace`) and deletes older checkpoints.
- On restart, `run()` scans for the newest checkpoint, loads it and solves only the remaining years.
- The job script detects a checkpoint and skips `load_data()`.
- A `redo_checkpoint.py` tool sorts every run directory into finished, running, checkpoint or incomplete, and resubmits the checkpoint runs. Resources are inherited from the original job settings unless overridden on the command line, and there is a read-only `--dry-run`.

**What went wrong or surprised us.**
- `load_data()` rewrites the output timestamp file. Calling it on resume would send the run into a new output directory, cut off from its partial results. So a resume must not call `load_data()` at all.
- The job script originally threw away the return value of `sim.run()`. On resume `data` started as `None`, and the archive step then raised `AttributeError`.
- The first design put the checkpoint in the run root, where it looked like an untracked code change. It was moved into the timestamped output folder.
- Glob patterns could not express the exact filename pattern, so `re.match(r'data_\d{4}\.lz4')` over the directory listing is used everywhere.

**What was found.**
- A checkpoint only resumes cleanly if the output directory identity (the timestamp) is preserved. The data object alone is not enough.

**What changed.**
- `luto/simulation.py`: per-year atomic checkpoints and resume in `run()`.
- Task-run helpers copy `redo_checkpoint.py` and `redo_cmd.sh` into each task root and run folder, so each run directory can both submit and resume on its own.

**Lesson.** When adding resume support, keep everything that identifies a run (output path, timestamp) stable across the restart. Reloading the state is the easy part.
