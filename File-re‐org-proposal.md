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