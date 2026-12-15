# A proof of the Erdős–Nešetřil conjecture for large $\Delta$

This repository contains the exact rational certificate for Proposition 3.5 of
*A proof of the Erdős–Nešetřil conjecture for large $\Delta$*, by Ramon I. Garcia,
Bernard Lidický and Abhishek Methuku. Two independent Python programs check the
identity in Claim 3.4. Proposition 3.5 follows by applying Lemma 3.3.

**Paper abstract**

A strong edge-colouring of a graph is a partition of its edges into induced matchings. In 1985 Erdős and Nešetřil conjectured that every graph of maximum degree $\Delta$ has a strong edge-colouring with at most $\Delta^2 + \lfloor\Delta/2\rfloor^2$ colours, which would be best possible. We prove this conjecture for all sufficiently large $\Delta$.

## Certificate and data

[EN_exact_certificate_and_data.zip](EN_exact_certificate_and_data.zip) contains the exact rational certificate, the input data and the verification programs. The certificate gives the normalised loss bound $5/2$ for the potential $\Phi(s) = 2 + s + 2s^2$.

It uses 47,903 patterns with at most seven positions, 18,232 supplied degree rows representing 15,453 distinct identities, and 207 lists of flags over types with at most five positions, with 15,242 integer vectors. For each pattern $K$ the certificate writes

$$
o_K = \sum_i y_i E_{i,K} - \sum_j \langle Q_j, M_j^{(K)} \rangle + r_K .
$$

Each $Q_j$ is a nonnegative rational combination of outer products $vv^{\mathsf T}$ of integer vectors. The residual is zero on the 259 pentagon patterns and at most $-\delta$ on the other 47,644 patterns, where the exact value $\delta \approx 0.0002998718$ is recorded in both certificate files.

The [archive cited in the paper](https://github.com/methuku-git-hub/erdos-nesetril-certificate/tree/eb1734a8ab5c4a1798afe252eeff59ba65840e30) has the same SHA-256 digest as the ZIP here. See [SHA256SUMS](SHA256SUMS). On macOS or Linux, from a checkout of this repository, run `shasum -a 256 -c SHA256SUMS` or `sha256sum -c SHA256SUMS`. On Windows, use `Get-FileHash .\EN_exact_certificate_and_data.zip -Algorithm SHA256` in PowerShell and compare the digest with the published value.

## Verify the certificate

Extract the ZIP into a fresh directory. Open a terminal in the directory containing `verify.py`. In a Python 3 environment with pip, run

```sh
python -m pip install numpy scipy networkx
python verify.py
```

If your Python 3 command is `python3` or `py`, use that command on both lines. Use a virtual environment if your system manages Python packages. No optimisation solver, search run or Lean installation is needed for this check.

The script checks the files against the manifest inside the archive, then checks the potential, the slack bound, the types, the flags and the dimensions of the data. It then runs the two exact checks. Look for two lines beginning with `CERTIFICATE VERIFIED` and a final `BOTH CHECKS PASSED`. The checks can take several minutes.

The README inside the archive explains how to run the two programs separately, how to compare the two generators coefficient by coefficient, and the data formats.

## Lean formalization

The [Lean proof of Proposition 3.5 and Theorem 1.2](https://github.com/methuku-git-hub/erdos-nesetril-lean/blob/2928ef5789f42bd9859f6dc562f6d54288f79431/ENPalomar/Solution.lean)
uses the same weighted inequality. [Theorem 1.3](https://github.com/methuku-git-hub/erdos-nesetril-lean/blob/2928ef5789f42bd9859f6dc562f6d54288f79431/EN.lean)
uses it to bound the fractional strong chromatic index and the size of a strong
clique.

The 207 contributing lists retain their original indices in Lean, leaving
144 indices unused. In 70 lists the Lean data retain redundant positions.
To obtain the lists in this archive, delete inactive positions with no active
neighbour. When two flags become identical, add their coordinates in each
integer vector. This preserves the sum of squares.

The [comparison programs](https://github.com/methuku-git-hub/erdos-nesetril-lean/tree/2928ef5789f42bd9859f6dc562f6d54288f79431/paper-checks)
check the correspondence between the two representations. The
[Lean repository](https://github.com/methuku-git-hub/erdos-nesetril-lean#building)
gives the build instructions.
