(Brainstorming with @claude about how to re-imagine cruijff_kit for agents)

# Making cruijff_kit Agent-Friendly: Recommendations

**Date:** 2025-10-21  
**Project:** cruijff_kit  
**Purpose:** Guide for making the repository work well with AI agents (Claude and others) while maintaining model-agnostic compatibility

---

## Executive Summary

The cruijff_kit codebase is well-structured with clear modular separation and good foundation-level documentation. To make it maximally agent-friendly while supporting both Claude and air-gapped/secure environments, we recommend a **layered documentation strategy**:

- **Base layer**: Standard documentation (markdown, YAML, docstrings) that works for any agent or human
- **Enhancement layer**: Optional Claude-specific features (Claude.md) that don't break compatibility

---

## Table of Contents

1. [Current State Analysis](#current-state-analysis)
2. [Recommended Strategy](#recommended-strategy)
3. [Implementation Roadmap](#implementation-roadmap)
4. [Specific Improvements Needed](#specific-improvements-needed)
5. [Task Manifest Template](#task-manifest-template)
6. [Claude.md Enhancement Template](#claudemd-enhancement-template)

---

## Current State Analysis

### Project Overview

**cruijff_kit** is a toolkit for research with social data and Large Language Models (LLMs), currently in pre-alpha stage. It's built for:
- Fine-tuning LLMs using the PyTorch Tune framework
- Evaluating LLMs with multiple tasks and datasets
- Automating infrastructure tasks like SLURM script generation and data preprocessing

**Location:** `/scratch/gpfs/MSALGANIK/niznik/GitHub/cruijff_kit`
**Language:** Python 3.13 (primary); YAML, SLURM bash scripts (supporting)
**Package Management:** pip, conda, PyTorch

### Project Structure

```
cruijff_kit/
├── README.md                    # Main documentation (comprehensive but dense)
├── pyproject.toml              # Package config (setuptools-based)
├── LICENSE                     # BSD-style license
│
├── tools/                      # Infrastructure & automation tools
│   ├── torchtune/
│   │   ├── setup_finetune.py   # Main entry point for setting up fine-tuning jobs
│   │   ├── custom_recipes/     # Custom PyTorch Tune recipes (2,868 lines)
│   │   │   ├── custom_recipe_utils.py
│   │   │   ├── lora_finetune_single_device_v1.py
│   │   │   ├── lora_finetune_distributed_v1.py
│   │   │   └── lora_finetune_single_device_val.py
│   │   ├── templates/
│   │   │   ├── finetune_template.yaml   # YAML config template
│   │   │   └── finetune_template.slurm  # SLURM script template
│   │   └── yaml_refs/          # Default YAML references
│   │
│   ├── inspect/
│   │   └── setup_inspect.py    # Set up evaluation/inspection jobs
│   │
│   └── huygensweeper/          # Hyperparameter sweep tool
│       ├── generate_sweep.py
│       └── sweep_params.yaml
│
├── tasks/                      # Research task implementations
│   ├── capitalization/         # Simple fine-tuning task (well-documented)
│   │   ├── README.md           # Detailed walkthrough with multiple options
│   │   ├── input/              # Training data generation
│   │   ├── templates/          # Task-specific templates
│   │   ├── setup_finetune.yaml # Example config
│   │   └── [various .json/.parquet files]
│   │
│   └── synthetic_twins/        # Original research task (minimally documented)
│       ├── preproc.py
│       └── README.md           # Minimal - needs documentation
│
├── tests/                      # Test datasets & generators
│   ├── bit_sequences/
│   │   ├── README.md           # Good - includes usage examples
│   │   ├── generate.py
│   │   └── [train.json, test.json]
│   │
│   └── predictable_or_not/
│       ├── README.md
│       ├── generate_data.py
│       └── [.json data files]
│
├── utils/                      # Utility functions
│   ├── llm_utils.py           # Model loading, inference, hidden state extraction
│   ├── run_names.py           # Random name generation (1000+ adjectives/nouns)
│   ├── check_if_model_is_finetuned.py
│   ├── convert_json_to_parquet.py
│   ├── convert_arrow_to_parquet.py
│   └── finetune_custom_metrics.py
│
├── heterogeneity/             # Analysis tools
│   ├── heterogeneity_eval.py
│   └── heterogeneity_report.py
│
├── misc/                      # Experimental/miscellaneous scripts
│   └── [various experimental scripts]
│
└── logs/                      # SLURM job outputs
```

### Main Components & Modules

#### Core Entry Points

| Module | Purpose | Key Features |
|--------|---------|--------------|
| `tools/torchtune/setup_finetune.py` | Generates fine-tuning configs & SLURM scripts | 79 CLI args; config file + CLI override support; comprehensive validation |
| `tools/inspect/setup_inspect.py` | Sets up model evaluation jobs | inspect-ai integration |
| `tools/huygensweeper/generate_sweep.py` | Hyperparameter sweep generation | Automated sweep configuration |

#### Core Utilities

| Module | Purpose | Complexity |
|--------|---------|-----------|
| `utils/llm_utils.py` | Model loading, inference, feature extraction | Medium - uses HuggingFace & PEFT |
| `utils/run_names.py` | Generate random descriptive run names | Low - clever implementation with 1000+ words |
| `tools/torchtune/custom_recipes/custom_recipe_utils.py` | Adapter file management for LoRA | Low - focused utility |

#### Research Tasks

- **Capitalization**: Well-documented; implements word capitalization prediction task
- **Bit Sequences**: Good documentation; binary sequence classification
- **Predictable or Not**: Probabilistic sequence prediction
- **Synthetic Twins**: Original research; minimal documentation (needs improvement)

### Technology Stack

| Layer | Technologies |
|-------|--------------|
| **ML Framework** | PyTorch, torchtune, transformers, PEFT (LoRA) |
| **Data Processing** | datasets, pandas-compatible formats (JSON/Parquet) |
| **Monitoring** | Weights & Biases (wandb), inspect-ai |
| **Infrastructure** | SLURM (HPC clusters), conda/pip packaging |
| **Configuration** | YAML |
| **Data Formats** | JSON, Parquet, HDF5 |

### Current Documentation Strengths

1. **README.md** - Comprehensive with prerequisites, installation, model download walkthrough
2. **Task Documentation** - `tasks/capitalization/README.md` is excellent; multi-part walkthrough
3. **Test Documentation** - `tests/bit_sequences/README.md` includes usage examples
4. **Code-Level Documentation** - Some utilities have good docstrings (e.g., `run_names.py`)

### Documentation Gaps (Agent Pain Points)

1. **No High-Level Architecture Document** - How components interact isn't documented
2. **Minimal Module Docstrings** - Many modules lack purpose documentation
3. **No Configuration Schema** - YAML structure not formally documented
4. **Complex CLI Without Reference** - 79 arguments in setup_finetune.py without structured guide
5. **Inconsistent Task Documentation** - synthetic_twins has placeholder README
6. **No Troubleshooting Guide** - Common errors not documented
7. **Custom Recipe Selection Unclear** - Multiple variants exist without selection guidance
8. **Implicit Dependencies** - Assumes HuggingFace token, SLURM, specific directory structures

---

## Recommended Strategy

### Core Principle: Layered Documentation

The key is to create a **layered documentation structure** where:
- **Base layer**: Standard documentation that works for any agent/human
- **Enhancement layer**: Optional Claude-specific features that don't break compatibility

### Why This Approach?

✅ **Model-agnostic base**: Standard markdown + YAML works everywhere  
✅ **No vendor lock-in**: Core docs aren't Claude-specific  
✅ **Air-gap friendly**: Local agents can read standard docs without web access  
✅ **Claude-enhanced**: Optional Claude.md provides tailored guidance  
✅ **Maintainable**: Single source of truth (don't duplicate docs)  
✅ **Progressive enhancement**: Start simple, add agent-specific optimizations later  

### Layer 1: Universal Agent-Friendly Documentation

These improve usability for **any AI agent OR human**:

#### Create These Files:

1. **`ARCHITECTURE.md`** - High-level system design
   - Component interaction diagram
   - Data flow from raw data → fine-tuning → evaluation
   - When to use each tool/task
   - Extension points for custom tasks

2. **`docs/configuration-schema.md`** - YAML format specification
   - Complete schema documentation
   - Field descriptions and types
   - Example configurations
   - Validation rules

3. **`docs/cli-reference.md`** - Organized CLI argument documentation
   - Grouped by purpose (required, model config, training config, infrastructure)
   - Common patterns and examples
   - Conflict rules (mutually exclusive options)
   - Default values

4. **`docs/workflows/`** - Step-by-step task workflows
   - One file per task (capitalization, synthetic_twins, etc.)
   - Prerequisites checklist
   - Command sequences
   - Expected outputs and validation

5. **Task Manifests** - `manifest.yaml` in each task directory
   - Programmatically accessible metadata
   - I/O specifications
   - Dependencies
   - Validation criteria

6. **Module-Level Docstrings** - In all main entry points
   - Purpose and scope
   - Key functions/classes
   - Usage examples
   - Related modules

**Why this works universally:**
- Structured markdown is readable by all LLMs
- Clear hierarchies help agents navigate
- Explicit schemas reduce hallucination
- YAML manifests are machine-parseable
- No vendor lock-in

### Layer 2: Claude-Specific Enhancements (Optional)

Add/enhance `Claude.md` file with:
- Quick navigation links
- Common workflow patterns
- Edge case handling
- Task-specific guidance shortcuts
- Architecture context pointers

**Why this approach is great:**
- Claude.md is a standard convention for Claude-specific guidance
- Other agents ignore it (no harm)
- You maintain flexibility for air-gapped environments
- The underlying docs work for any agent

---

## Implementation Roadmap

### Phase 1: Universal Foundations (Priority: HIGH)

These work for any agent and provide immediate value:

#### 1. Add Module Docstrings

**Files to update:**
- `tools/torchtune/setup_finetune.py`
- `tools/inspect/setup_inspect.py`
- `tools/torchtune/custom_recipes/*.py` (all recipes)
- `utils/llm_utils.py`
- `heterogeneity/*.py`

**Template:**
```python
"""
Module: tools.torchtune.setup_finetune

Purpose:
    Generates fine-tuning configuration files and SLURM job scripts for
    PyTorch Tune LoRA fine-tuning workflows.

Key Functions:
    - parse_arguments(): Handles 79 CLI arguments with validation
    - generate_config(): Creates YAML configs from templates
    - generate_slurm_script(): Produces SLURM batch scripts

Usage:
    python setup_finetune.py --model_name llama3.2 --task_type binary \\
        --train_file data.json --output_dir ./outputs

Related Modules:
    - custom_recipes: Training loop implementations
    - setup_inspect.py: Evaluation setup (use after fine-tuning)
"""
```

#### 2. Create `ARCHITECTURE.md`

**Structure:**
```markdown
# cruijff_kit Architecture

## Overview
[High-level purpose and design philosophy]

## Component Diagram
┌─────────────────────────────────────────────────────────────┐
│                        cruijff_kit                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────┐      ┌───────────┐      ┌─────────────┐       │
│  │  Tasks   │──────│  Tools    │──────│  Custom     │       │
│  │          │      │           │      │  Recipes    │       │
│  │ • cap.   │      │ • setup_  │      │             │       │
│  │ • synth  │      │   finetune│      │ • single    │       │
│  │ • bits   │      │ • setup_  │      │ • distrib   │       │
│  └────┬─────┘      │   inspect │      │ • val       │       │
│       │            └────┬──────┘      └──────┬──────┘       │
│       │                 │                   │               │
│       └─────────────────┼───────────────────┘               │
│                         │                                   │
│                    ┌────▼─────┐                             │
│                    │  Utils   │                             │
│                    │          │                             │
│                    │ • llm_   │                             │
│                    │   utils  │                             │
│                    │ • convert│                             │
│                    └──────────┘                             │
└─────────────────────────────────────────────────────────────┘

## Data Flow
1. Raw data preparation (task-specific)
2. Preprocessing (if needed)
3. Fine-tuning setup (setup_finetune.py)
4. Training execution (SLURM + custom recipes)
5. Evaluation (setup_inspect.py)

## Component Responsibilities
[Detailed breakdown of each component]

## Extension Points
[How to add custom tasks, recipes, etc.]
```

#### 3. Create `docs/cli-reference.md`

**Structure:**
```markdown
# CLI Reference: setup_finetune.py

## Required Arguments

### --model_name
- **Type:** string
- **Purpose:** Base model to fine-tune
- **Examples:** "llama3.2", "meta-llama/Llama-3.2-1B"
- **Notes:** Must be available on HuggingFace or local path

### --task_type
- **Type:** choice ["binary", "multiclass", "regression"]
- **Purpose:** Classification task type
- **Default:** None (required)

## Model Configuration

[Group arguments by logical category]

## Training Configuration

[Learning rate, batch size, epochs, etc.]

## Infrastructure Configuration

[SLURM, environment, paths]

## Common Patterns

### Binary Classification Setup
```bash
python setup_finetune.py \\
    --model_name llama3.2 \\
    --task_type binary \\
    --train_file data.json \\
    --output_dir ./outputs
```

### Multi-GPU Training
[Example with distributed recipe]

## Argument Conflicts

- Cannot use both `--conda_env` and `--venv`
- `--distributed` requires `--nproc_per_node`
```

#### 4. Create Task Manifests

Add `manifest.yaml` to each task directory. See template in next section.

#### 5. Create `docs/workflows/`

Create step-by-step guides:
- `capitalization-workflow.md`
- `synthetic-twins-workflow.md`
- `bit-sequences-workflow.md`
- `custom-task-workflow.md` (template for new tasks)

**Template structure:**
```markdown
# Workflow: [Task Name]

## Prerequisites
- [ ] Model downloaded
- [ ] HuggingFace token configured
- [ ] Data prepared

## Steps

### 1. Prepare Data
```bash
# Commands
```

### 2. Generate Configuration
```bash
# Commands
```

### 3. Submit Job
```bash
# Commands
```

### 4. Monitor Training
```bash
# Check logs, wandb, etc.
```

### 5. Validate Results
```bash
# Evaluation commands
```

## Expected Outputs
- Model checkpoint: `path/to/checkpoint`
- Metrics: accuracy > 0.85

## Troubleshooting
- Common error X → solution Y
```

### Phase 2: Claude Optimization (Priority: MEDIUM)

#### 6. Enhance `Claude.md`

See template in next section.

#### 7. Add Inline Documentation

Improve function-level docstrings with:
- Comprehensive parameter descriptions
- Return value specifications
- Usage examples
- Error conditions

#### 8. Create `docs/troubleshooting.md`

Document common errors:
- "Model not finetuned" error
- SLURM submission failures
- CUDA out of memory
- Configuration validation errors

### Phase 3: Advanced Features (Priority: LOW)

#### 9. API Documentation

Auto-generate from docstrings using Sphinx/pdoc.

#### 10. Interactive Examples

Jupyter notebooks for common workflows.

---

## Specific Improvements Needed

### Areas Requiring Documentation

#### High Priority

1. **`tools/torchtune/setup_finetune.py`**
   - Add module docstring explaining purpose, workflow, relationship to recipes
   - Group CLI arguments with comments
   - Document validation logic

2. **`tasks/synthetic_twins/`**
   - Expand README from placeholder to full workflow
   - Document preprocessing requirements (preproc.py)
   - Create manifest.yaml
   - Explain data format

3. **`heterogeneity/` module**
   - Add module-level docstring explaining purpose
   - Document when/how to use these tools
   - Add usage examples

4. **Custom recipes selection**
   - Document in custom_recipes/__init__.py or README:
     - `lora_finetune_single_device_v1.py` - Basic single GPU
     - `lora_finetune_distributed_v1.py` - Multi-GPU (requires --nproc_per_node)
     - `lora_finetune_single_device_val.py` - Single GPU with validation during training

#### Medium Priority

5. **YAML configuration schema**
   - Document all fields with types, defaults, validation rules
   - Provide minimal and full examples

6. **Environment setup**
   - Document hardware requirements per model size
   - Required credentials/tokens
   - Directory structure expectations
   - Cluster-specific constraints (della cluster specifics)

7. **Data format specifications**
   - JSON schema for training data
   - Parquet schema
   - When to use each format

#### Low Priority

8. **Utility functions**
   - Expand docstrings in utils/ with usage examples
   - Document expected tensor dimensions in llm_utils.py

9. **Experiment tracking**
   - Document wandb integration
   - How to access/interpret results

---

## Task Manifest Template

Create `manifest.yaml` in each task directory:

```yaml
# manifest.yaml template for cruijff_kit tasks

task_name: "task_identifier"
display_name: "Human Readable Task Name"
description: "Brief description of what this task does and its research purpose"

task_type: "binary_classification"  # or multiclass_classification, regression, generation

# Input specifications
inputs:
  format: "json"  # or parquet, csv
  schema:
    text:
      type: "string"
      description: "Input text field"
    label:
      type: "integer"
      description: "Target label (0 or 1 for binary)"
      range: [0, 1]

  training_file: "train_data.json"
  validation_file: "val_data.json"  # optional
  test_file: "test_data.json"

# Output specifications
outputs:
  model_checkpoint: "checkpoints/{model_name}_{task_name}"
  metrics:
    - "accuracy"
    - "loss"
    - "f1_score"  # optional
  logs: "logs/{run_name}/"

# Preprocessing requirements
preprocessing:
  required: false
  script: null  # or "preproc.py" if preprocessing needed
  description: null

# Dependencies
dependencies:
  python_version: ">=3.10"
  packages:
    - "transformers>=4.30"
    - "torch>=2.0"
    - "datasets>=2.0"

# Recommended configuration
recommended_config:
  model: "meta-llama/Llama-3.2-1B"
  batch_size: 8
  learning_rate: 5.0e-5
  epochs: 3
  lora_rank: 8
  lora_alpha: 16

# Validation criteria
validation:
  test_file: "test_data.json"
  expected_metrics:
    accuracy: ">0.85"
    loss: "<0.3"

# Documentation
documentation:
  readme: "README.md"
  workflow: "docs/workflows/{task_name}-workflow.md"
  examples: "templates/setup_finetune.yaml"

# Metadata
metadata:
  created: "2024-01-01"
  updated: "2024-06-01"
  authors: ["Author Name"]
  status: "stable"  # or experimental, deprecated
  tags: ["nlp", "classification", "fine-tuning"]
```

**Example: Capitalization Task**

```yaml
task_name: "capitalization"
display_name: "Word Capitalization Prediction"
description: "Predict whether a word should be capitalized based on its context in a sentence"

task_type: "binary_classification"

inputs:
  format: "json"
  schema:
    text:
      type: "string"
      description: "Sentence with target word in context"
    label:
      type: "integer"
      description: "1 if word should be capitalized, 0 otherwise"
      range: [0, 1]

  training_file: "train_capitalization.json"
  test_file: "test_capitalization.json"

outputs:
  model_checkpoint: "checkpoints/llama_{timestamp}_capitalization"
  metrics:
    - "accuracy"
    - "loss"
  logs: "logs/capitalization_experiments/"

preprocessing:
  required: false
  script: null
  description: "Data already in correct format"

dependencies:
  python_version: ">=3.10"
  packages:
    - "transformers>=4.30"
    - "torch>=2.0"
    - "datasets>=2.0"

recommended_config:
  model: "meta-llama/Llama-3.2-1B"
  batch_size: 8
  learning_rate: 5.0e-5
  epochs: 3
  lora_rank: 8
  lora_alpha: 16

validation:
  test_file: "test_capitalization.json"
  expected_metrics:
    accuracy: ">0.85"

documentation:
  readme: "tasks/capitalization/README.md"
  workflow: "docs/workflows/capitalization-workflow.md"
  examples: "tasks/capitalization/templates/setup_finetune.yaml"

metadata:
  created: "2024-01-01"
  updated: "2024-06-01"
  authors: ["cruijff_kit team"]
  status: "stable"
  tags: ["nlp", "binary-classification", "capitalization"]
```

---

## Claude.md Enhancement Template

Enhance the existing Claude.md file with this structure:

```markdown
# Claude Code Instructions for cruijff_kit

## Project Overview

cruijff_kit is a toolkit for fine-tuning and evaluating LLMs on social science research tasks.
Main use cases: LoRA fine-tuning with PyTorch Tune, automated SLURM job generation, model evaluation.

## Quick Navigation

### Main Entry Points
- Fine-tuning setup: [setup_finetune.py](tools/torchtune/setup_finetune.py)
- Evaluation setup: [setup_inspect.py](tools/inspect/setup_inspect.py)
- Hyperparameter sweeps: [generate_sweep.py](tools/huygensweeper/generate_sweep.py)

### Key Directories
- Tasks: [tasks/](tasks/) - Research task implementations
- Utilities: [utils/](utils/) - Helper functions for models, data conversion
- Custom Recipes: [custom_recipes/](tools/torchtune/custom_recipes/) - Training loop implementations
- Templates: [templates/](tools/torchtune/templates/) - YAML and SLURM templates

### Documentation
- Architecture: [ARCHITECTURE.md](ARCHITECTURE.md)
- CLI Reference: [docs/cli-reference.md](docs/cli-reference.md)
- Configuration Schema: [docs/configuration-schema.md](docs/configuration-schema.md)
- Workflows: [docs/workflows/](docs/workflows/)

## Common Workflows

### When users ask to "set up a fine-tuning job"

1. Gather requirements:
   - Model name (e.g., llama3.2)
   - Task type (binary, multiclass, regression)
   - Dataset location
   - Output directory preference

2. Check task-specific requirements:
   - Read the task's manifest.yaml (if exists) for recommended config
   - Check if preprocessing is required
   - Review expected metrics for validation

3. Reference documentation:
   - [docs/cli-reference.md](docs/cli-reference.md) for argument options
   - Task-specific workflow in [docs/workflows/](docs/workflows/)

4. Generate command using setup_finetune.py with appropriate flags

5. Validate configuration before submission

### When users ask about "architecture" or "how components work"

Before answering, read:
- [ARCHITECTURE.md](ARCHITECTURE.md) - System overview and data flow
- [docs/configuration-schema.md](docs/configuration-schema.md) - Config structure
- Relevant task manifest.yaml for task-specific details

### When users ask to "add a new task"

Follow the workflow in docs/workflows/custom-task-workflow.md:
1. Create task directory structure
2. Prepare training/test data in JSON or Parquet
3. Create manifest.yaml (use template)
4. Write task README with workflow
5. Create example configuration in templates/
6. Test with small model first

## Edge Cases & Special Handling

### synthetic_twins Task
- **Important**: Requires preprocessing via preproc.py BEFORE fine-tuning
- Data format is non-standard; check README carefully
- Still in experimental stage

### Custom Recipe Selection
When users need to choose a recipe:
- **Single GPU, basic**: `lora_finetune_single_device_v1.py`
- **Multi-GPU/distributed**: `lora_finetune_distributed_v1.py` (requires --nproc_per_node)
- **Single GPU with validation**: `lora_finetune_single_device_val.py` (tracks val loss during training)

Reference: [custom_recipes/](tools/torchtune/custom_recipes/)

### SLURM Templates
- Current templates assume **della cluster** environment
- If user is on different HPC system, may need to adjust:
  - Partition names
  - Module system commands
  - Scratch directory paths

### Environment Setup
Users must have:
- HuggingFace token configured (for model downloads)
- SLURM access (for job submission)
- Conda or venv for Python environment
- Cannot use both --conda_env and --venv (mutually exclusive)

## Task-Specific Files

Each task directory should contain:
- **README.md** - Complete workflow documentation
- **manifest.yaml** - Machine-readable task specifications (I/O, dependencies, validation)
- **templates/** - Example configuration files
- **Data files** - Training/test datasets

Well-documented tasks for reference:
- [tasks/capitalization/](tasks/capitalization/) - Excellent example
- [tests/bit_sequences/](tests/bit_sequences/) - Good structure

## Troubleshooting Quick Reference

### "Model not finetuned" error
- Model checkpoint path incorrect
- Adapter files missing
- Check with utils/check_if_model_is_finetuned.py

### SLURM submission fails
- Verify SLURM is accessible: `sinfo`
- Check partition names match cluster config
- Validate script syntax with `sbatch --test-only`

### CUDA out of memory
- Reduce batch_size
- Use gradient_accumulation_steps
- Consider smaller model or distributed training

### Configuration validation errors
- Check YAML syntax with yamllint
- Verify against schema in docs/configuration-schema.md
- Ensure required fields are present

## Context Priorities

When answering questions:
1. **Check task manifests first** - They contain authoritative task specs
2. **Reference ARCHITECTURE.md** - For system-level questions
3. **Use CLI reference** - For argument questions
4. **Read task READMEs** - For workflow questions
5. **Check code directly** - Only if documentation is unclear

## Code Modification Guidelines

When helping users modify code:
- Prefer editing existing files over creating new ones
- Maintain consistent style (follow existing code patterns)
- Add docstrings for new functions/modules
- Update relevant documentation (README, manifest.yaml)
- Suggest testing with capitalization task first (it's simple and well-tested)

## Data Format Standards

- **JSON**: Line-delimited JSON for large datasets, standard JSON for small
- **Parquet**: Preferred for large datasets (faster loading)
- **Conversion**: Use utils/convert_json_to_parquet.py when needed

Expected schema (for classification tasks):
```json
{"text": "input text here", "label": 0}
```

## Metrics & Evaluation

- Training metrics logged to wandb (if configured)
- Evaluation via inspect-ai framework (setup_inspect.py)
- Custom metrics available in utils/finetune_custom_metrics.py

## Security & Environment Notes

- Code assumes HPC/cluster environment (SLURM)
- Some users work in air-gapped/secure environments (no web access)
- Base documentation should work without external dependencies
---

## Benefits Summary

### For Any Agent (Including Air-Gapped Models)

✅ **Clear Architecture** - ARCHITECTURE.md provides system overview  
✅ **Structured Metadata** - YAML manifests are machine-parseable  
✅ **Comprehensive Reference** - CLI arguments, config schema documented  
✅ **Step-by-Step Workflows** - Task workflows provide clear guidance  
✅ **Self-Documenting Code** - Module and function docstrings  
✅ **No External Dependencies** - All docs are local markdown/YAML  

### Claude-Specific Advantages

✅ **Quick Navigation** - Direct file links in Claude.md  
✅ **Workflow Shortcuts** - Pre-defined patterns for common tasks  
✅ **Edge Case Handling** - Known gotchas documented  
✅ **Context Prioritization** - Guidance on what to read first  
✅ **Troubleshooting** - Quick reference for common errors  

### For Your Team

✅ **Single Source of Truth** - No duplicate documentation  
✅ **Maintainable** - Standard formats (markdown, YAML, docstrings)  
✅ **Onboarding** - New team members can read same docs  
✅ **Flexibility** - Works with current and future agent models  
✅ **No Lock-In** - Can switch agents without rewriting docs  

---

## Next Steps

### Immediate Actions (Week 1)

1. ✅ Create this recommendations document
2. ⬜ Create `ARCHITECTURE.md` with component diagram
3. ⬜ Add module docstrings to main entry points:
   - `tools/torchtune/setup_finetune.py`
   - `tools/inspect/setup_inspect.py`
   - Custom recipes
4. ⬜ Create first task manifest: `tasks/capitalization/manifest.yaml`

### Short-Term (Week 2-3)

5. ⬜ Create `docs/cli-reference.md` for setup_finetune.py
6. ⬜ Create `docs/configuration-schema.md`
7. ⬜ Document synthetic_twins task properly
8. ⬜ Create workflow docs for each task
9. ⬜ Enhance Claude.md with navigation and shortcuts

### Medium-Term (Month 1-2)

10. ⬜ Create manifests for all tasks
11. ⬜ Add comprehensive function docstrings
12. ⬜ Create troubleshooting guide
13. ⬜ Document environment requirements
14. ⬜ Create custom task template/guide

### Long-Term (Ongoing)

15. ⬜ Auto-generate API docs from docstrings
16. ⬜ Create interactive Jupyter examples
17. ⬜ Maintain docs as code evolves

---

## Questions for Discussion

1. **Priority**: Which improvements would provide most immediate value?
2. **Ownership**: Who will maintain Claude.md vs. base documentation?
3. **Format**: Any preference for diagram format in ARCHITECTURE.md? (ASCII, Mermaid, images?)
4. **Scope**: Should we document experimental features in misc/ or keep them undocumented?
5. **Air-Gap**: What specific models/agents will be used in secure environments?

---

## Conclusion

By implementing a layered documentation strategy, cruijff_kit can:
- Work excellently with Claude Code (enhanced experience)
- Remain compatible with any AI agent (model-agnostic base)
- Support air-gapped/secure environments (local-first docs)
- Improve human usability (clear reference materials)
- Maintain flexibility for future changes (no vendor lock-in)

The key is building **universal foundations** (markdown, YAML, docstrings) that work everywhere, then **optionally enhancing** the Claude experience through Claude.md without compromising compatibility.