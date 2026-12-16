THM - Advent of Cyber 2026 Day 6: hLLM Alone
Category: AI / LLM Fundamentals
Difficulty: Easy

Tools Used

* ELF (in-room chat agent)
* AIDE (in-room chat agent)

Steps

1. Read the explanation of next-token prediction: the model reads everything generated so far, picks the single most probable next token, appends it, and repeats until the output is complete.
2. Asked ELF for a short out-of-office message. It produced fluent, correctly structured prose — plausible output drawn from learned patterns, not from a lookup of facts.
3. Asked ELF how next-token prediction works. Its explanation ended with the phrase "one token at a time."
4. Noted the failure mode described alongside it: because the model predicts probable text rather than retrieving verified facts, it can produce confident, fluent content that is simply wrong — a hallucination.
5. Switched to AIDE and analysed the phishing email from the earlier days. It identified the lookalike sender domain and the unrelated link destination.
6. Used multi-stage prompting to research the harbour: a broad question first ("What is Wareville Harbour?"), then which services mattered most, then how to secure the weakest one. AIDE asked clarifying questions about the sensor model and console before giving concrete steps.

What I Learned

* Next-token prediction explains both fluency and unreliability: the same mechanism that writes convincing prose will happily invent a plausible-sounding fact.
* Hallucination is structural, not a bug awaiting a patch. Fluency is not evidence of accuracy.
* Narrowing prompts in stages produces better-grounded answers than one large request.
* AI output is assistive, not authoritative — sensitive data should not be pasted into a chat agent, and factual claims should be checked against primary sources.
