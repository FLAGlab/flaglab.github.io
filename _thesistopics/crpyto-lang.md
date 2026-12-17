---
title: Evaluation of post-quantum cryptography languages
period: 2025 
level: undergrad
area: pil
abstract: There are several frameworks and languages to implement post-quantum cryptography algorithms. The purpose of this work is to evaluate their usability.
people: Nicolas Cardozo, Camilo Escobar
file: crypto-lang
layout: default
---

### Context

Post-quantum cryptography has become more important than ever with the arrival of quantum computers. Quantum attacks based on Shor's algorithms are no longer a threat but a reality. As a consequence the importance of developing post-quantum cryptography algorithms will become standard practice.

However, the implementation of post-quantum cryptography algorithms is still in its infancy (even though the tooling for it has existed for a while). And there is no standard on the quality or easy of its use.

### Project proposal

The objective of this thesis is to create a platform to evaluate the tools and languages to implement post-quantum cryptography algorithms. The platform should enable the empirical evaluation of the different tools such as Magma [1] and SageMath [2].

### Implementation plan

- Implement a web platform to evaluate different post-quantum platforms
- Design a usability questionnaire for each of the platforms
- Design the backend to collect all data by participants
- Design a data-analysis framework (a.k.a, due some data science) to extract statistical information from responses

### Background and Literature

[1] Magma - https://magma.maths.usyd.edu.au/magma/overview/2/16/21/
[2] SageMath - https://www.sagemath.org

### Contact

- n.cardozo
- ca.escobar2434
