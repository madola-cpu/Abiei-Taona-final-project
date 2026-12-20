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
| When were pregnancy dismissal protections first recorded? | The map tracks each economy's first recorded prohibition on dismissing pregnant workers. Thirty-five economies never recorded one during the period. |
| How did representation compare before reforms? | The notebook's narrative reports an average women's seat share of 8.69% across 18 observations with a reform the following year and 8.91% across 705 observations without one. The saved code visualizes representation over time. The reform comparison appears only in the narrative. |
| Which economies recorded protections earliest? | Thirty-four economies already had protections in the 1971 baseline. The first subsequent year with newly recorded protections was 1972, when 11 economies first recorded them. The historical panel cannot date enactments for economies already protected at baseline. |
| How did equal legal access to jobs change? | The number of economies where women could legally get a job on the same terms as men rose from 123 of 190 in 1971 to 171 in 2024. Forty-nine gained equal legal access and one lost it. Sub-Saharan Africa showed the largest regional increase, from 35.4% to 81.2%. |
| Did women's seat shares and WBL scores move together? | Across 1,529 intervals in 174 economies, changes had a weak positive association (Pearson r = 0.049, Spearman ρ = 0.069). Excluding two intervals adjacent to the Kuwait 2013 record gave Pearson r = 0.055. |
| Which mobility and entrepreneurship rules tended to occur together in 2024? | The strongest association across the two categories was between choosing where to live and opening a bank account (φ = 0.31). Within categories, traveling outside the home and traveling abroad (φ = 0.66) and signing a contract and registering a business (φ = 0.63) had stronger associations. |

The legal indicators describe rules on the books. The project does not measure enforcement, employment outcomes, or lawmakers' individual roles in passing reforms. The correlations describe associations and cannot establish causal effects.

## Open or rerun the notebook

Open the notebook to view its saved outputs. It was written for Google Colab and reads both Excel files from `MyDrive/CS215-final-project/` after mounting Google Drive. In a fresh session, move the cell that loads the parliamentary workbook ahead of the cell that cleans the parliamentary records. The saved clustering and regional comparison cells also reference variables that the current notebook does not initialize, so those sections require additional setup to rerun.
