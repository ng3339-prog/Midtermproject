# Midterm Project: Trust in the institutions and governance in Middle East according to Arab Barometer Wave VIII and World Justice Project

**Authors:** Nick Gobejishvili and Lana Lješković  


#

#

For this midterm project, we decided to keep the analysis simple while still using two data sources. The main source is the Arab Barometer Wave VIII survey dataset, and the World Justice Project (WJP) Rule of Law historical Excel file. Arab Barometer provides individual-level survey responses, while WJP provides country-level institutional indicators. Together, they allow us to connect personal attitudes with broader structural conditions without making the analysis overly complicated.

Our main research question is:

How do trust in public institutions and thoughts about emigrating change across countries and across different social groups?

We chose this question because it allowed us to combine political, economic, and demographic variables in a clear and manageable way. Instead of building a complex model, we focused on exploratory analysis using summary statistics, comparisons, and visualizations. This approach makes the results easier to interpret while still providing meaningful insights.

# Dataset

The main dataset comes from Arab Barometer Wave VIII, which includes survey responses from eight countries: Iraq, Jordan, Kuwait, Lebanon, Mauritania, Morocco, Palestine, and Tunisia. The dataset contains well over 300 observations and includes a wide range of variables, satisfying the project requirement for both size and diversity.

Although the dataset includes many variables, we selected a smaller set that directly relates to our research question. These include:

Country and survey date

Survey weight

Age

Gender

Urban/rural status

Education

Household finances

Expected future economy

Social trust

Trust in government, courts, and police

Corruption and anti-corruption perceptions

Safety and responsiveness

Political interest

Internet use

Emigration intentions

This gives us well over twelve features with mixed data types. Some variables are numeric, such as age and weight, while others are categorical or ordinal, such as trust levels, financial situation, and education.

We also constructed additional variables to simplify the analysis:

A trust index, created by averaging trust in government, courts, and police

Age groups (e.g., 18–24, 25–34, etc.)

Trust groups (low, medium, high)

A binary variable indicating whether a respondent has thought about emigrating

From the WJP dataset, we selected a few key country-level indicators: overall rule of law, absence of corruption, and order/security. These were used to provide additional context and to compare country-level patterns with individual-level survey results.

# What we did:

We structured the notebook to be clear and easy to follow. All steps are contained in a single file, and we avoided unnecessary complexity. At the beginning of the notebook, we load both datasets, rename columns for clarity, and select only the variables needed for the analysis.

We then perform basic data cleaning:

Converting age and weight into numeric format

Converting survey responses into consistent string format

Mapping ordered responses (such as trust levels) into numeric scales

Creating new variables such as the trust index and grouped categories

We also implemented a simple weighted average function to account for survey weights. This ensures that our results better reflect the population represented in the data.

The analysis is organized into clear sections:

Data loading and cleaning

Country-level summaries

Institutional trust comparisons

Corruption and emigration comparisons

WJP context and country-level indicators

Group comparisons (age, finances, trust, gender)

Additional descriptive visualizations

Conclusion and limitations

The goal throughout was to answer the research question using clear comparisons and visual evidence rather than complex modeling.

# Analysis
How trust and emigration change across countries- The first part of the analysis focuses on cross-country differences. We find that trust in public institutions varies significantly across the region. Jordan and Morocco have the highest trust levels, while Lebanon has the lowest. Palestine also shows relatively low trust.

These differences highlight how institutional confidence depends heavily on national context. Factors such as political stability, governance quality, and public service performance likely shape how citizens evaluate institutions.

At the same time, emigration intentions also vary across countries. Countries with lower trust levels tend to have higher shares of respondents who report having thought about emigrating. Lebanon and Tunisia stand out as strong examples of this pattern.

Another important observation is that trust is not uniform across institutions. In most countries, trust in police is higher than trust in government. This suggests that respondents differentiate between institutions rather than viewing the state as a single entity. It also indicates that dissatisfaction may be concentrated in certain areas of governance rather than being universal.

When comparing corruption perceptions with emigration, a similar pattern emerges. Countries where respondents believe corruption is widespread tend to also show higher emigration pressure. This suggests that dissatisfaction with governance, not just economic conditions, plays an important role in shaping migration intentions.

