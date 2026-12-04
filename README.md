# Sensor Technology Labs

Python notebooks for STB600 at University West. Lab 1 covered environment setup.

| Lab | Topic | Study guide |
| --- | --- | --- |
| [Lab 2 notebook](lab-02/lab-02.ipynb) | Intensity transformations and spatial filtering | [Lab 2 PDF](docs/lab-02-guide.pdf) |
| [Lab 3](lab-03/) | Upcoming | |

## Run Lab 2 in VS Code

If you already have the project’s `.venv`, select it in VS Code. For a fresh setup, run the following in PowerShell from the repository folder.

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
```

For a fresh clone, extract the three TIFF files from the course archive `computer_lab2.zip`. Place `img.tif`, `gaussianNoiseImg.tif`, and `peppersaltImg.tif` directly inside `lab-02/`, beside the notebook.

Open `lab-02/lab-02.ipynb` in VS Code with the Python and Jupyter extensions installed. Choose **Select Kernel**, select the repository’s `.venv` Python, and click **Run All**. Use `lab-02` as the notebook’s working directory so it can find the TIFFs. The notebook displays the three inputs, works through negative, log and gamma transformations, and compares average, Gaussian and median filters.

The [Lab 2 PDF](docs/lab-02-guide.pdf) walks through the tasks, the concepts and worked examples. It includes matching image crops and the full RMSE comparison. On these inputs, the 3 × 3 median had the lowest measured RMSE for both noise types, reducing Gaussian noise error from 1.638 to 1.489 and salt-and-pepper noise error from 15.992 to 1.500.

The exercises and input images come from the STB600 Lab 2 handout by Atieh Sahraeidolatkhaneh and Yongcui Mi.

## Documentation for future labs

- Keep one clear, runnable notebook per lab. State the goal, required inputs, environment and run order.
- Write a companion PDF that explains what to do, how the methods work, and how to interpret the results. Use plain language, worked examples and analogies where they clarify an idea.
- Run all notebook cells with the project environment and the intended inputs. Base the guide’s figures, tables and conclusions on the verified run.
- Link the notebook and guide in the lab table above.
