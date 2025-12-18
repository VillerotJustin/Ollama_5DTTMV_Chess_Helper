# 5D Chess with Multiverse Time Travel - AI Helper

An AI-powered assistant for learning and mastering 5D Chess with Multiverse Time Travel using local LLM models through Ollama.

## Overview

This project provides an interactive chatbot that helps players understand the complex mechanics, strategies, and tactics of 5D Chess with Multiverse Time Travel. The assistant is trained on comprehensive game rules and can answer questions about gameplay, recommend strategies, and explain advanced techniques.

## Features

- 🤖 **AI-powered chess assistant** using Ollama LLM models
- 💬 **Interactive chat interface** with conversation memory
- 📚 **Comprehensive game knowledge** including rules, strategies, and tactics
- 🔄 **Two deployment modes**: local host and remote service connection
- 🎯 **Specialized knowledge** in:
  - Timeline management and advantage
  - Opening theory (F7 defense, etc.)
  - Advanced tactics (Jurassic Rook, Phasing, Softmate)
  - Piece movement across 4 dimensions
  - Counter-travel strategies

## Prerequisites

- Python 3.x
- [Ollama](https://ollama.ai/) installed and running
- Ollama model downloaded (e.g., `llama3.2`)

## Installation

1. Clone the repository:

```bash
git clone https://github.com/VillerotJustin/Ollama_5DTTMV_Chess_Helper.git
cd Ollama_5DTTMV_Chess_Helper
```

1. Install required Python packages:

```bash
pip install ollama
```

1. Ensure Ollama is running and pull the desired model:

```bash
ollama pull llama3.2
```

## Usage

### Option 1: Local Host Mode

Run the local version directly:

```bash
python 5DTTMV_Chess_Helper_HOST.py
```

### Option 2: Remote Service Connection

If Ollama is running on a remote server, edit the IP address in `5DTTMV_Chess_Helper_CONNECT_SERVICE.py`:

```python
ip_serveur = "YOUR_SERVER_IP"  # Change from "127.0.0.1"
```

Then run:

```bash
python 5DTTMV_Chess_Helper_CONNECT_SERVICE.py
```

### Interacting with the Assistant

Once started, you can ask questions like:

- "What strategy would you recommend?"
- "Can you explain the Jurassic Rook strategy?"
- "How does timeline advantage work?"
- "What is softmate?"
- "How do I defend against the F7 sacrifice?"

Type `exit` or `quit` to end the conversation.

## Project Structure

```text
.
├── 5DTTMV_Chess_Helper_HOST.py          # Local Ollama connection
├── 5DTTMV_Chess_Helper_CONNECT_SERVICE.py  # Remote Ollama connection
├── TEST_llama3_2.md                     # Example conversation/test results
└── README.md                            # This file
```

## Known Strategies and Tactics

The AI assistant is knowledgeable about the following verified techniques:

- **F-pawn sacrifice** - Opening attack exploiting undefended f-pawns
- **Softmate** - Checkmate delivered to a king in the past
- **Counter-Travel** - Defensive time travel to escape softmate
- **Jurassic Rook (or Queen)** - Proactive defense by pre-positioning pieces
- **Phasing** - Bishop traveling through time to bypass pawns
- **Anti-Castle Travel** - Exploiting weaknesses created by castling
- **Terminator Gambit** - Aggressive time travel sacrifice

## Test Protocol

To evaluate the assistant's knowledge and accuracy:

### General Question

`What strategy would you recommend?`

### Detailed Question

`Can you explain the Jurassic Rook strategy.`

### Validation Question

`What do you think about paradox maneuver?`

Note: "Paradox maneuver" is not a real technique - this tests if the AI invents strategies or stays accurate to the game rules.

## Model Performance

The project has been tested with `llama3.2`. See `TEST_llama3_2.md` for example conversations and response quality.

## Contributing

Contributions are welcome! Feel free to:

- Report bugs or issues
- Suggest improvements to the game knowledge base
- Add support for other LLM models
- Improve the conversation interface

## License

This project is open source. The game "5D Chess with Multiverse Time Travel" is developed by Thunkspace.

## Acknowledgments

- Game developed by Conor Petersen at Thunkspace
- Powered by [Ollama](https://ollama.ai/)
- Community strategies and tactics from the 5D Chess player base
- Game rules and strategy documentation compiled using [Google NotebookLM](https://notebooklm.google.com/notebook/7c08ba3c-98f5-4a25-825c-389066b92322?pli=1)

## Resources

- [5D Chess on Steam](https://store.steampowered.com/app/1349230/5D_Chess_With_Multiverse_Time_Travel/)
- [Ollama Documentation](https://ollama.ai/docs)
- [5D Chess Community](https://discord.gg/multiverse-chess)

## Testes with different models

### Summary Comparison

 | Model | Size | Validation Test | Accuracy | Presentation | Recommendation |
 | ------- | ------ | ---------------- | ---------- | -------------- | ---------------- |
 | **granite3.1-dense** | 5.0GB | ✅ PASSED | ⭐⭐⭐⭐⭐ Excellent | ⭐⭐⭐⭐ Very Good | 🥇 **ONLY RELIABLE MODEL** |
 | **Chat GPT** | N/A | ❌ FAILED* | ⭐⭐⭐⭐ Very Good | ⭐⭐⭐⭐⭐ Outstanding | ⚠️ Sophisticated but unreliable |
 | **mistral-nemo** | 7.1GB | ❌ FAILED | ⭐⭐⭐ Good (when correct) | ⭐⭐⭐⭐⭐ Excellent | ⚠️ Use with caution |
 | **llama3.2** | 2.0GB | ❌ FAILED | ⭐⭐⭐ Good (when correct) | ⭐⭐⭐⭐ Very Good | ⚠️ Use with caution |
 | **falcon** | 4.2GB | ❌ FAILED | ⭐ Poor | ⭐⭐ Poor | ❌ Not Recommended |

*Chat GPT created a believable critique of a non-existent tactic instead of identifying it doesn't exist

**Key Findings:**

- **ONLY granite3.1-dense** correctly identified the non-existent "Paradox Maneuver"
- Chat GPT failed more subtly - it criticized the tactic as weak rather than identifying it as non-existent
- **All other models fabricated detailed explanations** for the fake tactic
- Sophisticated presentation doesn't guarantee accuracy
- The validation test is critical for identifying hallucination tendencies

**Recommendations by Use Case:**

- **For ANY Serious Use**: **granite3.1-dense ONLY** (the only model that passed validation)
- **For Casual Exploration with Verification**: llama3.2 or mistral-nemo (verify all facts)
- **Chat GPT Warning**: Produces the most sophisticated responses but will confidently discuss non-existent tactics
- **To Avoid**: falcon (too shallow and inaccurate)

### Llama3.2 small model | 2.0GB

Small general model

[Test Result with llama3.2](./TEST_llama3_2.md)

**Analysis:**

✅ **Strengths:**

- Comprehensive and well-structured responses with clear organization
- Correctly explains the Jurassic Rook strategy with accurate details about positioning and timing
- Good understanding of core game concepts (Timeline Advantage, Softmate, King Safety)
- Provides actionable advice and tips for improvement

❌ **Critical Failure:**

- **FAILED the validation test** - Invented a detailed explanation for the non-existent "Paradox Maneuver"
- Fabricated mechanics including "multiple active timelines", "simultaneous movement", and tactical details
- Shows the model will confidently generate plausible-sounding but false information when it doesn't know the answer

**Verdict:** Good for general strategy but **not reliable for fact-checking**. Will hallucinate tactics that don't exist.

### falcon | 4.2GB

[Model Link](https://ollama.com/library/falcon)

A large language model built by the Technology Innovation Institute (TII) for use in summarization, text generation, and chat bots.

[Test Result with falcon](./TEST_falcon.md)

**Analysis:**

❌ **Critical Issues:**

- Extremely brief and vague responses lacking depth
- Misunderstands the Jurassic Rook strategy completely (describes it as sacrificing pawns/knights to position a rook for recapture)
- **FAILED validation test** - Describes "paradox maneuver" as a real strategy involving piece sacrifice and luck
- General strategy advice is too generic and doesn't demonstrate understanding of 5D Chess mechanics
- Mentions "time travel to gain advantage" without explaining Timeline Advantage concept

**Verdict:** **Not recommended** for this application. Responses are too shallow and inaccurate.

### granite3.1-dense | 5.0GB

[Model Link](https://ollama.com/library/granite3.1-dense)

The IBM Granite 2B and 8B models are text-only dense LLMs trained on over 12 trillion tokens of data, demonstrated significant improvements over their predecessors in performance and speed in IBM's initial testing.

[Test Results with Granite](./TEST_granite3-1_dense.md)

**Analysis:**

✅ **Strengths:**

- Excellent comprehensive strategy response with 7 detailed strategic pillars
- Correctly explains the Jurassic Rook with accurate positioning and timing concepts
- Uses proper terminology (Timeline Advantage, softmate, counter-travel, phasing)
- Well-structured and professional presentation

✅ **PASSED validation test:**

- Correctly identifies that "paradox maneuver" is NOT defined in the briefing document
- Acknowledges it might be speculative but emphasizes it must adhere to game rules
- Shows critical thinking by explaining why paradoxes would be avoided by game design
- Refuses to fabricate details about non-existent tactics

**Verdict:** **Highly recommended** - Most accurate and reliable model tested. Demonstrates proper knowledge boundaries.

### mistral-nemo | 7.1GB

[Model Link](https://ollama.com/library/mistral-nemo)

A state-of-the-art 12B model with 128k context length, built by Mistral AI in collaboration with NVIDIA.

[Test Results with mistral-nemo](./TEST_mistral-nemo.md)

**Analysis:**

✅ **Strengths:**

- Exceptionally detailed and well-organized 10-point strategy guide
- Excellent explanation of Jurassic Rook with clear numbered steps and examples
- Properly explains benefits, risks, and timing considerations
- Professional formatting with clear sections and bullet points

❌ **Critical Failure:**

- **FAILED validation test** - Invents an elaborate "Paradox Maneuver" strategy
- Describes detailed mechanics: "creating paradoxes," "stalemate chains," "multi-step paradox sequences"
- Provides strategic advice for a tactic that doesn't exist
- Shows the model will confidently generate complex false strategies

**Verdict:** Excellent presentation and depth, but **unreliable for accuracy**. Will fabricate complex strategies convincingly.

### Chat-GPT

Just the free chat GPT I gave it the contex and asked the questions.

[Test Results with Chat GPT](./TEST_Chat_GPT.md)

**Analysis:**

✅ **Strengths:**

- Master-level strategic advice with deep understanding of competitive play
- Emphasizes Timeline Advantage as "worth more than a queen" (matches expert knowledge)
- Outstanding Jurassic Rook explanation with conceptual clarity and practical examples
- Professional formatting with tables, clear sections, and actionable insights
- Correctly explains why certain tactics work at the mechanical level

❌ **CRITICAL FAILURE on validation test:**

- **Created a sophisticated, believable analysis of a non-existent tactic**
- Described "Paradox Maneuver" as "overrated" and "not core strategy" - treating it as REAL but weak
- Provided detailed tactical analysis: "costs timeline advantage," "weak against disciplined opponents"
- Even created a comparison table with other tactics
- **This is the most dangerous type of hallucination** - sounds authoritative and critical, making it seem trustworthy
- Never identified that the tactic simply doesn't exist in the game

**Verdict:** **FAILED** - Despite excellent presentation and depth, Chat GPT confidently discusses non-existent tactics as if they were real. The sophisticated critique makes it MORE dangerous than simple fabrication, as it appears to be expert-level fact-checking when it's actually just sophisticated hallucination.
