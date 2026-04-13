To discuss at a group meeting.

This proposal is to take what is experiments and sanity checks and put it all in a new folder called projects.

```
projects/
  ├── bit_sequences/
  ├── capitalization/
  ├── folktexts/
  ├── predictable_or_not/
  ├── synthetic_twins/
  ├── general_evaluation_task_design.md
  └── inspect_task_general.py   
```

This would also get rid of two places for output
- Sanity check: /scratch/gpfs/MSALGANIK/mjs3/ck-sanity-checks/{name}/                                           
- Research experiment: /scratch/gpfs/MSALGANIK/mjs3/ck-experiments/{name}/
- Move all data into an project  

Proposal for output:
/scratch/gpfs/MSALGANIK/mjs3/cruijff_kit/projects/{project name}/{experiment name}

TODO:
- [] find home for general_evaluation_task_design.md and inspect_task_general.py. These are not projects.
- [] figure out how to divide between things in GitHub and not in GitHub.  



Here's a proposed README for the projects folder.

# Projects                                                                                    
                                                                                                
  A project is a research area or topic that can have one or more experiments.                  
  Each project contains the code needed to generate data, fine-tune models,                     
  and evaluate results for that topic.                                                          
                                                                                                
  ## What's in a project?                                                                       
                                                                                                
  Each project directory typically contains:

  - `README.md` — Purpose, background, and instructions                                         
  - `preprocess_input_data.py` or `generate_input_data.py` — Data preparation
  - `inspect_task_*.py` — Evaluation task for inspect-ai                                        
  - `templates/` — Configuration templates (if needed)                                          
                                                                                                
  ## Current projects                                                                           
                  
  | Project | Description |                                                                     
  |---------|-------------|
  | `bit_sequences` | Can models learn binary classification from synthetic bit patterns? Useful
   for validating the fine-tuning pipeline. |                                                   
  | `capitalization` | Does fine-tuning on 5-letter word capitalization generalize to other word
   lengths? |                                                                                   
  | `folktexts` | TBD |
  | `predictable_or_not` | How do predictable vs unpredictable inputs/outputs affect learning   
  dynamics? Useful for validating training behavior. |                                          
  | `synthetic_twins` | Can an LLM predict twin zygosity from trait measurements? |
                                                                                                
  ## Workflow     
                                                                                                
  Every project uses the same experiment workflow:                                              
   
  1. **Prepare data** — Run the project's data generation script                                
  2. **Design** — `/design-experiment` to plan runs
  3. **Scaffold** — `/scaffold-experiment` to generate configs and SLURM scripts                
  4. **Run** — `/run-experiment` to submit jobs and monitor progress
  5. **Analyze** — `/summarize-experiment` and `/analyze-experiment` to review results          
                                                                                                
  ## Shared utilities                                                                           
                                                                                                
  - `inspect_task_general.py` — A general-purpose evaluation task usable by any project         
  - `general_evaluation_task_design.md` — Design notes for the general evaluation task
                                                                                                
  ## Adding a new project
                                                                                                
  Create a new directory under `projects/` with at least a `README.md` describing               
  the research question and a data preparation script. See any existing project
  for reference.

---

## Addendum: Implementation Notes

*Mattie, 2026-04-03*

### Clarified understanding

After discussion, the proposal boils down to two changes:

1. **In the repo:** Consolidate `experiments/` + `sanity_checks/` → `projects/`. Each project contains task definitions, data generation scripts, inspect tasks, templates, and README. Versioned and shared.

2. **On scratch:** Unify `ck-experiments/` + `ck-sanity-checks/` → one output directory. All experiment runs live under `projects/{project name}/{experiment name}` regardless of whether they're "sanity checks" or "real research."

The distinction between sanity checks and experiments goes away. A project is a project.

### Skill impact

Skills that reference `experiments/` or `sanity_checks/` paths will need updating:

| Area | Current | After |
|------|---------|-------|
| Task scripts in repo | `experiments/folktexts/inspect_task_acs.py` | `projects/folktexts/inspect_task_acs.py` |
| Task scripts in repo | `sanity_checks/bit_sequences/inspect_task_bit_sequences.py` | `projects/bit_sequences/inspect_task_bit_sequences.py` |
| Experiment configs on scratch | `ck-experiments/{name}/` or `ck-sanity-checks/{name}/` | `{unified output}/projects/{project}/{experiment}/` |
| Output on scratch | `ck-outputs/{name}/` | TBD — stays separate or merges into project output dir? |
| design-experiment | Auto-detects sanity check vs experiment from cwd | No longer needed — everything is a project |
| scaffold-experiment | References task scripts in `experiments/` or `sanity_checks/` | References `projects/` |
| claude.local.md | Separate `sanity_checks_dir` and `experiments_dir` vars | One `projects_dir` var |

### What this does NOT change

- The experiment_summary.yaml schema (unchanged)
- The skill pipeline (design → scaffold → run → summarize → analyze → archive)
- The data tier system (`data/green/yellow/red/`)
- How torchtune and inspect-ai are invoked

### Open questions for group discussion

