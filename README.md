Airport Radio Communications & Navigation Analysis – Power BI Project
Project Overview

This project analyzes global airport radio communication frequencies and radio navigation aids (NAVAIDs) and airport details using publicly available aviation datasets (https://ourairports.com/data/).
The report provides insights into:
- Distribution of airport communication frequencies
- Types of radio navigation aids used worldwide
- Availability of communication infrastructure across airports
- Categorization of communication services such as Tower Control, Ground Operations, Terminal Control, Information Services, Uncontrolled Operations, and En-route communication
- Geographic patterns of aviation navigation infrastructure
- Airport Runway details
 Interactive dashboards allow users to explore Airports & it's runway details, airport communication systems by country, airport type, navigation aid type, and communication category.

Data Sources
The analysis is based on publicly available aviation datasets containing:
Airport information
Airport communication frequencies
Radio navigation aids (NAVAIDs)
These datasets include navigation systems such as:
VOR
VOR-DME
VORTAC
TACAN
NDB
NDB-DME
DME


Techniques and Tools Used
- Data Processing
- Power Query (M Language) for data transformation and cleaning
- Dataset merging and relationship modeling
- Data normalization and categorization of radio frequency types
- Custom column creation and data enrichment

Data Modeling
- Star schema modeling between airport, frequency, and navigation tables
- Creation of calculated columns for communication classification
- Lookup table creation for communication categories

Analytics
DAX Measures for dynamic calculations including:
- Airport counts
- Frequency availability indicators
- Category-based aggregations
- Conditional metrics for visualization

Visualization
Built using Power BI with:
- Interactive dashboards
- Drill-down matrices
- Map visualizations for airport and navigation aid distribution
- Category-based bar and pie charts
- Custom tooltip pages for aviation system explanations


Image Attribution
Some images used in this report (such as icons and visual representations of aviation navigation systems) were sourced from Google Images for educational and visualization purposes.
All image copyrights belong to their respective owners.
These images are used only for illustrative and non-commercial purposes, and no ownership is claimed over them.



** Can download the latest csv files (airports, airport-frequencies, runways, navaids, countries, regions) from https://ourairports.com/data/ and connect the source file location in the Power Query for the respective files in Power BI to get the updated data.
