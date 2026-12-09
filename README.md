# Visualization Techniques · Group project

**Spain's 2026 general election: an analysis of the CIS pre-election survey**

Jorge Carro Alcoceba · Javier Martín San Antonio · Ignacio de Churruca de Carlos

## Objective

Create at least five visualisations from a single dataset to explore it and communicate the findings.

Our notebook compares the published CIS estimate, a recall-adjusted version of the survey and the provisional count for the 29 November 2026 general election. It then describes adjusted voting intention by age, sex, education and occupation, and who respondents expected to win.

## Repository contents

| File | Content |
| --- | --- |
| [`cis_3584_election_analysis.ipynb`](cis_3584_election_analysis.ipynb) | Analysis notebook with Figures 1–7 |
| [`Visualization_Techniques_Election_Report.docx`](Visualization_Techniques_Election_Report.docx) | Final report |
| [`Spain's 2026 election CIS survey vs the 29N count.pdf`](Spain's%202026%20election%20CIS%20survey%20vs%20the%2029N%20count.pdf) | Slides for the class presentation |
| [`MD3584.zip`](MD3584.zip) | CIS microdata and documentation, as published by the CIS |
| [`datos/`](datos) | The CIS files unzipped, the 29 November results by constituency and the provincial boundaries |

## Data

The dataset is study no. 3584 of the Centre for Sociological Research (CIS), *Preelectoral elecciones generales 2026*. According to the technical report, the CIS carried out 45,074 phone interviews between 7 and 30 October 2026.

`MD3584.zip` contains the microdata, the technical report (`FT3584.pdf`), the questionnaire (`cues3584.pdf`) and the codebook (`codigo3584.pdf`). The notebook reads `3584_etiq.csv` (labelled values) directly from the `3584_csv.zip` inside it, so you do not need to unzip anything. The `datos/` folder holds the same files already unzipped, including `3584_num.csv` (coded values).

The technical report states which weight to apply for each scope of analysis: `PESO` for the national total, `PESOPROV` for provinces and `PESOCCAA` for autonomous communities. The notebook starts from `PESO` and adjusts it using recalled vote in the 2023 general election.

The map in Figure 3 also uses:

- `datos/votos_cer_cera_29n_2026.csv`, with the most-voted party in each constituency for votes cast in Spain (CER) and abroad (CERA).
- The provincial boundaries from the National Geographic Institute (IGN), which the notebook downloads, so it needs an internet connection. `datos/provincias_espana.geojson` contains provincial boundaries, but the notebook does not read it.

## How to run the notebook

1. Keep `MD3584.zip` and the `datos/` folder beside the notebook.
2. Install pandas, NumPy, Matplotlib and GeoPandas.
3. Restart the kernel and run all cells.

## Notebook structure

| Section | Question |
| --- | --- |
| Load and check the survey data | Are the 45,074 interviews and their weights valid? |
| Adjust the survey weights using recalled vote | How much does each recalled party need to be reweighted? |
| Figure 1. Recalled vote and the official 2023 result | How does recalled vote compare with the official 2023 result? |
| Figure 2. National voting intention and the provisional 2026 count | How do the CIS estimate and our adjustment compare with the provisional count? |
| Figure 3. Constituency winners in Spain and abroad | Which parties led in the domestic and overseas vote by constituency? |
| Figure 4. Voting intention by age and sex | How does adjusted voting intention vary by age and sex? |
| Figure 5. Voting intention by education level | How does voting intention by education compare with each party's overall share? |
| Figure 6. Voting intention by occupation | How is adjusted voting intention distributed across occupations? |
| Figure 7. Expected winner by voting intention | How did expectations of the winner vary by voting intention? |
| Overall conclusion | What did the adjustment change, and what are its limits? |
