# 08. Архитектура LLM III: dense, MoE и взаимодействие моделей

**Что разбираем.** Dense vs MoE, routing, experts, load balancing, expert parallelism. Общее и активное число параметров, вычислительная и коммуникационная стоимость. DeepSeek-подобные архитектуры как case studies. Отдельно — маршрутизация между готовыми моделями и экспериментальные подходы к обмену латентными представлениями (Mostik). Дообучение с низкоранговыми адаптерами: LoRA на матрицах и тензорах, QLoRA, DoRA.

## Материалы

[Слайды (pdf)](llm_architecture_3_slides.pdf) · [pptx](llm_architecture_3_slides.pptx)

* Параметры и FLOPs dense- и MoE-моделей по конфигам, слой MoE с нуля, коллапс маршрутизатора и две балансировки, стоимость expert parallelism, разбор DeepSeek-V3 → V4 и Qwen3.8-Flash-Next, маршрутизатор между моделями и латентный «мост», LoRA руками, NF4-квантование как в QLoRA, DoRA:
  [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Dustin-RS/LLM_MIPT/blob/mipt_26f/lesson08_llm_architecture_3/llm_architecture_3.ipynb)

Работает на CPU, нужны только `torch`, `numpy`, `matplotlib`. Три маленьких обучения занимают около минуты.

## Дополнительное чтение

**MoE**

1. Switch Transformers: https://arxiv.org/abs/2101.03961, GShard: https://arxiv.org/abs/2006.16668
2. Mixtral of Experts: https://arxiv.org/abs/2401.04088
3. DeepSeekMoE (fine-grained и shared experts): https://arxiv.org/abs/2401.06066
4. Auxiliary-Loss-Free Load Balancing: https://arxiv.org/abs/2408.15664
5. DeepSeek-V3 Technical Report: https://arxiv.org/abs/2412.19437
6. DeepSeek-V4 Technical Report: https://arxiv.org/abs/2606.19348, model card: https://fe-static.deepseek.com/chat/transparency/deepseek-V4-model-card-EN.pdf
7. Qwen3.8-Flash-Next, технический отчёт: https://arxiv.org/abs/2608.30320
8. Hyper-Connections: https://arxiv.org/abs/2409.19606

**Взаимодействие моделей**

9. RouteLLM: https://arxiv.org/abs/2406.18665, FrugalGPT: https://arxiv.org/abs/2305.05176
10. Latent Space Communication via K-V Cache Alignment: https://arxiv.org/abs/2601.06123
11. The Bicameral Model: https://arxiv.org/abs/2605.11167
12. Cache-to-Cache: https://arxiv.org/abs/2510.03215
13. Mostik (материалы компании, научной статьи нет): https://mostik.ai/read-more

**Дообучение с адаптерами**

14. LoRA: https://arxiv.org/abs/2106.09685
15. QLoRA: https://arxiv.org/abs/2305.14314
16. DoRA: https://arxiv.org/abs/2402.09353
17. AdaLoRA: https://arxiv.org/abs/2303.10512, LoRA+: https://arxiv.org/abs/2402.12354, rsLoRA: https://arxiv.org/abs/2312.03732, PiSSA: https://arxiv.org/abs/2404.02948
