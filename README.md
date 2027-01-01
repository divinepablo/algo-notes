# algo-notes

Jupyter notebooks and Python scripts for algorithm experiments.

## Contents

- **`sorting.ipynb`**: times merge sort, bubble sort and quick sort on the same random list and plots the results.
- **`maze.py`**: generates a maze with a recursive depth-first search over a grid, then saves it as `maze.png`. `maze.ipynb` is the notebook version.
- **`requirements.txt`**: the pinned Python packages, including `numpy`, `matplotlib`, `pandas` and `ipykernel`.
- `maze.png` and `test.png`: sample outputs.

## Running

```sh
pip install -r requirements.txt
python maze.py   # writes maze.png
```

Open `sorting.ipynb` or `maze.ipynb` in Jupyter to run the notebooks.
