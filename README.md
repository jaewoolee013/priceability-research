# Pareto optimality and priceability in approval elections

Private research record · 14 December 2026 · Rounds I–XII · AI-assisted · No human peer review recorded

[Read the note](NOTE.md) · [연구 성과와 검증 범위](RESULTS.md) · [Analytic proofs and examples](Priceability-proofs.zip)

The note gives a sharp two-seat price guarantee, a compatibility result for at most three unelected candidates, and two examples showing the limits of stronger requirements. For at most seven supported candidates one additional computer-assisted case suffices. The 43- and 49-voter examples both admit a priceable Pareto optimum. The general question remains unresolved here.

## Proofs and examples

Extract Priceability-proofs.zip in its own directory and read its README. It contains the relevant sections from I, VI.2, VII and VIII, four Python files, and the original output logs. It includes both final cases omitted from the outline of Theorem 2. The copy of the note omits contact information.

## Seven candidates, three seats

H73.zip.001 and H73.zip.002 are consecutive byte ranges of one ZIP. Download both raw files. From this directory, use the following commands on macOS.

~~~sh
shasum -a 256 -c SHA256SUMS.txt
cat H73.zip.001 H73.zip.002 > Priceability-H73.zip
shasum -a 256 Priceability-H73.zip
unzip -q Priceability-H73.zip -d H73
cd H73
shasum -a 256 -c SHA256SUMS.txt
python3 -IB verifier/verify73.py --pure main/purecert/r*.gz
~~~

The combined ZIP has 45,331,793 bytes and SHA-256 `cd2d064447c45c78d4928c3d4d9823f4032f94a0b29fb28b8d0869314bf82bd4`. Its guide gives the second arithmetic mode and the negative controls. Compare 26 orbits and 3,160,118 nodes. The proof of the reduction still requires mathematical review.

## Scope and provenance

The author set the scope and directed the work. GPT and Claude developed arguments, examples and programs. GPT drafted the note and assembled this record. Claude checked selected arguments and computational certificates. The Korean register distinguishes the scope of each check. The saved checks do not certify novelty or priority.

Keep this repository private. It excludes the original message, the PDF with contact details, private review correspondence and the full audit archives. Do not upload the private backup. No material here grants permission to redistribute those private records.
