# VLA_DualSystem_DPVLA

**PAI-SG Phase 11 `DP-VLA` - S-verification FAILED - challengers welcome**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| DP-VLA | `control.action_policy` | supervised (imitation) | from_scratch action expert on a frozen public VLM, S budget | fail(below_min) | 0.160 | 0 / 6 |

## Method

The language model runs at a third of the control rate and passes 4 latent tokens to a small CNN policy that runs at every control call. Reference: perfect motion to a random block and a random plate, i.e. the instruction is ignored; minimum = reference + 0.20. Base shared by the VLA repositories of this phase: frozen public SmolVLM-256M-Instruct (first 12 language layers, Apache-2.0) and a flow-matching action expert (4 layers, 384 wide), the layout of SmolVLA at a smaller size. In all of them two pointer queries made from the instruction attend to the image tokens, trained with an auxiliary loss on the demonstrated block and plate positions (not part of the papers). **These are not the SmolVLA weights and not the authors' base model.**

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: A dual process VLA: Efficient robotic manipulation leveraging VLM, 2024

## Results

Data: synthetic 2D table world written for this check (3 blocks and 2 plates of 5 different colours, instruction "put the <colour> block on the <colour> plate"); 6,000 frames from a noisy scripted expert; 200 fixed test scenes in closed loop.

Value: closed-loop success rate (right block released on the right plate within 48 steps).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `va_dpvla` | 0.160 | 0.165 | 0.365 | 0.513 -> 0.045 | fail(below_min) |
| 778 | `va_dpvla_s778` | 0.150 | 0.165 | 0.365 | 0.512 -> 0.024 | fail(below_min) |
| 779 | `va_dpvla_s779` | 0.125 | 0.165 | 0.365 | 0.522 -> 0.029 | fail(below_min) |
| 780 | `va_dpvla_s780` | 0.130 | 0.165 | 0.365 | 0.505 -> 0.058 | fail(below_min) |
| 781 | `va_dpvla_s781` | 0.005 | 0.165 | 0.365 | 0.503 -> 0.365 | fail(below_min) |
| 782 | `va_dpvla_s782` | 0.165 | 0.165 | 0.365 | 0.511 -> 0.040 | fail(below_min) |

All 6 finished seeds: mean 0.122, range 0.005 - 0.165 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| trained_params | 18783485 |
| base | SmolVLM-256M-Instruct (first 12 language layers, frozen) + flow-matching expert |
| bs | 32 |
| demos | 6000 |
| simple_reference | 0.165 |
| train_min | 15.0 |
| peak_vram_gb | 2.66 |

</details>

One synthetic task with simple graphics and idealised gripping. This says nothing about LIBERO, SimplerEnv or real robots, and speed-ups claimed in the paper were not measured. Cause of the failure, checked on the stored model: over-fitting. The action error is 0.030 on training frames and 0.279 on new scenes, where the arm grasps the instructed block in 33 % of the cases (one of three). The small image network of the fast system is trained from scratch on 6,000 frames.

## Known failures - challengers welcome

**This method did not pass the S rule here (seed 777).** The failed runs are published as they are:

- seed 777 (`va_dpvla`): fail(below_min) - 0.1599999964237213 < 0.365
- seed 778 (`va_dpvla_s778`): fail(below_min) - 0.14999999105930328 < 0.365
- seed 779 (`va_dpvla_s779`): fail(below_min) - 0.125 < 0.365
- seed 780 (`va_dpvla_s780`): fail(below_min) - 0.12999999523162842 < 0.365
- seed 781 (`va_dpvla_s781`): fail(below_min) - 0.004999999888241291 < 0.365
- seed 782 (`va_dpvla_s782`): fail(below_min) - 0.16499999165534973 < 0.365

If you can make it pass on the same data and budget, please open an Issue or a Pull Request with your change and the resulting `results/<run>/` files.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `va_dpvla_model.pth` (75.2 MB), SHA-256 `a2c69fb370422c43bd5d1057cea120751422e54a2015335034d7e3c23aadfaf9`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_vla.py --model dpvla --name va_dpvla
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
