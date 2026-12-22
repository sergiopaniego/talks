# Where Do RL Environments Come From? Turning Real Data into Tasks, Rewards and Training

[![Where Do RL Environments Come From?](../assets/covers/pytorch_day_japan_26.jpg)](https://youtu.be/Z1DgD8g_Gz0)

**PyTorch Day Japan, Tokyo, 10 Dec 2026.** With [Adithya S Kolavi](https://huggingface.co/AdithyaSK).

[Video](https://youtu.be/Z1DgD8g_Gz0) | [Slides (HF Space)](https://huggingface.co/spaces/FineEnvs/pytorch-day-japan-2026-slides) | [PDF](./Where%20Do%20RL%20Environments%20Come%20From.pdf)

## About the talk

Every RL environment comes down to four decisions before any training happens:

1. Which domain has data you can check?
2. How do rows become tasks of the right difficulty?
3. What reward survives a model trying to game it?
4. Which framework serves it to trainers and agents?

We go through each one, then train on the result with GRPO in TRL, using OpenEnv and Harbor to serve the environment. The second half walks through six environments from FineEnvs that we built this way, and what training on them showed.

## Resources

- [FineEnvs](https://huggingface.co/FineEnvs): all the recipes, the six in the talk included ([code on GitHub](https://github.com/adithya-s-k/FineEnvs))
- [Multi-harness RL](https://huggingface.co/spaces/FineEnvs/multi-harness-rl): training one coding agent across several harnesses
- [TRL](https://github.com/huggingface/trl) and [OpenEnv](https://github.com/openenv/OpenEnv)
