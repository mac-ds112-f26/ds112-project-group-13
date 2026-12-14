# What Shapes a Good Night's Sleep?

**Authors:** Gretchen Happel, Kai Satriano, Beckett Annes

![Sleep illustration](https://www.mdanderson.org/images/publications/cancerwise/Generics/cw-sleep-graphic.jpg)

## About this repository

This repository contains the code, data, and report for our data story project on sleep. We investigate one question:
 
**How do lifestyle factors (stress, physical activity, alcohol, BMI, etc.) relate to how long and how well people sleep?**
\
\
**Key Findings:**

- Stress is the most consistent factor, affecting both sleep duration and sleep quality.
- Sleep disorders (insomnia and sleep apnea) cluster at higher BMIs.
- Alcohol is associated with lower sleep efficiency, and exercise with higher sleep efficiency.

## Software Requirements

R version 4.6.1 (2026-06-24)
\
\
RStudio version 2026.08.2+200 (2026.08.2+200)

## How to Run the Code

1. **Install the software** listed above (R, then RStudio)
2. **Clone this repository.** In GitHub Desktop, go to *File > Clone repository...*, paste the repository URL, choose a 
local path (avoid folders that sync to the cloud, such as iCloud or Google Drive), and click **Clone**.
3. **Open the project.** In GitHub Desktop, choose *Repository > Show in Finder/Explorer* and double-click the file ending 
in `.Rproj`. This opens the project in RStudio.
4. **Render the report.** In RStudio, open the **Build** pane and click **Render Website** 

## Expected Output

Rendering the report leads you to our project website. See the screenshot below of what this should look like.

**Website:**
 
![Website](./figures/website.png)

Our website documents our full data story, including the data cleaning code 
(collapsed by default) and the following main figures.

**Correlation plot:**
 
![Correlation plot](./figures/correlation.png)

**Sleep duration by stress level:**
 
![Stress and sleep duration](./figures/duration_stress.png)

**Sleep disorders by BMI category:**
 
![Sleep disorders by BMI](./figures/BMI_disorder.png)

**Alcohol consumption and sleep efficiency:**
 
![Alcohol and sleep efficiency](./figures/alcohol_efficiency.png)
