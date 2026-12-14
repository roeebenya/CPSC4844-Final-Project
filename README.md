
# Treasury Yield Curves

Roee Benya, CPSC 4844, Fall 2026

In this project I look at the shape of Treasury yield curves using bending, persistence and graph diffusion. I compare the different representations using the same classifier and use the standard yield spreads as baselines.

## How to run

I ran the notebook in Google Colab. Open the notebook, run the first code cell, upload the project ZIP when asked and run the remaining cells

To run locally (Python 3.13), install the libraries:

```bash
pip install -r requirements.txt
```

Then run:

```bash
jupyter nbconvert --to notebook --execute "CPSC4844 YieldCurve Project.ipynb" --output executed.ipynb --ExecutePreprocessor.timeout=180
```

I initialize the classifier at zero and use full-batch gradient descent, so there is no random initialization

## Data

I use two datasets from FRED (https://fred.stlouisfed.org/), both included in the data folder

- treasury_yields.csv: DGS3MO, DGS6MO, DGS1, DGS2, DGS3, DGS5 and DGS10
- USREC.csv: recession indicator

The data used in the analysis goes through December 2025. I did not record the original download dates

## Results

Running the notebook saves the plots in the figures folder and the numerical results in the results folder

| Part | Results |
|---|---|
| 2 | Yield curves |
| 3 | Bending |
| 4 | Persistence |
| 5 | Diffusion and scale frequency |
| 7 | Model losses, predictions and convergence |
| 8 | Penalty, iteration and threshold comparisons |
| 9 | Predicted probabilities and monthly data |

Tables 1 and 2 in the report come from model losses.csv and penalty sensitivity.csv respectively.

Figures 1, 2 and 4 come from Parts 2 and 5

Figure 3 is the model schematic drawn in LaTeX.

The final report is in the report folder
