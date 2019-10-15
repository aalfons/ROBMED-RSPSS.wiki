# About ROBMED

The robust bootstrap test ROBMED for mediation analysis is less sensitive to deviations from model assumptions (such as outliers or heavily tailed distributions) than the standard bootstrap test of Preacher & Hayes ([2004](http://dx.doi.org/10.3758/BF03206553), [2008](http://dx.doi.org/10.3758/BRM.40.3.879)).  ROBMED utilizes the robust MM-regression estimator ([Yohai, 1987](https://projecteuclid.org/euclid.aos/1176350366)) instead of the OLS estimator for regression, and runs bootstrap tests with the fast and robust bootstrap methodology ([Salibián-Barrera & Zamar, 2002](https://projecteuclid.org/euclid.aos/1021379865); [Salibián-Barrera & Van Aelst, 2008](https://doi.org/10.1016/j.csda.2008.05.007)).

The SPSS R extension bundle ROBMED links to the R package [robmed](https://github.com/aalfons/robmed).


# Installing the SPSS R extension bundle

Before you can install the extension bundle ROBMED, you need to install [R](https://cran.r-project.org/) and the [R plug-in for SPSS](https://github.com/IBMPredictiveAnalytics/R_Essentials_Statistics/releases).  Make sure that you install the version of R that is required for your version of SPSS.

Afterwards download the file `ROBMED.spe` and store it on your local computer.  You can then install the extension bundle:

1. From the SPSS menu, select **Extensions > Install Local Extension Bundle...**

2. In the **Open an Extension Bundle** dialog, select the file `ROBMED.spe` and click **Open**.


# Using the SPSS R extension bundle

To run the robust boostrap test ROBMED for mediation analysis:

1. From the SPSS menu, select **Analyze > Regression > ROBMED: Robust Mediation Analysis**

2. In the ROBMED dialog, select a numeric **Y variable** (the dependent variable), an **X variable** (the independent variable), and one or more numeric **Mediator(s) (M)** (the hypothesized mediator variables).

3. Optionally, you can select one or more **Covariate(s)** (additional control variables).

4. Click **Run**.