The WJP dataset reinforces these findings. Countries with stronger rule of law scores tend to also show higher levels of trust in the Arab Barometer data. While this does not establish causality, it strengthens the interpretation that institutional quality and public trust are closely connected.

Overall, across countries, trust and emigration appear to move together in a meaningful way. Lower trust is generally associated with higher emigration pressure.

How trust and emigration change across social groups

The second part of the analysis focuses on variation within countries, examining how trust and emigration differ across social groups.

Age shows one of the strongest patterns in the dataset. Younger respondents are much more likely to report having thought about emigrating. The 18–24 group has the highest emigration rate, and this rate steadily declines with age. By contrast, respondents aged 55 and older are much less likely to consider leaving.

This consistent pattern suggests that emigration intentions are strongly linked to life stage. Younger individuals may face greater uncertainty about employment, education, and future opportunities, making them more open to migration.

Financial situation is another important factor. Respondents who report significant financial difficulties are more likely to consider emigrating than those who are financially stable or able to save. This aligns with the idea that economic pressure pushes people to look for opportunities elsewhere.

However, financial situation does not fully explain the variation. Even within similar financial groups, differences in trust still matter. This suggests that economic and political factors interact rather than acting independently.

Trust levels provide another clear pattern. Respondents in the low-trust group are more likely to report emigration intentions than those in the high-trust group. This mirrors the country-level results and shows that the relationship between trust and emigration exists both across and within countries.

We also observe gender differences. Men are more likely than women to report having thought about emigrating, while women tend to report slightly higher trust in institutions. This may reflect differences in economic roles, mobility, or risk preferences.

# Main Findings
1. Institutional trust varies widely across countries

Trust is not evenly distributed across the region. Some countries show relatively high confidence in institutions, while others show very low levels. This variation highlights the importance of national context.

2. Corruption and emigration are connected

Countries with higher perceived corruption tend to also have higher emigration pressure. This suggests that dissatisfaction with governance plays a role in shaping migration intentions.

3. WJP data supports the survey results

Country-level indicators of rule of law and corruption align with the trust patterns observed in the survey, adding credibility to the findings.

4. Age is a key factor

Younger respondents are significantly more likely to consider emigrating. This is one of the strongest and most consistent patterns in the analysis.

5. Financial stress increases emigration pressure

Economic hardship increases the likelihood of wanting to leave, but it does not fully explain the variation.

6. Lower trust is linked to higher emigration

Respondents with lower trust in institutions are more likely to report emigration intentions, both across and within countries.

# Interpretation

The overall interpretation of the project is that emigration in this dataset is not only an economic issue. Financial stress clearly matters, but it is closely connected to institutional trust and governance.

Across countries, lower trust is associated with higher emigration pressure. Within countries, individuals with lower trust are also more likely to consider leaving. The fact that this pattern appears at multiple levels strengthens the overall argument.

This suggests that people are not only responding to economic conditions, but also to how they perceive the effectiveness, fairness, and legitimacy of their institutions. When individuals feel that institutions are not working well or are affected by corruption, they may be more likely to consider leaving their country.

At the same time, economic and political factors appear to reinforce each other. Financial hardship may increase dissatisfaction with institutions, while low trust may make economic challenges feel more difficult to overcome.

# Limitations

This project is exploratory and does not establish causal relationships. The analysis identifies patterns, but it does not prove that one variable directly causes another.

There are also some data limitations. Certain variables are missing for some countries, such as trust data for Kuwait. In addition, survey responses may include measurement error or subjective interpretation.

The analysis also relies on relatively simple methods. While this makes the results easier to interpret, more advanced techniques such as regression analysis could provide deeper insights.

Finally, the WJP dataset is used only as context. A more advanced project could integrate it more formally and test relationships between country-level and individual-level variables.

# Sources

Arab Barometer Wave VIII dataset: wave_viii (1).dta

World Justice Project historical Excel file: 2025_wjp_rule_of_law_index_HISTORICAL_DATA_FILE.xlsx