# Bloom's Taxonomy Classification Engine

BloomLens classifies academic examination questions according to the **Anderson & Krathwohl Revised Bloom's Taxonomy (2001)**.

---

## The 6 Cognitive Levels

| Level | Name | Description | Common Action Verbs |
|---|---|---|---|
| **L1** | **Remember** | Retrieving relevant knowledge from memory | *Define, List, State, Name, Recall, Identify* |
| **L2** | **Understand** | Constructing meaning from instructional messages | *Explain, Describe, Summarize, Classify, Discuss* |
| **L3** | **Apply** | Carrying out or using a procedure in a given situation | *Calculate, Solve, Demonstrate, Implement, Apply* |
| **L4** | **Analyze** | Breaking material into constituent parts and determining relations | *Differentiate, Compare, Contrast, Analyze, Examine* |
| **L5** | **Evaluate** | Making judgments based on criteria and standards | *Justify, Critique, Evaluate, Assess, Defend* |
| **L6** | **Create** | Putting elements together to form a coherent whole or generate a new pattern | *Design, Develop, Construct, Formulate, Propose* |

---

## 5-Stage Classification Pipeline

1. **Rule-Based Action Verb Extraction**: Identifies the primary command verb in the question stem.
2. **Cognitive Operation Hierarchy**: Determines whether higher-order tasks supersede lower-order context (e.g. *"Design an algorithm and explain its complexity"* -> L6 Create).
3. **Semantic Similarity Matching**: Uses `SentenceTransformers` (`all-MiniLM-L6-v2`) against curated Bloom exemplar vectors.
4. **Weighted Ensemble Scoring**: Combines syntactic, structural, and semantic confidence weights.
5. **Google Gemini Fallback Verification**: If confidence is below the threshold (`0.80`), queries the Gemini model with prompt engineering for contextual resolution.
