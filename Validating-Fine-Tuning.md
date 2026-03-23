# Validating Fine-Tuning: What Does "Works" Mean?

*Exploratory brainstorm by Mattie and Claude, 2026-03-23*

## The Problem

"Fine-tuning works" is ambiguous. It can mean at least four things, each strictly stronger than the last:

1. **The optimization converged** -- loss went down, gradients flowed, nothing exploded
2. **The model's behavior changed** -- outputs differ from the base model
3. **The behavior changed in the intended direction** -- it answers the target task better
4. **The model learned the right thing for the right reasons** -- it generalized from signal, not from shortcuts or memorization

Most fine-tuning papers stop at claim 3 and report held-out accuracy. Almost nobody rigorously tests claim 4. And claim 4 is where the science lives.

A model that runs perfectly but misleads the researcher is worse than one that crashes loudly. At least the crash teaches you something.

## Approaches from the Literature

### The Shuffled Labels Test (Zhang et al., 2017)

Probably the single most elegant validation idea. Train two models: one on real labels, one on randomly shuffled labels. Neural networks can memorize random labels and achieve zero training loss -- so if your evaluation can't distinguish the two models, your evaluation is broken, not your training.

If the real-label model *significantly outperforms* the shuffled-label model on held-out data, you've demonstrated that the training signal contains learnable, generalizable structure and that your model found it.

This is directly buildable in cruijff_kit -- it's just a second run with a shuffled dataset.

### Behavioral Testing / CheckList (Ribeiro et al., 2020)

Instead of aggregate accuracy, test specific expected behaviors with minimal pairs. For an ACS income prediction task, this might look like:

- Take two identical profiles, change only education level -- does predicted income move in the expected direction?
- Take two identical profiles, change only age from 25 to 55 -- same question

This tests whether the model learned *directional relationships* that we know exist in the data, not just aggregate statistical fit.

### Calibration Analysis

A model that "works" shouldn't just be accurate -- its confidence should correlate with its correctness. A fine-tuned model should be better calibrated than a base model on the target domain. If it's accurate but wildly overconfident, it learned to parrot without learning uncertainty -- which is a form of "not working" for research purposes.

cruijff_kit already has infrastructure for this via the `risk_scorer` pipeline and calibration metrics (ECE, Brier, AUC).

### Known-Pattern Recovery

When your domain has well-established empirical regularities, check if the fine-tuned model recovers them. For ACS data: income correlates with education, public coverage correlates with Medicaid expansion, etc. If the model predicts well but *doesn't* reflect these known patterns, it probably learned a shortcut.

### The Synthetic Canary (Mechanical Validation)

Create a completely deterministic task -- "if feature A > X and feature B = Y, then class 1" -- and fine-tune on it. If the model can't learn a simple rule, the pipeline is broken at the mechanical level and nothing downstream matters. This doesn't prove fine-tuning "works" scientifically, but it proves the machinery is sound.

### Ablation Baselines

Compare the fine-tuned model against:

- Base model (zero-shot) -- isolates fine-tuning's contribution
- Base model with few-shot examples -- isolates whether fine-tuning exceeds in-context learning
- Fine-tuned on random subset -- tests data efficiency
- Fine-tuned for fewer steps -- tests whether you overfit

cruijff_kit experiments have already been following this instinct with Phase 0 base model evaluations.

## What Nobody Has Fully Solved

### Shortcut Learning (Geirhos et al., 2020)

Models routinely learn surface-level correlations instead of underlying concepts. A model fine-tuned on ACS data might learn "long text = high income" because higher-income respondents have more complex profiles, not because it understood the economic features. This is notoriously hard to detect without knowing what the shortcuts are *a priori*.

### Goodhart's Law, Recursively

Any metric used to validate fine-tuning can itself become a target to overfit against. Build a shuffled-labels test into the pipeline and optimize until it passes, and you've just added another metric to Goodhart.

### The "Right Reasons" Problem

Even when a model gets the right answer with good calibration on held-out data and recovers known patterns, you still can't be sure it's reasoning the way you think. It might have found a different but equally valid statistical path, or a shortcut that happens to align with the real signal on your test distribution but diverges elsewhere.

## A Validation Ladder

No single test is sufficient. But climbing several rungs gives compounding evidence that narrows the space of ways fine-tuning could be failing silently. It's less "proof it works" and more "systematic elimination of ways it could be broken."

| Rung | Test | What It Catches |
|------|------|-----------------|
| 1 | Synthetic canary | Broken pipeline / optimizer |
| 2 | Shuffled labels | Memorization / broken eval |
| 3 | Held-out accuracy | Overfitting to train set |
| 4 | Calibration | Overconfidence / underconfidence |
| 5 | Known-pattern recovery | Shortcut learning |
| 6 | Behavioral minimal pairs | Wrong causal reasoning |

## What's Actionable for cruijff_kit

The most immediately buildable additions are rungs 1-2:

- **Synthetic canary**: a deterministic toy task that proves the machinery works. Automatable, fast, interpretable.
- **Shuffled label control**: a second run in any experiment design with randomized labels. cruijff_kit is already built to orchestrate multi-run experiments, so this is a natural fit.

Rungs 3-4 are already partially covered by held-out evaluations and the risk_scorer calibration pipeline. Rungs 5-6 would need to be designed per-experiment and are harder to generalize into a single reusable test.

## References

- Zhang, C., Bengio, S., Hardt, M., Recht, B., & Vinyals, O. (2017). Understanding deep learning requires rethinking generalization. *ICLR 2017*.
- Ribeiro, M. T., Wu, T., Guestrin, C., & Singh, S. (2020). Beyond Accuracy: Behavioral Testing of NLP Models with CheckList. *ACL 2020*.
- Geirhos, R., Jacobsen, J. H., Michaelis, C., Zemel, R., Brendel, W., Bethge, M., & Wichmann, F. A. (2020). Shortcut learning in deep neural networks. *Nature Machine Intelligence, 2*(11), 665-673.
