# Hi, I'm Ana Stanojević

**Applied AI Scientist** · PhD EPFL · Zürich

I work on LLMs, agents and efficient deep learning, from research to a live product.

## What I'm working on now

**Reward blind spots: what does a language model learn when its grader misses a mistake?**

In reinforcement learning, a model is trained on the score a grader gives its answers. If the grader overlooks one kind of mistake, the model may learn to make that mistake, because it still gets rewarded.

I'm setting up experiments on tool calling, where a model has to pick the right tool and fill in the right arguments. The same open model is trained with a strict grader and with graders that each ignore one kind of mistake, for example wrong arguments. Then I'll check two things: does the model start to exploit the gap, and does the habit carry over to tools it has never seen?

*Work in progress, no results yet. I'll publish the code and results here.*

## Previous research

My PhD, at EPFL and IBM Research, was about energy-efficient neural networks. At Huawei I worked on shorter context for LLMs.

- **Spiking neural networks that work with very few spikes.** [High-performance deep spiking neural networks with 0.3 spikes per neuron](https://doi.org/10.1038/s41467-024-51110-5), Nature Communications, 2024
- **Converting standard networks to spiking ones without losing accuracy.** [An exact mapping from ReLU networks to spiking neural networks](https://doi.org/10.1016/j.neunet.2023.09.011), Neural Networks, 2023
- **Giving an LLM less text to read.** [Rank what helps: fine-tuning an encoder for shorter RAG context](https://www.ana-stanojevic.com/rag-less-context), article, 2026

[All publications on Google Scholar](https://scholar.google.com/citations?user=3DNfrZYAAAAJ)

## Live product: Skaut Careers

**Try it at [skaut.careers](https://skaut.careers).** Skaut shows you which skills your field asks for, helps you learn them in small daily steps and plans what comes next. When you want a new job, it tailors your CV and practises the interview with you by voice.

- LLM agent with 40 tools, built with LangGraph, FastAPI and Claude, with the app hosted on Azure
- RAG over saved jobs, voice mock interviews and an MCP server
- Benchmark of 100+ cases across five professions, used to pick a model for each feature

The code is in a private repository.

## Contact

I love turning cool research into better products. For job and business opportunities, in Switzerland or remote, contact me at [contact@ana-stanojevic.com](mailto:contact@ana-stanojevic.com).

[Website](https://www.ana-stanojevic.com) · [LinkedIn](https://www.linkedin.com/in/ana-stanojevic1/) · [Google Scholar](https://scholar.google.com/citations?user=3DNfrZYAAAAJ) · [Skaut Careers](https://skaut.careers) · [Email](mailto:contact@ana-stanojevic.com)