1. **Output directory structure on scratch.** Matt proposes `projects/{project}/{experiment}`. Does `ck-outputs/` also fold in, or stay separate for large checkpoint storage?
2. **Data location.** Matt proposes moving data into projects. The current `data/green/yellow/red/` tiered access system would need to be reconciled. Alternatively, data stays centralized.
3. **Migration.** Rename in place, or create new structure and move incrementally?

---

## Addendum: Deep Analysis

*Mattie + Claude + Bram, 2026-04-06*

### The merge: yes, do it

Both types use identical YAML schemas, scaffold agents, and run/analyze/archive pipelines. The only consequence of the "sanity check or experiment?" question in `param_selection.md` is a path prefix. Meanwhile, `parity_calibration` has 20 subdirectories in `ck-sanity-checks/` and count_digits produced novel OOD findings. The category line is artificial.

> **🦀 Bram says:** *"Two buckets for the same shape of thing is how you get archaeologists arguing about which bucket the weird ones belong in. Parity with twenty subdirectories isn't a sanity check — it's a dissertation chapter that's embarrassed about its origins. Merge them. The category line is already costing you a branching question in every skill for zero functional payoff."*

### ck-outputs: keep separate

| Factor | Merged | Separate |
|--------|--------|----------|
| Checkpoint size | GBs mixed with KB configs | Clean lifecycle separation |
| Archive script | Selective delete within mixed tree | Copy one tree, delete another |
| Disk quota | Can't target subtree | Easy per-directory policies |

Both types already write to `ck-outputs/` today — it's already unified.

> **🦀 Bram says:** *"Checkpoints are hot garbage — literally. They're large and you throw them away. Configs are small and you keep them. The archive script has a clean mental model right now: copy this tree, delete that tree. You merge them and now it has to do archaeology inside a mixed directory, figuring out which subdirectories are keepers and which are landfill. Don't make your tooling that fragile over an aesthetics call."*

### Data: keep centralized

Matt proposed moving data into projects. We recommend against it, but not because of the three-tier system — that never worked. The `data/red/yellow/green/` tiers were aspirational structure, never enforced. No sensitive data was ever placed under real conditions.

Data stays centralized for a simpler reason: **datasets are shared.** 30+ ACS files, 15+ parity datasets, 20+ word lists — all used across multiple experiments. Duplication wastes space; symlinks break archiving. Projects can include a `data/README.md` pointing to canonical locations.

> **🦀 Bram says:** *"The tier system never caught a single fish. Nice dock, no boats. Keep data centralized because it's shared — not because of a governance system that never governed anything. And if you want real data access policy someday, design it from scratch with actual enforcement. A 'KEEP OUT' sign on an unlocked shed is not a vault."*

### Migration plan

**Phase 1 (single PR):**
- `git mv experiments projects` + move `sanity_checks/` contents into `projects/`
- Update ~20 skill/doc/template files
- `claude.local.md.template` gets one `ck-projects/` path instead of two
- Shared utilities (`inspect_task_general.py`, `general_evaluation_task_design.md`) stay at `projects/` root

**Phase 2 (user action after merge):**
- Each user creates `ck-projects/` on scratch and updates their `claude.local.md`

Old experiments stay where they are — their internal paths are hardcoded in YAML, SLURM logs, and WandB. They'll naturally empty as old work is archived.

> **🦀 Bram says:** *"One PR is fine — it's docs and skill files, not compiled code. But be crisp about old experiments: they stay where they are. You can't retroactively rename paths inside experiment_summary.yaml, SLURM logs, and WandB runs. Those are historical records with hardcoded references to the old names. Let them age in place and archive them when you're done. The tide doesn't care about your naming convention."*

### Scope (~20 files)

| Category | Files | Change |
|----------|-------|--------|
| Skill logic | `param_selection.md`, `experiment_generation.md`, design `SKILL.md` | Remove experiment-type branching |
| Scaffold agents | `scaffold-torchtune.md`, `scaffold-inspect.md` | Update paths |
| Other skills | archive, analyze, run `SKILL.md` + `logging.md` | Update paths |
| Workflow tests | 3x `workflow_test*.yaml` | Remove `type: sanity_check` |
| Templates | `claude.local.md.template`, `claude.local.md.della` | Two paths instead of three |
| Docs | `ARCHITECTURE.md`, `ARTIFACT_LOCATIONS.md`, `CLAUDE.md`, `PR_CHECKLIST.md` | Path refs |
| Python | `setup_finetune.py` (help text), `test_archive_experiment.py` (fixtures) | Minor |
| Repo | `git mv experiments projects`, move sanity_checks contents | Mechanical |

**Unchanged:** experiment_summary.yaml schema, skill pipeline, torchtune/inspect-ai invocation.

> **🦀 Bram says:** *"Honestly, the skill simplification is worth more than the directory rename itself. Removing the 'is this a sanity check?' question, collapsing the path conditional, killing the `type: sanity_check` field in workflow tests — that's where the real cognitive load reduction lives. Every branch you remove from a skill is a branch you can't get wrong. Don't forget the shared utilities either — `inspect_task_general.py` and `general_evaluation_task_design.md` aren't a project. They need a clear home at `projects/` root, not to become orphans."*

### Priority

**Beta blocker** for 2026-04-30.