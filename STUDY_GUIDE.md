# Study Guide for STATS 203: Large Sample Theory

## Recommended Study Sequence

### Week 1-2: Foundation (Lectures 1-5)

**Goal:** Master mathematical and probability prerequisites

- **Lecture 1:** Review mathematical background (sequences, limits, continuity)
- **Lectures 2-3:** Study basic probability concepts (RVs, distributions, expectations)
- **Lectures 4-5:** Understand different modes of convergence
  - Convergence in probability
  - Convergence in distribution
  - Almost sure convergence
  - Relationships between convergence types

**Key Concepts to Master:**

- [ ] Modes of convergence
- [ ] Slutsky's theorems
- [ ] Continuous mapping theorem
- [ ] Probability order relations (op, Op)

---

### Week 3-4: Limit Theorems (Lectures 6-10)

**Goal:** Understand foundational limit theorems

- **Lectures 6-7:** Law of Large Numbers (weak and strong)
- **Lecture 8:** Lindeberg-Feller CLT and its conditions
- **Lecture 9:** Extensions to dependent sequences
- **Lecture 10:** Multivariate and other extensions of CLT

**Key Concepts to Master:**

- [ ] Weak LLN vs Strong LLN
- [ ] Classical CLT assumptions
- [ ] Lindeberg condition
- [ ] Lyapunov condition
- [ ] m-dependent sequences

**Practice Problems:** Apply CLT to sample means, understand when conditions hold

---

### Week 5-6: Statistical Applications (Lectures 11-15)

**Goal:** Apply asymptotic theory to statistical problems

- **Lecture 11:** Delta method and its applications
- **Lecture 12:** Sample correlation, order statistics basics
- **Lectures 13-14:** Theory of sample quantiles
- **Lecture 15:** Introduction to U-statistics

**Key Concepts to Master:**

- [ ] Delta method (univariate and multivariate)
- [ ] Asymptotic distribution of sample correlation
- [ ] Order statistics distribution theory
- [ ] Sample quantiles and their asymptotic normality

**Applications:** Sample variance, sample covariance, quantiles, percentiles

---

### Week 7-8: Advanced Topics (Lectures 16-20)

**Goal:** Master U-statistics and bootstrap

- **Lectures 16-17:** U-statistics theory and asymptotics
- **Lecture 18:** Transition to bootstrap methods
- **Lectures 19-20:** Bootstrap theory, consistency, applications

**Key Concepts to Master:**

- [ ] U-statistics definition and examples
- [ ] Hoeffding decomposition
- [ ] Asymptotic normality of U-statistics
- [ ] Bootstrap principle
- [ ] Bootstrap consistency conditions
- [ ] Applications: confidence intervals, hypothesis testing

---

## Core Theorems to Know Cold

### 1. **Slutsky's Theorem**

If Xₙ →ᵈ X and Yₙ →ᵖ c (constant), then:

- Xₙ + Yₙ →ᵈ X + c
- XₙYₙ →ᵈ cX
- Xₙ/Yₙ →ᵈ X/c (if c ≠ 0)

### 2. **Continuous Mapping Theorem**

If Xₙ →ᵈ X and g is continuous, then g(Xₙ) →ᵈ g(X)

### 3. **Classical Central Limit Theorem**

If X₁, X₂, ... are iid with E[X] = μ and Var(X) = σ² < ∞, then:
√n(X̄ₙ - μ) →ᵈ N(0, σ²)

### 4. **Delta Method**

If √n(Tₙ - θ) →ᵈ N(0, σ²) and g is differentiable at θ with g'(θ) ≠ 0, then:
√n(g(Tₙ) - g(θ)) →ᵈ N(0, [g'(θ)]²σ²)

### 5. **U-Statistics Asymptotic Normality**

Under regularity conditions, U-statistics are asymptotically normal with variance given by Hoeffding's decomposition

### 6. **Bootstrap Consistency**

Under appropriate conditions, bootstrap distribution approximates sampling distribution

---

## Study Tips

### 1. **Proof Techniques**

- Master epsilon-delta arguments for convergence
- Understand characteristic function methods
- Practice Taylor expansions for delta method
- Learn truncation arguments for LLN/CLT

### 2. **Build Intuition**

- Simulate examples in R/Python
- Visualize convergence in distribution
- Compare finite sample vs asymptotic behavior
- Understand when theorems fail

### 3. **Problem-Solving Strategy**

1. Identify the type of convergence needed
2. Check conditions (independence, moments, etc.)
3. Apply appropriate theorem
4. Verify regularity conditions
5. Derive asymptotic distribution

### 4. **Common Pitfalls**

- Confusing modes of convergence
- Forgetting to check moment conditions
- Misapplying delta method (need g'(θ) ≠ 0)
- Assuming independence when data is dependent
- Forgetting √n scaling in CLT

---

## Recommended Exercises

### After Lectures 1-5

- Prove relationships between convergence modes
- Practice with probability order notation
- Work through Slutsky theorem applications

### After Lectures 6-10

- Verify CLT conditions for various distributions
- Apply Lindeberg-Feller to triangular arrays
- Work with m-dependent sequences

### After Lectures 11-15

- Derive asymptotic distributions using delta method
- Calculate asymptotic variance of sample correlation
- Find limiting distributions of order statistics

### After Lectures 16-20

- Compute Hoeffding decomposition for U-statistics
- Implement bootstrap for confidence intervals
- Compare bootstrap vs asymptotic normal intervals

---

## Video Resources

Watch lecture videos alongside reading notes:

- **Fall 2020 Playlist:** Complete course by Prof. Li
- **Spring 2025 Playlist:** Most recent version

## Supplementary Textbooks

Consider these classic references:

1. **Van der Vaart** - "Asymptotic Statistics"
2. **Lehmann & Romano** - "Testing Statistical Hypotheses"
3. **Ferguson** - "A Course in Large Sample Theory"
4. **Serfling** - "Approximation Theorems of Mathematical Statistics"

---

## Progress Tracker

Mark your progress through the course:

**Foundation:**

- [ ] Lecture 1 completed
- [ ] Lecture 2 completed
- [ ] Lecture 3 completed
- [ ] Lecture 4 completed
- [ ] Lecture 5 completed

**Limit Theorems:**

- [ ] Lecture 6 completed
- [ ] Lecture 7 completed
- [ ] Lecture 8 completed
- [ ] Lecture 9 completed
- [ ] Lecture 10 completed

**Statistical Applications:**

- [ ] Lecture 11 completed
- [ ] Lecture 12 completed
- [ ] Lecture 13 completed
- [ ] Lecture 14 completed
- [ ] Lecture 15 completed

**Advanced Topics:**

- [ ] Lecture 16 completed
- [ ] Lecture 17 completed
- [ ] Lecture 18 completed
- [ ] Lecture 19 completed
- [ ] Lecture 20 completed

---

*Good luck with your studies! Asymptotic theory is foundational for modern statistics.*
