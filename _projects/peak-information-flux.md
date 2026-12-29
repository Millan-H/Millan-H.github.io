---
layout: page
title: Peak Information Flux
description: A new measure of how hard a sentence is to process, published in Findings of EMNLP 2026
importance: 1
---

_January 2026 – present_

## The question

Some sentences trip readers up partway through. A classic example is:

> The horse raced past the barn fell.

Most people read "raced" as the main verb, reach "fell", and have to go back and reinterpret the sentence. These are called garden path sentences, and they are useful for studying how people understand language in real time.

A common way to predict reading difficulty is **surprisal**, or how unexpected each word is. It predicts reading difficulty well in many settings, but it doesn't fully capture how readers revise an interpretation over time.

## The idea

This work builds on a resource-rational framework of language comprehension from Li and Futrell (2024). We treat reading as continuously updating your beliefs about a sentence, with a limit on how much information you can process at once.

What we add is a focus on how that updating unfolds over time. **Peak information flux** is the fastest rate at which those beliefs change. The faster they have to change, the harder that point in the sentence should be.

## What we found

We tested the measure on self-paced reading and eye-tracking data from the Syntactic Ambiguity Processing and Natural Stories datasets.

- It predicts reading behavior across several different measures.
- It complements surprisal, with advantages on some of the later reading measures linked to reinterpretation and recovery. Surprisal does better on some of the earlier ones.
- In garden path sentences, the change in beliefs is delayed and asymmetric, which fits the idea that readers revise their interpretation over time.
- Both measures still underestimate how much garden path sentences slow people down.

I presented our poster at EMNLP 2026 in Budapest. Follow-up work is in progress to better capture the size of the garden path effect.

**Paper:** [Peak Information Flux: A Resource Rational Measure of Language Processing Difficulty](https://aclanthology.org/2026.findings-emnlp.1662/)
