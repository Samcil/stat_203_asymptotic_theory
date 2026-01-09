# Quick Reference Sheet - Large Sample Theory

## Modes of Convergence

| Type | Notation | Definition |
|------|----------|-----------|
| **Almost Sure** | Xₙ →ᵃ·ˢ· X | P(lim Xₙ = X) = 1 |
| **In Probability** | Xₙ →ᵖ X | lim P(\|Xₙ - X\| > ε) = 0, ∀ε > 0 |
| **In Distribution** | Xₙ →ᵈ X | lim Fₙ(x) = F(x) at continuity points |
| **In rth Mean** | Xₙ →ᴸʳ X | lim E[\|Xₙ - X\|ʳ] = 0 |

**Relationships:** a.s. ⟹ in probability ⟹ in distribution  
**Also:** Lʳ convergence ⟹ in probability

---

## Probability Order Notation

| Notation | Meaning | Equivalent To |
|----------|---------|---------------|
| Xₙ = oₚ(1) | Xₙ →ᵖ 0 | Converges to 0 in probability |
| Xₙ = Oₚ(1) | Xₙ bounded in prob | P(\|Xₙ\| > M) → 0 for some M |
| Xₙ = oₚ(aₙ) | Xₙ/aₙ →ᵖ 0 | Negligible relative to aₙ |
| Xₙ = Oₚ(aₙ) | Xₙ/aₙ = Oₚ(1) | Same order as aₙ |

---

## Key Theorems Cheat Sheet

### Slutsky's Theorem

```
Xₙ →ᵈ X, Yₙ →ᵖ c  ⟹  
• Xₙ + Yₙ →ᵈ X + c
• XₙYₙ →ᵈ cX  
• Xₙ/Yₙ →ᵈ X/c (c ≠ 0)
```

### Continuous Mapping Theorem

```
Xₙ →ᵈ X, g continuous  ⟹  g(Xₙ) →ᵈ g(X)
```

### Weak Law of Large Numbers (WLLN)

```
X₁, X₂, ... iid, E[X] = μ, Var(X) < ∞  
⟹  X̄ₙ →ᵖ μ
```

### Strong Law of Large Numbers (SLLN)

```
X₁, X₂, ... iid, E[|X|] < ∞  
⟹  X̄ₙ →ᵃ·ˢ· μ
```

### Central Limit Theorem (CLT)

```
X₁, X₂, ... iid, E[X] = μ, 0 < Var(X) = σ² < ∞  
⟹  √n(X̄ₙ - μ) →ᵈ N(0, σ²)

Equivalently: (X̄ₙ - μ)/(σ/√n) →ᵈ N(0, 1)
```

### Lindeberg-Feller CLT

For triangular arrays {Xₙᵢ}, if Lindeberg condition holds:

```
lim_{n→∞} Σᵢ E[(Xₙᵢ - μₙᵢ)² 1{|Xₙᵢ-μₙᵢ|>ε}] / Σᵢ σ²ₙᵢ = 0, ∀ε > 0
⟹ Σᵢ(Xₙᵢ - μₙᵢ) / √(Σᵢ σ²ₙᵢ) →ᵈ N(0, 1)
```

### Delta Method (Univariate)

```
√n(Tₙ - θ) →ᵈ N(0, σ²), g differentiable at θ, g'(θ) ≠ 0
⟹  √n(g(Tₙ) - g(θ)) →ᵈ N(0, [g'(θ)]²σ²)
```

### Delta Method (Multivariate)

```
√n(Tₙ - θ) →ᵈ N(0, Σ), g: ℝᵏ → ℝᵐ differentiable at θ
⟹  √n(g(Tₙ) - g(θ)) →ᵈ N(0, ∇g(θ)ᵀ Σ ∇g(θ))
```

---

## Common Applications

### Sample Variance

```
S² = 1/(n-1) Σ(Xᵢ - X̄)²
√n(S² - σ²) →ᵈ N(0, μ₄ - σ⁴)
where μ₄ = E[(X - μ)⁴]
```

