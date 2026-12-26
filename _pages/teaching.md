---
layout: page
permalink: /teaching/
title: teaching
description: Lectures and courses at the University of Tübingen and Martin Luther University Halle-Wittenberg.
nav: true
nav_order: 6
---

Teaching has been part of my work since my studies. Today I regularly give lectures at the [University of Tübingen](https://uni-tuebingen.de/) and [Martin Luther University Halle-Wittenberg](https://www.uni-halle.de/), on topics ranging from mathematical problem solving to cryptography and software obfuscation.

## Current

### Problem Solving Strategies

_University of Tübingen · Winter semester 2026/27 · Lecture with exercise classes_

An introduction to the art of mathematical problem solving. Working through problems of the kind posed in mathematical competitions, students build a broad repertoire of proof techniques, principles and heuristics and learn to apply them on their own. The course is designed as a workshop: part of the time is devoted to solving, discussing and presenting problems. The lecture notes were written together with Clemens Hlauschek.

**Topics:** Pólya’s problem-solving scheme, proof techniques (direct proof, contradiction, contraposition, induction), sets and mappings, elementary combinatorics and counting, the pigeonhole principle, invariance and monovariance, the extremal principle, colouring proofs, graph theory (including Sperner’s lemma, Brouwer’s fixed point theorem and matchings), games and winning strategies (Hex, Nim, Tic-Tac-Toe), advanced integration techniques, basics of number theory

You can find the course page [here](https://www.math.uni-tuebingen.de/de/forschung/kombinatorische-algebraische-geometrie/lehre/wise-26-27/problem-solving-strategies). The exercise sheets of the lecture are as follows:

| Sheet | Topic |
| --- | --- |
| [Sheet 1]({{ '/assets/pdf/sheet-1.pdf' | relative_url }}) | Colouring arguments, invariants and Battleship strategies |
| [Sheet 2]({{ '/assets/pdf/sheet-2.pdf' | relative_url }}) | Combinatorial proofs: bijections, partitions and counting surjections |
| [Sheet 3]({{ '/assets/pdf/sheet-3.pdf' | relative_url }}) | Lattice paths and mathematical induction |
| [Sheet 4]({{ '/assets/pdf/sheet-4.pdf' | relative_url }}) | The pigeonhole principle |
| [Sheet 5]({{ '/assets/pdf/sheet-5.pdf' | relative_url }}) | Invariants and monovariants |
| [Sheet 6]({{ '/assets/pdf/sheet-6.pdf' | relative_url }}) | Inequalities: AM-GM, Bernoulli, rearrangement and Chebyshev |
| [Sheet 7]({{ '/assets/pdf/sheet-7.pdf' | relative_url }}) | Graph theory: degrees, Euler trails, trees and adjacency matrices |
| [Sheet 8]({{ '/assets/pdf/sheet-8.pdf' | relative_url }}) | Sperner's lemma, Brouwer's fixed point theorem and envy-free cake cutting |
| [Sheet 9]({{ '/assets/pdf/sheet-9.pdf' | relative_url }}) | Applications of Brouwer's fixed point theorem: Perron's theorem, vector fields and the no-retraction theorem |
{: .table .table-sm .sheet-table}

<style>
  .sheet-table th:first-child,
  .sheet-table td:first-child {
    width: 6rem;
    white-space: nowrap;
  }
  .sheet-table th,
  .sheet-table td {
    padding: 0.2rem 0.5rem;
    line-height: 1.35;
  }
</style>

## Past courses

### Software Obfuscation and Deobfuscation with Mixed Boolean-Arithmetic Expressions

_University of Tübingen · Summer semester 2026 · Lecture with exercise classes_

Mixed Boolean-arithmetic (MBA) expressions combine Boolean and arithmetic operations and play a central role in protecting software against reverse engineering, as well as in breaking such protections. This course gives a rigorous, self-contained mathematical introduction to MBA expressions and their use in obfuscation and deobfuscation, with full proofs and carefully chosen examples that highlight both the strengths and the limitations of current techniques. Feel free to play around with the [online tool](https://github.com/plzin/mba) of Justus Polzin. Some more information may be found [here](https://plzin.github.io/posts/mba).

**Topics:** algebra and number theory (divisibility, Euclid’s algorithm, rings, quotient rings, computation in $$\mathbb{Z}/n\mathbb{Z}$$), permutation polynomials, linear algebra over rings (modules, determinants, Hermite normal form), Boolean algebras and Boolean functions, linear and polynomial MBA expressions, MBA-based obfuscation (permutation polynomials, rewrite rules, complexity metrics, existing tools), and MBA-based deobfuscation (simplification rules, program synthesis, comparison of tools).

The exercise sheets of the lecture are as follows:

| Sheet | Topic |
| --- | --- |
| [Sheet 1]({{ '/assets/pdf/obf-homework-1.pdf' | relative_url }}) | Ideals and primes |
| [Sheet 2]({{ '/assets/pdf/obf-homework-2.pdf' | relative_url }}) | Fibonacci numbers, floor function and bit-length |
| [Sheet 3]({{ '/assets/pdf/obf-homework-3.pdf' | relative_url }}) | Gcd, ideals and commutative rings |
| [Sheet 4]({{ '/assets/pdf/obf-homework-4.pdf' | relative_url }}) | Quotient ring and repeated-squaring algorithm |
| [Sheet 5]({{ '/assets/pdf/obf-homework-5.pdf' | relative_url }}) | Newton–Raphson inversion method, ring isomorphism and bit number operations |
| [Sheet 6]({{ '/assets/pdf/obf-homework-6.pdf' | relative_url }}) | Boolean algebras and Boolean functions |
| [Sheet 7]({{ '/assets/pdf/obf-homework-7.pdf' | relative_url }}) | Bit-wise functions, linear MBAs and deobfuscation of MBAs |
| [Sheet 8]({{ '/assets/pdf/obf-homework-8.pdf' | relative_url }}) | Complexity metrics and permutation polynomials |
| [Sheet 9]({{ '/assets/pdf/obf-homework-9.pdf' | relative_url }}) | SiMBA deobfuscation tool and MBA-Solver |
{: .table .table-sm .sheet-table}

### Mathematical Foundations of Cryptography

_University of Tübingen · Winter semester 2025/26 · Lecture with exercise classes_

An introduction to the mathematics behind modern cryptography, from historical ciphers to the public-key methods used today, together with the necessary algebra and computational number theory.

**Topics:** division with remainder, primes, greatest common divisors and the extended Euclidean algorithm, congruences and the Chinese remainder theorem, groups, cyclic groups and Euler’s totient function, classical ciphers and their cryptanalysis (Caesar, substitution and Vigenère ciphers, Kasiski and Friedman tests), the Diffie–Hellman key exchange and man-in-the-middle attacks, fast exponentiation, the discrete logarithm problem (baby-step giant-step, Pollard’s ρ method), RSA including attacks and parameter choices following the recommendations of the German Federal Office for Information Security (BSI), and digital signatures.

### Mathematical Foundations of Cryptography

_Martin Luther University Halle-Wittenberg · 2025 · Lecture with exercise classes_

A course on the mathematical foundations of cryptography, covering number theory and algebra, classical encryption methods, the Diffie–Hellman key exchange, discrete logarithms and the RSA cryptosystem.

### Nonlinear Analysis: Fixed Point and Variational Methods

_Martin Luther University Halle-Wittenberg · Summer semester 2024 · Lecture with exercise classes_

A course closely related to my doctoral research. It shows how many problems in analysis, such as nonlinear equations, initial and boundary value problems, equilibrium problems and obstacle problems, can be reformulated as fixed point problems or variational inequalities, and develops the tools to solve them.

**Topics:** the fixed point theorems of Banach, Brouwer and Schauder, the Leray–Schauder principle, compact operators, projections and best approximation in Hilbert spaces, variational inequalities in $$\mathbb{R}^d$$ and in Hilbert spaces, the Lax–Milgram theorem, the theorem of Lions and Stampacchia, Minty’s lemma, and regularization methods.

The exercise sheets of the lecture are as follows:

| Sheet | Topic |
| --- | --- |
| [Sheet 1]({{ '/assets/pdf/nonlinear-analysis-homework-1.pdf' | relative_url }}) | Banach's fixed point theorem |
| [Sheet 2]({{ '/assets/pdf/nonlinear-analysis-homework-2.pdf' | relative_url }}) | Semilinear boundary value problems |
| [Sheet 3]({{ '/assets/pdf/nonlinear-analysis-homework-3.pdf' | relative_url }}) | Fixed point sequences, intersecting curves |
| [Sheet 4]({{ '/assets/pdf/nonlinear-analysis-homework-4.pdf' | relative_url }}) | Brouwer's fixed point theorem |
| [Sheet 5]({{ '/assets/pdf/nonlinear-analysis-homework-5.pdf' | relative_url }}) | Compact operators, periodic solutions |
| [Sheet 6]({{ '/assets/pdf/nonlinear-analysis-homework-6.pdf' | relative_url }}) | Schauder's fixed point theorem |
| [Sheet 7]({{ '/assets/pdf/nonlinear-analysis-homework-7.pdf' | relative_url }}) | Initial value problems, integral operators |
| [Sheet 8]({{ '/assets/pdf/nonlinear-analysis-homework-8.pdf' | relative_url }}) | Leray-Schauder, best approximation |
| [Sheet 9]({{ '/assets/pdf/nonlinear-analysis-homework-9.pdf' | relative_url }}) | Variational inequalities |
| [Sheet 10]({{ '/assets/pdf/nonlinear-analysis-homework-10.pdf' | relative_url }}) | Quasi-variational inequalities, operator sums |
{: .table .table-sm .sheet-table}

## Earlier teaching

During my doctorate at Martin Luther University Halle-Wittenberg (2016–2019), I taught exercise classes, tutorials and lectures, and co-organized a mathematics correspondence program in which students in grades 10 and 11 worked on challenging problems from many areas of mathematics.
