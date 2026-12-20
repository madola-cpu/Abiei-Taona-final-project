# Women, Business and the Law

**Abiei and Taona · CS215 final project**

How did laws affecting women's economic opportunities change across economies, and how did those changes relate to women's representation in parliament? We use World Bank legal indicators and Inter-Parliamentary Union records to examine pregnancy dismissal protections, equal legal access to jobs, and women's mobility and entrepreneurship rights.

## Notebook and data

- [Final project notebook](Final_Project_Abiei_%26_Taona.ipynb) contains the analysis, tables, and saved visualizations.
- [World Bank Women, Business and the Law Historical Panel 2024](WBL_Historic_Panel_2024.xlsx) covers 190 economies from 1971 to 2024, with 10,260 economy-year records and 55 columns.
- [Inter-Parliamentary Union Women in Parliament, 1945–2018](women_in_parliament_1945_to_2018.xlsx) contains historical parliamentary records. For the comparison with WBL scores, we standardized economy names, averaged women's seat shares for lower or single chambers by economy and year, and matched 1,705 economy-years across 176 economies in the 1971–2018 overlap.

## Findings

| Question | Result |
| --- | --- |
| How widespread were pregnancy dismissal protections? | The WBL panel recorded a prohibition on dismissing pregnant workers at least once in 155 of 190 economies from 1971 to 2024. The other 35 had no recorded prohibition during that period. |
| Which economies recorded protections earliest? | Thirty-four economies already had protections at the 1971 baseline. Their enactment dates are outside the scope of the panel. The earliest first records after the baseline were in 1972 for Armenia, Azerbaijan, Belarus, Estonia, Georgia, Kazakhstan, Kyrgyz Republic, Moldova, Tajikistan, Ukraine, and Uzbekistan. |
| What did the notebook show about representation around pregnancy dismissal reforms? | The notebook plots women's parliamentary seat shares over time. The pre-reform comparison appears only in the narrative, and the saved analysis does not calculate it. |
| How did equal legal access to jobs change? | The number of economies where women could legally get a job on the same terms as men rose from 123 of 190 in 1971 to 171 of 190 in 2024. Between those endpoints, 49 gained equal legal access and one lost it. Sub-Saharan Africa had the largest regional increase, from 35.4% to 81.2%. South Asia fell from 100% to 87.5%, reflecting one of its eight economies. |
| Did women's seat shares and WBL scores move together? | Changes between successive matched observations in the same economy had a weak positive association across 1,529 intervals in 174 economies (Pearson r = 0.049, Spearman ρ = 0.069). The median interval was four years, with a range of one to 29 years. Excluding the two intervals adjacent to the Kuwait 2013 record gave Pearson r = 0.055. |
| Which mobility and entrepreneurship rules tended to occur together in 2024? | The strongest cross-category association was between equal rights to choose where to live and to open a bank account (φ = 0.31), followed by choosing where to live and a ban on gender discrimination in access to credit (φ = 0.27). The strongest pair within mobility was travel outside the home and travel abroad (φ = 0.66). Within entrepreneurship, it was signing a contract and registering a business (φ = 0.63). |

The legal indicators describe rules on the books. The project does not measure enforcement, employment outcomes, or lawmakers' individual roles in passing reforms. The correlations describe associations and cannot establish causal effects.

## Open or rerun the notebook

Open the notebook to view its saved outputs. It was written for Google Colab and reads both Excel files from `MyDrive/CS215-final-project/` after mounting Google Drive. In a fresh session, move the cell that loads the parliamentary workbook ahead of the cell that cleans the parliamentary records. The animation cell expects column names with spaces, so skip the preceding cell that replaces those spaces with underscores when rerunning the animation. The pregnancy dismissal clustering, regional breakdown, and early-adopter table also reference variables that the current notebook does not initialize. For the heatmap, compute `item_corr = legal_binary.corr()` after the cell that codes the 2024 indicators.
