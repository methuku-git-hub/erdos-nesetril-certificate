# A proof of the Erdős–Nešetřil conjecture for large $\Delta$

This repository contains the certificate for Proposition 3.6 of the paper.

**Paper abstract**

A strong edge-colouring of a graph is a partition of its edges into induced matchings. In 1985 Erdős and Nešetřil conjectured that every graph of maximum degree $\Delta$ has a strong edge-colouring with at most $\Delta^2 + \lfloor\Delta/2\rfloor^2$ colours, which would be best possible. We prove this conjecture for all sufficiently large $\Delta$.

## Certificate and data

[EN_exact_certificate_and_data.zip](https://github.com/methuku-git-hub/erdos-nesetril-certificate/raw/main/EN_exact_certificate_and_data.zip) contains the exact rational certificates, input data, and verification programs. The [Lean development](https://github.com/methuku-git-hub/erdos-nesetril-lean) uses the same `certificate_standalone.json`.

These exact rational data accompany the large-maximum-degree Erdős–Nešetřil formalization. The certificate gives the normalized loss bound $5/2$ for the potential $\Phi(s) = 2 + s + 2s^2$.

It uses 47,903 patterns with at most seven positions, 18,232 supplied degree rows representing 15,453 distinct identities, and 351 flag blocks with 18,276 integer vectors. For each pattern $K$ the certificate writes

$$
o_K = \sum_i y_i E_{i,K} - \sum_j \langle Q_j, M_j^{(K)} \rangle + r_K.
$$

Each $Q_j$ is a nonnegative rational combination of outer products $vv^{\mathsf T}$ of integer vectors. The residual is zero on the 259 pentagon patterns and at most $-\delta$ on the other 47,644 patterns. Both data files give the exact positive value of $\delta$ in the slack field.

The SHA-256 digest of the ZIP is in [SHA256SUMS](SHA256SUMS). On macOS or Linux, from a checkout of this repository, run `shasum -a 256 -c SHA256SUMS` or `sha256sum -c SHA256SUMS`. On Windows, use `Get-FileHash .\EN_exact_certificate_and_data.zip -Algorithm SHA256` in PowerShell and compare the digest with the published value.

## Verify the certificate

Extract the ZIP into a fresh directory. Open a terminal in the directory containing `verify.py`. In a Python 3 environment with pip, run

```sh
python -m pip install numpy scipy networkx
python verify.py
```

If your Python 3 command is `python3` or `py`, use that command on both lines. Use a virtual environment if your system manages Python packages. This release was tested with Python 3.14.8, NumPy 2.4.0, SciPy 1.16.3 and NetworkX 3.7. No optimisation solver, search run or Lean installation is needed for this check.

The script checks the internal SHA-256 manifest, the potential, the slack threshold and the labelled types. It then runs both exact rational checks. Look for two lines beginning with `CERTIFICATE VERIFIED` and a final `BOTH CHECKS PASSED`. A run may take several minutes. The residual is zero on the 259 pentagon patterns and at most −0.0002998 on each of the other 47,644 patterns. The exact slack in the files is approximately 0.0002998718.

### Independent checks

You can also run the two programs separately, with Python assertions enabled (no `-O`, `-OO` or `PYTHONOPTIMIZE`).

```sh
python check_certificate.py certificate_general.json
python check2.py certificate_standalone.json
```

The first uses `lm.py` to reconstruct the indexed data. The second uses `gen2.py` and the explicit flags and identities. It enumerates the patterns, tests each degree identity and each flag, recomputes the objective and the gluing coefficients, and checks the residuals in rational arithmetic. The 18,232 supplied nonzero rows represent 15,453 distinct degree identities. Each of the 351 positive semidefinite matrices is supplied as a nonnegative rational combination of outer products of integer vectors, with 18,276 vectors in total.

### Compare every coefficient

For a separate comparison of the two generators, run these commands in a fresh extraction, without any cached `.pkl` files.

```sh
python compare1.py
python compare2.py 0 1
```

All comparisons in the first output should be `True`, including agreement on the 61 nonzero objective coefficients. The second command checks all 1,265,594 upper-triangular entries across 351 blocks. Its last line should read `PART DONE 0 blocks 351 total mismatches 0`. The two arguments select part 0 of a single part. The comparison writes local cache files. Use a fresh directory when repeating it with different code or data.

These checks establish the finite identity in Claim 3.5. The passage from this identity to Proposition 3.6 uses Lemma 3.4 in the paper. The [Lean project](https://github.com/methuku-git-hub/erdos-nesetril-lean) contains a separate formalization of the weighted inequality and Theorem 1.2.

## Data formats

- `certificate_general.json` stores degree-row indices and square-block indices for the reference generator.
- `certificate_standalone.json` stores explicit degree rows and the flags for each block. Each pattern is `[a, mask, e, f, leaves]`, where `a` counts active positions, `mask` is the canonical edge bitmask on those positions, `e` and `f` are the marked edge indices, and `leaves` gives the inactive leaf counts in canonical order.
- Each standalone flag is `[i, T, A, mark]` over a root of the block's given size. The first positions form the root, `i` counts the added positions, `T` and `A` encode edges and active positions as bitmasks, and `mark` identifies the marked edge. Edge indices follow lexicographic order on pairs of positions.
- Every square group contains a rational weight and sparse integer vectors. A vector entry is `[flag_index, integer]`.
