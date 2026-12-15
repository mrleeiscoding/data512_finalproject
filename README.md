# DATA 512 Final Project

## Abstract
This project is an analysis of how state population and state pre-election polling margins relate to voter turnout in U.S. presidential elections. While there have been numerous related studies done on the subject, many have not been done at the state level. Even in these studies, they've produced a mixed-bag of results, with some saying population size is a factor while others say competitiveness is not. Using population and turnout data from the U.S. Census Bureau and polling data from FiveThirtyEight and 270toWin, I conducted a linear and non-linear regression analysis (with state population and pre-election polling margins being the predictors, and voter turnout being the response) to examine the prediction power of these two variables. Similar to previous studies, the results from this project were mixed; state population was insignificant as a predictor while polling margins were significant but very weak. Both variables combined contributed only about 30% of the varition in voter turnout, demonstrating plethora of external (and many times immeasurable) factors that influence voter turnout in U.S. presidential elections.

## Repository Contents
- `final_report.ipynb`: compiled final report, including research purporse, background information, findings, and conclucion.
- `clean.ipynb`: takes raw data files from "Data" folder and prepares it for analysis in `final_report.ipynb`
- `eda.ipynb`: contains purely exploratory analysis of data
- `Data/`: contains clean and raw data used in this project. (Note: `demographics/` folder is included but not used in any of the project's findings or analysis)
- `Figures/`: Plots and visualizations from final report in `.png` format 
- `README.md`

## Data and Licenses
- Voter turnout and population data used in this project is under public domain, publically published by the **U.S. Census Bureau**. 
- Polling data in this project come from public polling websites FiveThirtyEight and 270toWin. FiveThirtyEight is under the [Creative Commons Attribution 4.0 International License]( Creative Commons Attribution 4.0 International License), while 270toWin aggregates data from numerous public polling sources.


## Background Sources

1. Davis, Leslie K., and Erik L. Hernandez, ["Voting and Registration in the Election of 2024."](https://www2.census.gov/library/publications/2026/demo/p20-590.pdf) U.S. Census Bureau, August 2026.

2. ["Voters' and nonvoters' experience with the 2024 election."](https://www.pewresearch.org/politics/2024/12/04/voters-and-nonvoters-experiences-with-the-2024-election/) Pew Research Center, December 4, 2024.

3. Daviss, Claire, ["Lower Presidential Election Turnout in Safe Republican States (Part II)."](https://fairvote.org/lower-presidential-election-turnout-in-safe-republican-states-part-ii/) FairVote, December 4, 2014.

4. Cebula, Richard J., ["Panel Data Analysis of the Impact of Larger State Size/Land Area on Voter Turnout in US Presidential Elections: 2000, 2004, 2008, and 2012."](https://www.researchgate.net/publication/325716403_Panel_Data_Analysis_of_the_Impact_of_Larger_State_SizeLand_Area_on_Voter_Turnout_in_US_Presidential_Elections_2000_2004_2008_and_2012) Applied Economics Quarterly, vol. 63, no. 3, 2017, pp. 319-340.

5. Gelman, Andrew, et al., ["What Is The Probability That Your Vote Will Make A Difference?"](https://sites.stat.columbia.edu/gelman/research/published/probdecisive2.pdf) Economic Inquiry, vol. 50, no. 2, 2012, pp. 321-326.
