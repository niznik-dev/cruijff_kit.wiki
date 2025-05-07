# Upgrades

This is a collection of upgrade procedures for different dependencies we have (it will likely be a work in progress as we add to the list) 

## For `torchtune` upgrades:

- [ ] Create an upgrade issue and branch (e.g. 44-upgrade-to-torchtune-0_7_0)
- [ ] Checkout the branch locally with the ttenv activated and `run pip install -U torchtune==x.y.z`
- [ ] When successful, run any tests we have (https://github.com/niznik-dev/predicting-zygosity/issues/5?)
  - [ ] If there are problems, update code until they pass
  - [ ] Then make sure the code is still compatible with the previous version
- [ ] Merge into main

## TODOs?

- `wandb`?
- `python`?
- `pytorch`...but we should just be following `torchtune` for that