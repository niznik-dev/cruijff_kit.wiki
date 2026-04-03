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

## Addendum: Two-Layer Architecture

*Mattie, 2026-04-03*

### The problem with one folder

Matt's proposal puts everything in `projects/` — code, task definitions, data generation scripts, AND the actual research work. But these serve different purposes:

1. **Reusable definitions** — inspect tasks, data generation scripts, templates, README. Versioned, shared between users, stable. "Here's how to run bit sequence experiments."

2. **Active research** — experiment manifests, lab notebook notes, figures, links to runs on scratch. Personal, evolving, gitignored. "Here's what I'm actually investigating with bit sequences."

A new user arriving with a fresh dataset would create the definitions first and might never need the second layer. But once you're iterating on a research question (like the parity exploration with ~12 experiments), you need a place for the narrative that connects them.

### Proposed structure: definitions + projects

```
cruijff_kit/
├── {definitions}/                        # VERSIONED — reusable task definitions
│   ├── README.md                         # "What's available?" (Matt's proposed README)
│   ├── bit_sequences/
│   │   ├── README.md                     # How to use this task
│   │   ├── generate_input_data.py
│   │   ├── inspect_task_bit_sequences.py
│   │   └── templates/
│   ├── folktexts/
│   │   ├── README.md
│   │   ├── inspect_task_acs.py
│   │   └── ...
│   ├── capitalization/
│   ├── predictable_or_not/
│   ├── synthetic_twins/
│   ├── inspect_task_general.py
│   └── general_evaluation_task_design.md
│
├── projects/                             # GITIGNORED — active research
│   ├── parity_exploration/
│   │   ├── project.yaml                  # Experiment manifest
│   │   ├── overview.md                   # Lab notebook
│   │   ├── notes/                        # Deep-dive write-ups
│   │   └── figures/                      # Cross-experiment figures
│   ├── variable_order_sensitivity/
│   │   └── ...
│   └── acs_income_calibration/
│       └── ...
│
├── data/                                 # Existing
├── tools/                                # Existing
└── ...
```

**Key distinction:** The definitions folder and projects folder have **different naming granularity**. `{definitions}/bit_sequences` is a domain — a reusable toolkit. `projects/parity_exploration` is a research thread within that domain. One definition can spawn multiple projects.

### Naming the definitions folder

The folder currently called `experiments/` and `sanity_checks/` would be consolidated into one. The group should choose a name. Candidates:

| Name | Feel |
|------|------|
| **`catalog/`** | Browsable collection of available experiment types |
| **`library/`** | Curated set of reusable task definitions |
| **`playbooks/`** | Step-by-step guides for each domain |

`projects/` is settled for the research work layer.

### project.yaml schema

```yaml
project:
  name: string                         # REQUIRED
  question: string                     # REQUIRED: overarching research question
  created: YYYY-MM-DD                  # REQUIRED
  updated: YYYY-MM-DD                  # REQUIRED (auto-updated on changes)
  status: active | paused | complete   # REQUIRED
  description: string                  # OPTIONAL: 1-3 sentence summary

experiments:                           # Authoritative list of experiments in this project
  - name: string                       # REQUIRED: matches experiment.name
    directory: string                  # REQUIRED: absolute path to experiment dir
    added: YYYY-MM-DD                  # REQUIRED
    role: string                       # OPTIONAL: "baseline", "follow-up", "replication"
    notes: string                      # OPTIONAL: why this experiment is here
```

### Design decisions

- **Projects are optional.** All existing workflows work without one.
- **Projects can be created retroactively.** Run an experiment, realize it's part of a bigger question, create the project and adopt existing experiments into it.
- **project.yaml is the authoritative manifest.** An optional `project:` field in experiment_summary.yaml is a convenience for auto-linking; the canonical list is always project.yaml.
- **No narrative in YAML.** project.yaml is purely structural. All notes and synthesis live in overview.md and notes/.
- **overview.md is the main document.** One narrative document per project, referencing deeper write-ups in notes/ as needed.

### Skill changes

| Skill | Change | Size |
|-------|--------|------|
| **create-project** (new) | Create project directory, project.yaml, overview.md, notes/, figures/. Optionally discover existing experiments by prefix. | New |
| **update-project** (new) | Add/remove experiments, update status/metadata. | New |
| **design-experiment** | Optional Step 0: check for active projects, ask if experiment belongs to one. Optional `project:` field in experiment_summary.yaml. | Small |
| **scaffold-experiment** | After scaffolding, if `project:` field exists, auto-add experiment to project.yaml. | Small |
| **archive-experiment** | Don't remove archived experiments from project.yaml (they still happened). | Tiny |
| summarize-experiment | No changes | — |
| analyze-experiment | No changes | — |

### Implementation plan (3 GitHub issues)

**Issue 1: Project infrastructure + create/update skills**
- Create project.yaml template and schema
- Create `create-project` and `update-project` skills
- Update CLAUDE.md, SKILLS_ARCHITECTURE_SUMMARY.md, ARTIFACT_LOCATIONS.md

**Issue 2: Wire project support into existing skills**
- Add optional `project:` field to experiment_summary.yaml
- Add project context step to design-experiment
- Add auto-link to scaffold-experiment
- Depends on Issue 1

**Issue 3: Bootstrap existing experiment groups**
- Create projects for existing groups (parity exploration, variable order sensitivity)
- Migrate existing synthesis docs into project notes/
- Validates the design end-to-end
- Depends on Issue 1

### Open questions for group discussion

1. **Name for the definitions folder?** `catalog/`, `library/`, or `playbooks/`?
2. **Output directory unification.** Matt proposes `projects/{project}/{experiment}` on scratch. This changes path logic in every skill. Same release or phased?
3. **Data location.** Matt proposes moving data into projects. The current `data/green/yellow/red/` tiered access system would need to be reconciled with per-project data. Alternatively, data stays centralized and definitions reference it.
4. **Phasing.** Should the repo restructure (consolidating experiments/ + sanity_checks/) and the projects layer happen together or sequentially?