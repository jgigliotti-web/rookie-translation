# Earned Volume: Predicting Year 2 WR Breakouts

### Objective
The goal of this project is to identify the specific collegiate and rookie-year metrics that best predict second-year success for NFL Wide Receivers. By isolating "earned" production from "forced" volume, this model provides a framework for identifying undervalued breakout candidates before their market value peaks.

###  The Problem
NFL front offices frequently overvalue raw rookie-year counting stats. These metrics are often "noisy" and can be inflated by high draft capital, where a team feels compelled to force-feed a player targets to justify their pick. This "forced volume" creates an illusion of talent that often fails to translate into sustained growth, leading to poor trade decisions and roster mismanagement.

###  Methodology
This project utilizes 11 seasons of NFL play-by-play data to build a predictive multiple linear regression model.

* Data Source: NFL play-by-play data (2012–2023) and official draft records via `nflfastR`.
* Feature Engineering: Developed a custom efficiency metric: First Down Rate to capture a player's ability to move the chains on a per-opportunity basis.
* Modeling:
    * Multiple Linear Regression: The model predicts Year 2 receiving yards using Year 1 volume, Year 1 First Down Rate, and Draft Capital (Pick Number).
    * Bias Correction: By including draft slot as a variable, the model explicitly accounts for the "opportunity bias" given to high-round picks.



###  Key Findings
* Predictive Power: The final model successfully explains 41.4% of the variance in Year 2 receiving yards, significantly outperforming models that rely purely on Year 1 yardage totals.
* First Down Rate proved to be a far more repeatable skill than raw yardage. A high FD Rate in Year 1 is the strongest indicator of underlying elite separation.
* Front Office Application: This tool serves as a "Buy-Low" engine. It identifies "Sleeper players" with low rookie volume but elite efficiency, who can be acquired via trade before their breakout season.
