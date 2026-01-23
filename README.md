# Animated MLB Plots 2025

This project creates animated .gif plots in R for the 2025 MLB season and puts them in a Shiny wrapper.
<p align="center">
    <img src="./Plots/Wins/Athletics.gif" />
</p>

## Details

This project scrapes baseball data, primarily wins and losses, over the course of the 2025 MLB season. Data from:

- **baseball-reference.com**
- **teamcolorcodes.com**

is used to create the final plots. As a result, there is always the possibility that the code to scrape the websites stops working.

The first plot shows a teams wins and their Pythagorean Winning Percentage over the course of the season. The second plot looks at how each teams' winning percent changed over the course of the season and how the associated confidence interval around the estimate shrank as more data became available.

<p align="center">
    <img src="./Plots/Perc/Athletics.gif" />
</p>

## Directories

1. [01Scrape.R](./01Scrape.R) scrapes MLB and team color data, cleans it and saves it.
2. [02Plot.R](./02Plot.R) creates the animated .gif plots.
3. [03Shiny.R](./03Shiny.R) wraps the animated plots in a Shiny app.
4. [Plots](./Plots) contains the plots for the Shiny app.

## Further Information

A detailed write-up of this project can be found here: [https://ryanpapale.github.io/mlb2025](https://ryanpapale.github.io/mlb2025).
