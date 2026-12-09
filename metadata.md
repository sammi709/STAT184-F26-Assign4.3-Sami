# Dataset Metadata

## Dataset Name
US Armed Forces – June 2024

## Description
This dataset contains the number of active-duty military personnel in the United States, categorized by service branch, sex, and military pay grade.

## Data Source
DMDC Active-Duty Military Personnel Master File (June 2024).

## Variables

| Variable | Description | Data Type |
|---|---|---|
| Pay Grade | Military pay grade, including enlisted, warrant officer, and officer grades | Character |
| Service Branch | Army, Navy, Marine Corps, Air Force, or Space Force | Character |
| Sex | Male or Female | Character |
| Male | Number of male active-duty personnel | Integer |
| Female | Number of female active-duty personnel | Integer |
| Total | Combined number of male and female personnel | Integer |

## Pay Grade Categories

- E1–E9: Enlisted personnel
- W1–W5: Warrant officers
- O1–O10: Officers

## Dataset Structure

- File format: CSV
- Number of columns: 19
- Number of individual pay grades: 24
- Number of summary rows: 4
- Unit of measurement: Military personnel
- Time period: June 2024

## Data Notes

- The dataset contains multiple header rows.
- Commas must be removed from personnel counts before converting them into integers.
- Summary rows should be separated from individual pay grades to avoid double counting.
- Service branch and sex are represented through grouped column headers.
- Data types listed above represent the intended types after cleaning.
