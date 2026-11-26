# Implementing the Gröbner Basis Algorithm to Solve the Boolean Satisfiability Problem

## Overview

This project explores an algebraic approach to the Boolean Satisfiability Problem (SAT) using the Gröbner Basis Algorithm.

SAT is a fundamental NP-complete problem in theoretical computer science. The project investigates how polynomial algebra can be used to identify contradictions in Boolean constraint systems and establish proofs of unsatisfiability.

The implementation is based on the research paper:

**Using the Gröbner Basis Algorithm to Find Proofs of Unsatisfiability**

Authors: Matthew Clegg, Jeffrey Edmonds and Russell Impagliazzo.

## Objectives

- Explore algebraic methods for solving Boolean satisfiability problems.
- Study Gröbner basis construction and polynomial reduction.
- Implement a proof-search algorithm using MATLAB.
- Investigate the identification of polynomial contradictions.

## Mathematical Background

The Boolean Satisfiability Problem asks whether there exists an assignment of Boolean values (0 or 1) to variables such that a given logical formula evaluates to TRUE.

The algebraic approach represents Boolean constraints as polynomial equations.

A key property used in this approach is that if the polynomial 1 belongs to the generated Gröbner basis, the polynomial system is inconsistent, establishing unsatisfiability.

## Implementation

The project was implemented in MATLAB using symbolic computation.

Major components include:

1. **Random Polynomial Generation**
   - Generation of symbolic polynomials.
   - Random selection of variables and coefficients.
   - Construction of an initial polynomial set.

2. **Leading Term Computation**
   - Identification of leading terms in polynomial expressions.
   - Symbolic manipulation of polynomial components.

3. **Polynomial Reduction**
   - Comparison of leading terms.
   - Reduction of polynomials using existing basis elements.
   - Elimination of matching leading terms.

4. **Basis Construction**
   - Iterative processing of polynomial sets.
   - Maintenance of working and accumulated basis collections.
   - Generation of polynomial multiples for further reduction.

5. **Degree Checking**
   - Implementation of degree-based filtering.
   - Control over polynomial expansion during proof search.

## Technologies Used

- MATLAB
- MATLAB Symbolic Math Toolbox
- Polynomial Algebra
- Gröbner Basis Theory
- Boolean Algebra
- Algorithm Design

## Project Details

- **Institution:** Mahindra University, École Centrale School of Engineering
- **Course:** PR 3201 – Project Type Course
- **Supervisor:** Professor Sasank Mouli
- **Date:** May 2024

## Research Reference

Clegg, M., Edmonds, J., and Impagliazzo, R.

*Using the Gröbner Basis Algorithm to Find Proofs of Unsatisfiability.*

## Learning Outcomes

- Understanding algebraic approaches to computational complexity.
- Applying symbolic computation to polynomial systems.
- Translating mathematical algorithms into computational implementations.
- Exploring the relationship between Boolean logic and polynomial algebra.
