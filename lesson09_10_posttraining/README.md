# 09–10. Post-training: от base model к reasoning-моделям

Два занятия по одной общей презентации: как предобученную модель превращают в ассистента, который следует инструкциям, и как с помощью проверяемых наград учат рассуждать.

## Материалы

[Слайды (pdf)](posttraining_slides.pdf) — общие для занятий 09 и 10.

Ноутбуков к этим занятиям нет.

## Занятие 09: Post-training I

**Instruction following и обучение по обратной связи.** От base model к instruction model. SFT, данные для обучения инструкциям и предпочтениям. Введение в RL: policy, reward, оптимизация поведения. RLHF и RLAIF, reward models, DPO как отдельный подход к обучению на предпочтениях. Различаем источник обратной связи и алгоритм оптимизации. Alignment и его ограничения.

Слайды 1–62: предобучение и данные, SFT, RLHF и DPO.

### Дополнительное чтение

**Предобучение и данные**

1. Chinchilla, *Training Compute-Optimal Large Language Models*: https://arxiv.org/abs/2203.15556
2. *Scaling Data-Constrained Language Models*: https://arxiv.org/abs/2305.16264
3. DataComp-LM (DCLM): https://arxiv.org/abs/2406.11794
4. *Deduplicating Training Data Makes Language Models Better*: https://arxiv.org/abs/2107.06499
5. *Documenting Large Webtext Corpora* (аудит C4): https://arxiv.org/abs/2104.08758
6. RegMix: https://arxiv.org/abs/2407.01492

**SFT**

7. InstructGPT, *Training language models to follow instructions with human feedback*: https://arxiv.org/abs/2203.02155
8. LIMA: https://arxiv.org/abs/2305.11206
9. *Does Fine-Tuning LLMs on New Knowledge Encourage Hallucinations?*: https://arxiv.org/abs/2405.05904

**Обучение на предпочтениях**

10. Constitutional AI (RLAIF): https://arxiv.org/abs/2212.08073
11. DPO: https://arxiv.org/abs/2305.18290, SimPO: https://arxiv.org/abs/2405.14734
12. *Human Feedback is not Gold Standard*: https://arxiv.org/abs/2309.16349
13. *Whose Opinions Do Language Models Reflect?*: https://arxiv.org/abs/2303.17548
14. *Scaling Laws for Reward Model Overoptimization*: https://arxiv.org/abs/2210.10760
15. *A Long Way to Go: Investigating Length Correlations in RLHF*: https://arxiv.org/abs/2310.03716

## Занятие 10: Post-training II

**Reasoning models и проверяемые награды.** RLVR, verifiers, GRPO на уровне основной идеи, rejection sampling, distillation, test-time compute. Почему код и математика удобны для обучения с проверяемым результатом. DeepSeek-R1 как сквозной пример: от сигнала награды до reasoning-поведения и переноса в меньшую модель. Reward hacking и ограничения проверки.

Слайды 63–87: RLVR, PPO и DeepSeek-R1, RLVR-среды для LLM.

### Дополнительное чтение

**PPO и GRPO**

1. *The 37 Implementation Details of PPO*: https://iclr-blog-track.github.io/2022/03/25/ppo-implementation-details/
2. *Secrets of RLHF in Large Language Models, Part I: PPO*: https://arxiv.org/abs/2307.04964
3. DeepSeekMath (GRPO): https://arxiv.org/abs/2402.03300

**DeepSeek-R1 и reasoning-модели**

4. DeepSeek-R1: https://arxiv.org/abs/2501.12948
5. *Understanding R1-Zero-Like Training: A Critical Perspective*: https://arxiv.org/abs/2503.20783
6. s1: Simple test-time scaling: https://arxiv.org/abs/2501.19393
7. Kimi k1.5: https://arxiv.org/abs/2501.12599
8. Qwen3 Technical Report: https://arxiv.org/abs/2505.09388
9. *Why Language Models Hallucinate*: https://arxiv.org/abs/2509.04664

**Среды для RL с проверяемой наградой**

10. Search-R1: https://arxiv.org/abs/2503.09516
11. WebShop: https://arxiv.org/abs/2207.01206
12. τ²-bench: https://arxiv.org/abs/2506.07982

**Курс, на который опирается презентация**

13. Stanford CS336, Language Modeling from Scratch (весна 2025), лекции 14–16: https://stanford-cs336.github.io/spring2025/
