# BA305 A6 Team Project

## Team Members

- Rachael
- Nick
- Levent
- Josh

## Dataset

This project uses the
[UK Gender Pay Gap dataset](https://github.com/rfordatascience/tidytuesday/tree/main/data/2022/2022-06-28)
published by TidyTuesday.

Our dataset from the UK government includes 48,711 filings over six reporting periods. Each filing contains features as identifiers, address, SIC codes, size band, mean and median hourly gaps, bonus gaps, and women's share in each pay quartile.
To clean this data, we took several measures:
SIC codes → Industry groups, as raw codes are too many to train on about 12,000 employers
Missing industry (10%) kept as an "Unknown" category instead of imputed. We didn’t guess an industry as it would invent information
Address → post town, about 120 towns or postcode areas
Identifiers (name, company number, URLs) dropped, as they label rows rather than describe the employer or act as a predictor

## Project Overview 
We are a London based NGO with the mission of transforming society to close the gap between economic gender representation in the workforce. Our work primarily focuses on the women gender pay gap through two main activities: Advising decision-makers on the gender pay gap, and warning companies at high amounts of wage gap for risk management. 
In this report we used data published by the UK government on mandatory pay gap filings of employers with 250+ staff, from 2017–18 to 2022–23. 

##Some basics…	
Predictive Question: 
Based on size, industry, and region, which companies will have pay gaps large enough (above average) that we should alert them to improve?
Goal → Identify likely employer wage gaps and flag concerns before they have reported their data?

Descriptive Question: 
Among firms that report a similar median hourly pay gap, do they all look alike in how women are distributed across the four pay quartiles, or do they differ?
Goal → Better understand structural nature of wage gap for designing different policy based interventions


