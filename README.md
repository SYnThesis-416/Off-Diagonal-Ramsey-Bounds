# Off-Diagonal Ramsey Bounds

Research manuscripts by **SYnThesis-416** on off-diagonal Ramsey numbers, improved lower bounds, sharp logarithmic exponents in the multicolour setting, and the limits of ordered projective flag constructions.

The papers study both two-colour and multicolour (multicolor) Ramsey problems. Their common theme is the scale `log x · log log x` in finite-geometric constructions, together with matching bounds on what these constructions can achieve.

## Papers

| Paper | PDF |
| --- | --- |
| **Improved lower bounds for off-diagonal Ramsey numbers and the limits of projective flag streams** | [Read the paper](Off-Diagonal-Ramsey.pdf) |
| **Sharp Logarithmic Exponents for Multicolour Off-Diagonal Ramsey Numbers** | [Read the paper](Multicolour-Ramsey.pdf) |

The statements below summarize the manuscripts. Full proofs, hypotheses, and references are provided in the PDFs.

## 1. Two-colour off-diagonal Ramsey numbers

The Ramsey number $r(m,n)$ is the least integer $N$ such that every graph on $N$ vertices contains a clique of size $m$ or an independent set of size $n$.

### Improved lower bound

We prove that for every fixed integer $m\geq 4$, there is a constant $c_m>0$ such that, for all sufficiently large $n$,

$$
r(m,n)\geq c_m\frac{n^{m-1}}{(\log n)^{m-2}(\log\log n)^{m-2}}.
$$

For $m\geq 5$, this replaces the extra denominator factor $(\log n)^\varepsilon$ in the earlier bounds, for each fixed $\varepsilon>0$, with $(\log\log n)^{m-2}$. The argument adapts the precision of incidence estimates to local entropy deficits and controls cumulative losses across rounds.

### Optimal order within the flag-stream model

An ordered projective flag stream consists of point-hyperplane flags $(a_i,H_i)$ in $\mathrm{PG}(m-1,q)$, with $a_i\in H_i$. Its graph joins positions $i<j$ exactly when

$$
a_i\in H_j\quad\text{and}\quad a_j\notin H_i.
$$

Let $F_m(n)$ be the largest order of such a graph with independence number less than $n$, allowing arbitrary finite fields, repeated flags, and arbitrary orderings. For fixed $m\geq 4$, the paper establishes

$$
F_m(n)=\Theta_m\left(\frac{n^{m-1}}{(\log n\,\log\log n)^{m-2}}\right).
$$

Thus the iterated-logarithm loss is unavoidable within this construction. In particular, the most widely considered ordered flag-stream model construction cannot attain the order $\Theta_m\left(n^{m-1}/(\log n)^{m-2}\right)$.

## 2. Multicolour off-diagonal Ramsey numbers

The number $r(s_1,\ldots,s_k,t)$ is the least integer $N$ such that every edge-colouring of $K_N$ with $k+1$ colours contains a copy of $K_{s_i}$ in some colour $i\leq k$, or a copy of $K_t$ in the last colour.

Fix integers $k\geq 2$ and $s_1,\ldots,s_k\geq 3$, and write

$$
\mathbf{s}=(s_1,\ldots,s_k),\qquad S=\sum_{i=1}^{k}(s_i-2).
$$

### Lower bound and sharp logarithmic exponent

We prove that for all sufficiently large $t$,

$$
r(s_1,\ldots,s_k,t)\geq c_{\mathbf{s}}\frac{t^{S+1}}{(\log t)^S(\log\log t)^S}.
$$

Together with the upper bound established by He and Wigderson, this yields

$$
r(s_1,\ldots,s_k,t)=\frac{t^{S+1}}{(\log t)^{S+o(1)}}\qquad(t\to\infty).
$$

This generalises the preceding two-colour result and improves upon the previous lower bound with a logarithmic exponent of $2S$.

### Optimal order for common-order flag streams

In the multicolour construction, each position carries one projective flag per coordinate, and all coordinates share the same ordering of positions. Let $F_{\mathbf{s}}(t)$ denote the maximum number of positions for which the union of the coordinate graphs has independence number less than $t$.

Allowing arbitrary finite fields in each coordinate and repeated flags, the paper establishes

$$
F_{\mathbf{s}}(t)=\Theta_{\mathbf{s}}\left(\frac{t^{S+1}}{(\log t\,\log\log t)^S}\right).
$$

### Triangle and four-clique targets

When every $s_i\in\{3,4\}$, the paper combines Shangguan's independent-set count with the random maps and upper bound of He and Wigderson to obtain

$$
r(s_1,\ldots,s_k,t)=\Theta_{\mathbf{s}}\left(\frac{t^{S+1}}{(\log t)^S}\right).
$$

In these cases, unrestricted colourings improve on the common-order flag-stream model by a factor of order $(\log\log t)^S$.

## Citation

Please cite the relevant manuscript when using its results. The following BibTeX entries link to the papers in this repository.

```bibtex
@misc{synThesis416OffDiagonalRamsey,
  author = {{SYnThesis-416}},
  title  = {Improved lower bounds for off-diagonal {Ramsey} numbers
            and the limits of projective flag streams},
  note   = {Research manuscript},
  url    = {https://github.com/SYnThesis-416/Off-Diagonal-Ramsey-Bounds/blob/main/Off-Diagonal-Ramsey.pdf}
}

@misc{synThesis416MulticolourRamsey,
  author = {{SYnThesis-416}},
  title  = {Sharp Logarithmic Exponents for Multicolour
            Off-Diagonal {Ramsey} Numbers},
  note   = {Research manuscript},
  url    = {https://github.com/SYnThesis-416/Off-Diagonal-Ramsey-Bounds/blob/main/Multicolour-Ramsey.pdf}
}
```

## Declaration of generative AI use

The author's use of ChatGPT in developing the proofs, checking arguments, and improving the exposition is disclosed in [the AI declaration](AI%20Declaration.md), which applies to both manuscripts.
## Related work

After submitting the manuscripts, we became aware of an earlier
manuscript by LittleProposition,
[*Common independent sets in graphs with different forbidden cliques*](https://github.com/LittleProposition/mixed-off-diagonal-ramsey),
which overlaps with our work to some extent.

In that manuscript, it is shown that, for arbitrary fixed clique sizes
$s_1,\ldots,s_k\geq 3$ and every $\varepsilon>0$,

$$
r(s_1,\ldots,s_k,t)\geq
c_{\mathbf{s},\varepsilon}
\frac{t^{S+1}}{(\log t)^{S+\varepsilon}},
\qquad S=\sum_{i=1}^{k}(s_i-2).
$$

This yields the same sharp logarithmic exponent as in our multicolour
manuscript. Our result strengthens this lower bound by replacing the
additional factor $(\log t)^\varepsilon$ in the denominator with
$(\log\log t)^S$.

Our results were obtained independently. We thank LittleProposition
for bringing this related work to our attention.
