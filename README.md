# Pólya's Urn: How Early Is the Outcome Decided?

An urn starts with one black and one white ball. Each time a ball is drawn, it goes
back with another of the same colour. Every urn settles at a different proportion,
so how soon can you tell where it will end up?

## Findings
- The number of black draws is uniform, which I prove and check with 100,000 urns
- After 10 draws, about 83% of the variance in the final proportion is explained
- After 100 draws, the typical prediction error is 0.04, matching the theoretical
  value $1/\sqrt{6(n+2)}$

## Contents
`polya_urn.ipynb`: simulations, plots and proofs

## Run it
`pip install numpy matplotlib seaborn jupyter`, then open the notebook and run all cells.
