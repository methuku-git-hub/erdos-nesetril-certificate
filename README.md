# A proof of the Erdős–Nešetřil conjecture for large $\Delta$

**Paper author:** Abhishek Methuku. This repository accompanies Proposition 3.6 of the paper.

**Paper abstract**

A strong edge-colouring of a graph is a partition of its edges into induced matchings. In 1985 Erdős and Nešetřil conjectured that every graph of maximum degree $\Delta$ has a strong edge-colouring with at most $\Delta^2 + \lfloor\Delta/2\rfloor^2$ colours, which would be best possible. We prove this conjecture for all sufficiently large $\Delta$.

## Certificate and data

[EN_exact_certificate_and_data.zip](EN_exact_certificate_and_data.zip) contains the exact rational certificates, input data, and verification programs. The [Lean development](https://github.com/methuku-git-hub/erdos-nesetril-lean) uses the same `certificate_standalone.json`.

These exact rational data accompany the large-maximum-degree Erdős–Nešetřil formalization. The certificate gives the normalized loss bound $5/2$ for the potential $\Phi(s) = 2 + s + 2s^2$.

It uses 47,903 patterns with at most seven positions, 18,232 supplied degree rows, and 351 flag blocks with 18,276 integer vectors. For each pattern $K$ the certificate writes

$$
o_K = \sum_i y_i E_{i,K} - \sum_j \langle Q_j, M_j^{(K)} \rangle + r_K.
$$

Each $Q_j$ is a nonnegative rational combination of outer products $vv^{\mathsf T}$ of integer vectors. The residual is zero on the 259 pentagon patterns and at most $-\delta$ on the other 47,644 patterns. Both data files give the exact positive value of $\delta$ in the slack field.

## Check the certificate

Verify the ZIP from the repository root and extract it.

```sh
shasum -a 256 -c SHA256SUMS
unzip EN_exact_certificate_and_data.zip -d certificate
cd certificate
```

The reference checker requires Python 3 with NumPy and SciPy. The independent implementation uses NumPy and NetworkX. From the extracted directory, run the following commands.

```sh
shasum -a 256 -c SHA256SUMS
python3 check_certificate.py certificate_general.json
python3 check2.py certificate_standalone.json
```

Each checker prints `CERTIFICATE VERIFIED` on success. The reference checker reconstructs the indexed data with `lm.py`. The independent checker reconstructs the patterns, degree identities, flag products, and objective with `gen2.py`. Both evaluate the residual in exact rational arithmetic.

## Data formats

- `certificate_general.json` stores degree-row indices and square-block indices for the reference generator.
- `certificate_standalone.json` stores explicit degree rows and the flags for each block. Each pattern is `[a, mask, e, f, leaves]`, where `a` counts active positions, `mask` is the canonical edge bitmask on those positions, `e` and `f` are the marked edge indices, and `leaves` gives the inactive leaf counts in canonical order.
- Each standalone flag is `[i, T, A, mark]` over a root of the block's given size. The first positions form the root, `i` counts the added positions, `T` and `A` encode edges and active positions as bitmasks, and `mark` identifies the marked edge. Edge indices follow lexicographic order on pairs of positions.
- Every square group contains a rational weight and sparse integer vectors. A vector entry is `[flag_index, integer]`.
