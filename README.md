# cyberbullying_qwen
Cyberbullying Detection using Qwen2.5:7b LLM

An LLM-based cyberbullying detection system using Qwen2.5-7B for multi-class classification of cyberbullying content on a Twitter/X dataset containing over 47,000 tweets. This project explores the capability of Large Language Models (LLMs) in understanding contextual toxicity, hate speech, and targeted harassment across multiple cyberbullying categories.

Features:
- Cyberbullying text classification
- LLM-based inference using Qwen2.5-7B
- Twitter/X text preprocessing
- Large-scale dataset handling
- Prompt-based or instruction-based classification
- Evaluation using standard classification metrics
- End-to-end experimentation in Jupyter Notebook

Tech Stack:
- Python
- PyTorch
- Hugging Face Transformers
- Qwen2.5-7B
- Jupyter nnotebook

Dataset:
- Source: Twitter/X dataset
- Total samples: ~47,000 tweets
- Task: Multi-class cyberbullying classification
- Labels:
    - not_cyberbullying: The tweet is safe and contains no bullying
    - age: The tweet contains bullying based on someone's age
    - gender: The tweet contains bullying based on someone's gender
    - ethnicity	The tweet contains bullying based on someone's race or ethnicity
    - religion	The tweet contains bullying based on someone's religion
    - other_cyberbullying	The tweet contains bullying that does not fit the other categories
