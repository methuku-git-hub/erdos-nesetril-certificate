# A proof of the Erdős–Nešetřil conjecture for large $\Delta$

**Paper author:** Abhishek Methuku. This repository accompanies Proposition 3.6 of the paper.

**Paper abstract**

A strong edge-colouring of a graph is a partition of its edges into induced matchings. In 1985 Erdős and Nešetřil conjectured that every graph of maximum degree $\Delta$ has a strong edge-colouring with at most $\Delta^2 + \lfloor\Delta/2\rfloor^2$ colours, which would be best possible. We prove this conjecture for all sufficiently large $\Delta$.

## Certificate and data

[Download the certificate and data](EN_exact_certificate_and_data.zip). The archive includes exact rational certificates, the inputs needed to reconstruct the flag algebra computation, and two independently implemented verification programs. The [Lean formalization](https://github.com/methuku-git-hub/erdos-nesetril-lean) also checks the certificate for Proposition 3.6.

After extracting the archive, run these commands from the extracted directory. The first checker requires NumPy and SciPy. The second requires NumPy and NetworkX.

~~~sh
shasum -a 256 -c SHA256SUMS
python3 check_certificate.py certificate_general.json
python3 check2.py certificate_standalone.json
~~~

Each checker reports CERTIFICATE VERIFIED on success. The certificate establishes the normalized loss bound $5/2$ for $\Phi(s)=2+s+2s^2$. Its residual is zero on the 259 pentagon patterns and strictly negative on the other 47,644 patterns. The certificate files encode all multipliers and the positive slack exactly.
