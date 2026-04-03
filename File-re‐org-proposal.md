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