Word2Vec Semantic Similarity & Embeddings Exploration

An introductory Natural Language Processing (NLP) project exploring how the Word2Vec (Skip-gram) algorithm learns semantic relationships, vector representations, and contextual similarity from a 52-sentence custom text corpus.

Overview

This repository contains the Jupyter Notebook (embedding_model.ipynb) and analysis for training a Word2Vec model using gensim. By examining word neighborhoods, pairwise cosine similarities, and out-of-vocabulary (OOV) behavior, this project demonstrates how dense word embeddings capture domain-specific topics—and where small-corpus models fall short.

Tech Stack & Prerequisites

• Language: Python 3.13 or lower
• Core Libraries: gensim, jupyter

Getting Started


Installation

1. Clone the repository:bash
git clone "https://github.com/Nokib064/Embedding-model.git"
cd "Embedding-model"

2. Install the required dependencies:bash
pip install gensim jupyter


Running the Notebook

Launch Jupyter Notebook to view and execute the code cells:

jupyter notebook embedding_model.ipynb
Use code with caution.

Summary of Tasks & Findings


1. Corpus Exploration

The 52-sentence training corpus spans 3 primary themes:
• Football / Sports: striker, keeper, coach, match, goal
• Education / School: teacher, principal, exam, students, classroom
• Telecom / Mobile Devices: data, airtime, phone, network, recharge

2. Model Configuration

Trained a Skip-gram (sg=1) Word2Vec model with fixed parameters for reproducibility:
• vector_size=50 | window=3 | min_count=1 | epochs=200 | seed=42 | workers=1
• Resulting Vocabulary Size: 179 unique tokens.

3. Evaluation Highlights

• Nearest Neighbors (topn=5): Querying "striker", "data", and "teacher" grouped words within their respective real-world contexts (e.g., "striker" paired closely with "shoot", "data" with "bundle" and "expires", and "teacher" with "exam" and "timetable").
• Pairwise Similarity: In-domain pairs (striker–keeper, teacher–principal, data–airtime) yielded higher cosine similarity scores than cross-domain pairs (striker–exam, teacher–airtime).
• Out-of-Vocabulary (OOV) Handling: Querying "wifi" raised a KeyError because Word2Vec builds a static vocabulary strictly from tokens seen during training and cannot infer vectors for unseen words.

4. Key Reflection

• What the model learned well: The model grouped words into their correct real-world contexts without any labels:
	    - Football: striker paired with shoot.
	    - Telecom: data paired with bundle, buy, and expires.
	    - School: teacher paired with exam, wrote, and timetable.
• What it struggled with:The model conflated words that appear next to each other with words that mean the same thing. For example, striker is close to told, when, and loudly purely because they sat in the same 3-word window.
• What is needed for real-world performance: Scaling up to a significantly larger and more diverse training dataset, alongside increasing min_count to filter out rare noise words and stopwords, would allow the model to generalize like a production embedding model.

Repository Structure

text
├── embedding_model.ipynb   # Main notebook with code, outputs, and analysis
|__ requirement.txt         # requirement and dependencies
└── README.md               # Project documentation
Use code with caution.
