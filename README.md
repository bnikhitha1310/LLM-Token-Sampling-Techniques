# LLM Token Sampling Techniques

## Project Overview

This project demonstrates different token sampling techniques used in Large Language Models (LLMs) for text generation.

The implementation shows how AI models select the next token using different strategies.

## Techniques Implemented

### 1. Greedy Sampling
- Selects the token with the highest probability.
- Produces the most predictable output.

### 2. Temperature Sampling
- Controls randomness during token selection.
- Lower temperature gives focused outputs.
- Higher temperature gives more diverse outputs.

### 3. Top-K Sampling
- Selects tokens from the top K highest probability choices.
- Reduces unlikely token selection.

### 4. Top-P Sampling (Nucleus Sampling)
- Selects tokens based on cumulative probability.
- Balances creativity and accuracy.

## Technologies Used

- Python
- NumPy

## How to Run

Install dependencies:

```bash
pip install -r requirements.txt

##Run:
python app.py