### Sample Correlation

```
For (X,Y) ~ Bivariate Normal with correlation ρ:
√n(r - ρ) →ᵈ N(0, (1-ρ²)²)
where r is sample correlation
```

### Sample Quantiles

```
For quantile qₚ = F⁻¹(p):
√n(q̂ₚ - qₚ) →ᵈ N(0, p(1-p)/[f(qₚ)]²)
where f is density at qₚ
```

### Order Statistics

```
For k-th order statistic X₍ₖ₎:
Asymptotic distribution depends on ratio k/n:
• If k/n → p ∈ (0,1): X₍ₖ₎ ≈ qₚ
• If k fixed: X₍ₖ₎ → min support
• If n-k fixed: X₍ₖ₎ → max support
```

---

## U-Statistics

### Definition

```
Uₙ = (n choose m)⁻¹ Σ h(Xᵢ₁, ..., Xᵢₘ)
```

### Examples

- Sample mean: h(x) = x (m=1)
- Sample variance: h(x,y) = (x-y)²/2 (m=2)
- Kendall's tau (m=2)
- Gini index (m=2)

### Asymptotic Normality

```
Under regularity conditions:
√n(Uₙ - θ) →ᵈ N(0, m²ζ₁)

where ζ₁ = Var[E[h(X₁,...,Xₘ) | X₁]]
```

---

## Bootstrap

### Bootstrap Principle

```
Fₙ* is to Fₙ  as  Fₙ is to F
(Bootstrap world) ↔ (Real world)
```

### Consistency Condition

Bootstrap is consistent if:

```
sup_x |P*(T* ≤ x) - P(T ≤ x)| →ᵖ 0
```

### Common Applications

1. **Confidence Intervals:** Percentile, basic, studentized
2. **Hypothesis Testing:** Bootstrap p-values
3. **Standard Errors:** Bootstrap SE estimates
4. **Bias Correction:** Bootstrap bias estimates

---

## Useful Inequalities

### Markov's Inequality

```
P(|X| ≥ t) ≤ E[|X|ᵏ] / tᵏ, for k > 0, t > 0
```

### Chebyshev's Inequality

```
P(|X - μ| ≥ t) ≤ σ² / t²
```

### Jensen's Inequality

```
g convex ⟹ E[g(X)] ≥ g(E[X])
```

### Cauchy-Schwarz

```
|E[XY]| ≤ √(E[X²]E[Y²])
```

---

## Checklist for Applying CLT

Before applying CLT, verify:

- [ ] Independence (or appropriate dependence structure)
- [ ] Identical distribution (or negligible asymptotic variance)
- [ ] E[X] exists and is finite
- [ ] Var(X) exists, is positive and finite
- [ ] Using correct scaling (√n)
- [ ] Properly centering (subtract mean)

---

## Common Mistakes to Avoid

❌ **Wrong:** Xₙ →ᵈ X, Yₙ →ᵈ Y ⟹ Xₙ + Yₙ →ᵈ X + Y  
✅ **Right:** Need joint convergence or one converges to constant

❌ **Wrong:** Delta method when g'(θ) = 0  
✅ **Right:** Use higher order delta method

❌ **Wrong:** Forgetting √n scaling in CLT  
✅ **Right:** √n(X̄ₙ - μ) →ᵈ N(0, σ²)

❌ **Wrong:** Confusing convergence in probability with convergence in distribution  
✅ **Right:** Convergence to constant: both are equivalent

---

## Quick Calculation Guide

### Finding Asymptotic Variance (3 Methods)

1. **Delta Method:**

   ```
   Var(g(Tₙ)) ≈ [g'(θ)]² Var(Tₙ)
   ```

2. **Influence Function:**

   ```
   Var(√n·Tₙ) ≈ E[IF²(X)]
   ```

3. **For U-Statistics:**

   ```
   Var(√n·Uₙ) ≈ m² Var[E[h|X₁]]
   ```

---

*Keep this sheet handy while working through problems!*
