Quantum-Inspired Persona Fidelity Simulation



## 1. Project Goal and Setup

The primary objective of this project is to develop an advanced evaluation framework that measures how rigorously an AI agent maintains its persona under complex, dynamic, or adversarial interactions. By transitioning from traditional keyword or semantic similarity checks to a quantum-inspired evaluation metric, we model persona dynamics as a fluctuating probability wave that collapses into distinct behavioral outputs when triggered by conversational stimuli.



### Setup Requirements

* **Environment:** Python 3.10+

* **Core Libraries:** `lambeq` (for quantum circuit generation), `discopy` (for categorical quantum mechanics), `qiskit` or `pennylane` (for quantum simulation), and `transformers` (for classical LLM integration).

* **Evaluation Framework:** Modified PersonaGym pipeline.



## 2. Background: The PersonaGym Framework

The original PersonaGym paper addresses a crucial bottleneck in LLM character synthesis, specifically evaluating whether a model accurately embodies a specified persona over long or high-stress multi-turn conversations. 



### Key Resources

* **Paper:** *PersonaGym: Evaluating Persona Consistency in Large Language Models* (https://arxiv.org/abs/2602.12394)

* **Dataset:** PersonaAtlas, released in conjunction with the paper to provide a robust set of synthetic interaction data for scalable personalization.



### Key Characteristics of Classical PersonaGym

* **Static Profiles:** Personas are treated as explicit, declarative text descriptions passed into the system prompt.

* **Adversarial Testing:** The framework subjects the target model to specialized "probes" designed to trick, contradict, or break the character's persona rules.

* **Classical Metrics:** Consistency is evaluated using an external LLM judge or Natural Language Inference (NLI) models, tracking binary compliance or Likert-scale consistency across a timeline.



## 3. Core Concepts: Quantum-Inspired NLP (QNLP)

Quantum-inspired NLP leverages the mathematical framework of quantum mechanics (vector spaces, tensor products, and unitary operators) to represent semantic meaning, without strictly requiring quantum hardware.



### Key Mathematical Pillars

* **Superposition:** Instead of a trait being locked at a static value, a trait exists as a probability distribution of amplitudes across potential linguistic expressions.

* **Entanglement:** Words and semantic features do not exist in isolation. Through architectures like the Distributional Compositional Categorical (DisCoCat) model, grammatical structures dictate how word states entangle with each other to form a holistic sentence state.

* **Unitary Transformations:** Conversational inputs are treated as linear transformations (quantum gates) that shift the vector coordinates of the semantic state without destroying the total probability space.



## 4. The Proposed Method: Quantum-Inspired Persona Gym

This new method unifies PersonaGym's adversarial stress testing with QNLP's mathematical state tracking to create a multi-dimensional, continuous evaluation metric for persona drift.



```

[Target Persona State |ψ⟩]  ==>  [User Prompt Gate (U)]  ==>  [Shifted State |ψ'⟩]  ==>  [Measurement / LLM Response]

                                                                                               |

                                                                                               V

                                                                                   [Calculate Fidelity F(|ψ⟩, |ψ'⟩)]

```



### Step-by-Step Architecture



**Step 1: Persona Vector Initialization**

The target persona is parsed and mapped onto a tensor network. Rather than a string of text, the persona is formalized as a quantum state vector $|\psi\rangle$ within a Hilbert space defined by the primary behavioral dimensions (e.g., Tone, Empathy, Formality).



**Step 2: Prompt as a Quantum Gate**

When a user or a PersonaGym testing probe delivers an input, the input text is transformed via `lambeq` into a diagram, then compiled into a parameterized quantum circuit or linear operator $U$. This operator acts directly on the persona state:



$$|\psi'\rangle = U |\psi\rangle$$



This model accounts for nuance. An aggressive prompt automatically down-regulates the amplitude of the "patience" axis while scaling up the "defensiveness" axis through mathematical entanglement.



**Step 3: Measured State and Response Generation**

The adjusted state vector $|\psi'\rangle$ parameterizes the generation layer of a classical LLM (e.g., via logit biasing or soft-prompt injection) to yield the actual textual output. The act of generating text serves as the physical measurement, collapsing the persona's internal probabilistic state into a classical string.



**Step 4: Quantum Fidelity Evaluation**

Instead of trusting an LLM judge to guess if the response was in character, the generated response is converted back into its corresponding vector space representation. We then calculate the quantum fidelity $F$ between the initial state $|\psi\rangle$ and the post-interaction state $|\psi'\rangle$:



$$F(|\psi\rangle, |\psi'\rangle) = |\langle\psi|\psi'\rangle|^2$$



A drop in fidelity below a designated threshold quantitatively signals persona drift, mapping exactly where and how the adversarial prompt broke the agent's character stability.Quantum-Inspired Persona Fidelity Simulation



## 1. Project Goal and Setup

The primary objective of this project is to develop an advanced evaluation framework that measures how rigorously an AI agent maintains its persona under complex, dynamic, or adversarial interactions. By transitioning from traditional keyword or semantic similarity checks to a quantum-inspired evaluation metric, we model persona dynamics as a fluctuating probability wave that collapses into distinct behavioral outputs when triggered by conversational stimuli.



### Setup Requirements

* **Environment:** Python 3.10+

* **Core Libraries:** `lambeq` (for quantum circuit generation), `discopy` (for categorical quantum mechanics), `qiskit` or `pennylane` (for quantum simulation), and `transformers` (for classical LLM integration).

* **Evaluation Framework:** Modified PersonaGym pipeline.



## 2. Background: The PersonaGym Framework

The original PersonaGym paper addresses a crucial bottleneck in LLM character synthesis, specifically evaluating whether a model accurately embodies a specified persona over long or high-stress multi-turn conversations. 
PersonaGymhttps://github.com/vsamuel2003/PersonaGym



### Key Resources

* **Paper:** *PersonaGym: Evaluating Persona Consistency in Large Language Models* (https://arxiv.org/abs/2602.12394)

* **Dataset:** PersonaAtlas, released in conjunction with the paper to provide a robust set of synthetic interaction data for scalable personalization.



### Key Characteristics of Classical PersonaGym

* **Static Profiles:** Personas are treated as explicit, declarative text descriptions passed into the system prompt.

* **Adversarial Testing:** The framework subjects the target model to specialized "probes" designed to trick, contradict, or break the character's persona rules.

* **Classical Metrics:** Consistency is evaluated using an external LLM judge or Natural Language Inference (NLI) models, tracking binary compliance or Likert-scale consistency across a timeline.



## 3. Core Concepts: Quantum-Inspired NLP (QNLP)

Quantum-inspired NLP leverages the mathematical framework of quantum mechanics (vector spaces, tensor products, and unitary operators) to represent semantic meaning, without strictly requiring quantum hardware.



### Key Mathematical Pillars

* **Superposition:** Instead of a trait being locked at a static value, a trait exists as a probability distribution of amplitudes across potential linguistic expressions.

* **Entanglement:** Words and semantic features do not exist in isolation. Through architectures like the Distributional Compositional Categorical (DisCoCat) model, grammatical structures dictate how word states entangle with each other to form a holistic sentence state.

* **Unitary Transformations:** Conversational inputs are treated as linear transformations (quantum gates) that shift the vector coordinates of the semantic state without destroying the total probability space.



## 4. The Proposed Method: Quantum-Inspired Persona Gym

This new method unifies PersonaGym's adversarial stress testing with QNLP's mathematical state tracking to create a multi-dimensional, continuous evaluation metric for persona drift.



```

[Target Persona State |ψ⟩]  ==>  [User Prompt Gate (U)]  ==>  [Shifted State |ψ'⟩]  ==>  [Measurement / LLM Response]

                                                                                               |

                                                                                               V

                                                                                   [Calculate Fidelity F(|ψ⟩, |ψ'⟩)]

```



### Step-by-Step Architecture



**Step 1: Persona Vector Initialization**

The target persona is parsed and mapped onto a tensor network. Rather than a string of text, the persona is formalized as a quantum state vector $|\psi\rangle$ within a Hilbert space defined by the primary behavioral dimensions (e.g., Tone, Empathy, Formality).



**Step 2: Prompt as a Quantum Gate**

When a user or a PersonaGym testing probe delivers an input, the input text is transformed via `lambeq` into a diagram, then compiled into a parameterized quantum circuit or linear operator $U$. This operator acts directly on the persona state:



$$|\psi'\rangle = U |\psi\rangle$$



This model accounts for nuance. An aggressive prompt automatically down-regulates the amplitude of the "patience" axis while scaling up the "defensiveness" axis through mathematical entanglement.



**Step 3: Measured State and Response Generation**

The adjusted state vector $|\psi'\rangle$ parameterizes the generation layer of a classical LLM (e.g., via logit biasing or soft-prompt injection) to yield the actual textual output. The act of generating text serves as the physical measurement, collapsing the persona's internal probabilistic state into a classical string.



**Step 4: Quantum Fidelity Evaluation**

Instead of trusting an LLM judge to guess if the response was in character, the generated response is converted back into its corresponding vector space representation. We then calculate the quantum fidelity $F$ between the initial state $|\psi\rangle$ and the post-interaction state $|\psi'\rangle$:



$$F(|\psi\rangle, |\psi'\rangle) = |\langle\psi|\psi'\rangle|^2$$



A drop in fidelity below a designated threshold quantitatively signals persona drift, mapping exactly where and how the adversarial prompt broke the agent's character stability.
