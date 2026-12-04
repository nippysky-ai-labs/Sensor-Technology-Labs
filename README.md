# Sensor Technology Labs

Python notebooks for STB600 at University West. Lab 1 covered environment setup.

| Lab | Topic |
| --- | --- |
| [Lab 2](lab-02/lab-02.ipynb) | Intensity transformations and spatial filtering |
| [Lab 3](lab-03/) | Upcoming |

## Run Lab 2 in VS Code

From the repository folder in PowerShell, create the Python 3.13 environment and install the dependencies.

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
```

For a fresh clone, extract the three TIFF files from the course archive `computer_lab2.zip`. Place `img.tif`, `gaussianNoiseImg.tif`, and `peppersaltImg.tif` directly inside `lab-02/`, beside the notebook.

Open `lab-02/lab-02.ipynb` in VS Code with the Python and Jupyter extensions installed. Choose **Select Kernel**, select the repository's `.venv` Python, and click **Run All**. The first figure shows the clean grayscale image. Later cells compare brightness transformations and measure filtering error against the clean reference.

The exercises and input images come from the STB600 Lab 2 handout by Atieh Sahraeidolatkhaneh and Yongcui Mi.
