# Railway-Monitoring

Workspace and notebook (`CIEM2008_case_study_v2025.ipynb`) for railway monitoring data analysis, signal processing, prediction, and coupling Python with a local MATLAB finite element (FE) model (`TRACK_v3.0`).

**Repository:** https://github.com/PedroConti0/Railway-Monitoring

> **Note on `TRACK_v3.0`:** Because `TRACK_v3.0` is excluded from this GitHub repository (rather than committed as a nested gitlink/submodule), place your local `TRACK_v3.0` folder inside the `Railway-Monitoring` working directory before running the notebook.

## Step-by-Step Setup Before Running the Notebook

### Step 1: Create and Activate the Conda Environment

Open Windows Terminal (PowerShell) or Anaconda Prompt and create a Conda environment using at least Python 3.10 (a well-supported release such as Python 3.12 provides active support and broad package compatibility):

```powershell
conda create --name Railway_Monitoring python=3.12
conda activate Railway_Monitoring
python --version
```

Confirm that the target Python executable exists at:

```text
c:\Users\[user]\tudelft-conda\envs\Railway_Monitoring\python.exe
```
This can be done by running the first cell in `CIEM2008_case_study_v2025.ipynb`. This will tell you the path of your newly created conda environment. Use this path for all subsequent environment calls.

### Step 2: Install Python Packages Directly into the Environment Executable

To ensure packages install into `envs\Railway_Monitoring` rather than the `base` Conda environment, invoke `c:\Users\[user]\tudelft-conda\envs\Railway_Monitoring\python.exe -m pip` directly.

Install the core data analysis, signal processing, and prediction stack:

```powershell
c:\Users\[user]\tudelft-conda\envs\Railway_Monitoring\python.exe -m pip install numpy pandas scipy matplotlib scikit-learn
```

Install optional visualization, time-series/signal, gradient boosting, and Jupyter kernel packages as needed:

```powershell
c:\Users\[user]\tudelft-conda\envs\Railway_Monitoring\python.exe -m pip install seaborn plotly PyWavelets statsmodels xgboost lightgbm ipykernel
```

Verify that the core packages import cleanly in that executable:

```powershell
c:\Users\[user]\tudelft-conda\envs\Railway_Monitoring\python.exe -c "import sys, numpy, pandas, scipy, matplotlib, sklearn; print(sys.executable); print('Core packages ready')"
```

### Step 3: Install the MATLAB Engine API for Python

Install `matlabengine` directly into `c:\Users\[user]\tudelft-conda\envs\Railway_Monitoring\python.exe` (rather than running `python setup.py install` inside MATLAB):

```powershell
c:\Users\[user]\tudelft-conda\envs\Railway_Monitoring\python.exe -m pip install matlabengine
```

Test starting and stopping MATLAB from Python:

```powershell
c:\Users\[user]\tudelft-conda\envs\Railway_Monitoring\python.exe -c "import matlab.engine; eng = matlab.engine.start_matlab(); print(eng.isprime(37)); eng.quit()"
```
### Step 4: Address MATLAB Toolbox Dependencies (`movavg`)

Calling `CEGM2008_function` (invoked from `dynamic_main_CEGM2008.m`) can fail at line 69 of `CEGM2008_function.m` with `Undefined function 'movavg'` if **Financial Toolbox** is not installed or licensed in your MATLAB installation. Before running the full FE model:

* Install **Financial Toolbox** via MATLAB's **Add-On Explorer** (**Home** -> **Add-Ons**) or by re-running the **MathWorks Installer** on your existing MATLAB installation, if your license covers it.
* If Financial Toolbox is not available on your license, inspect how `movavg` is called around line 69 of `CEGM2008_function.m` and replace or compute the moving average appropriately (for example, evaluating whether a built-in function or Python/NumPy/pandas calculation fits your workflow).
* 
### Step 5: Register the Jupyter Kernel

When running code for the first time in the new environment, VS Code will prompt you to register the Jupyter Kernel

### Step 6: Clean Up the MATLAB Session After Running Code

Call `eng.quit()` when you finish using the MATLAB engine in a script or notebook session so background MATLAB processes do not remain running.
