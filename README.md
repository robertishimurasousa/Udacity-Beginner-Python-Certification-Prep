# Beginner Python PCEP™ Certification Prep

This repository contains the exercises and completed course project for Beginner Python PCEP™ Certification Prep, Course 2 of Udacity’s AI Programming with Python Nanodegree Program. The course builds the Python skills used in later data analysis and machine learning coursework. [Nanodegree curriculum](https://www.udacity.com/course/ai-programming-python-nanodegree--nd089) · [Course outline](https://www.udacity.com/course/beginner-python-pcep-certification-prep--cd13568)

## Lessons and exercises

| Lesson | What you practice |
| --- | --- |
| [1. Python Programming Fundamentals](Exercises/L1-Python%20Programming%20Fundamentals/) | Jupyter, variables, basic types, and introductory Python code |
| [2. Python Boolean Logic and Numeric Operators](Exercises/L2-Python%20Boolean%20Logic%20and%20Numeric%20Operators/) | String and arithmetic operations, comparisons, and type conversions |
| [3. Python Control Flow and Loops](Exercises/L3-Python%20Control%20Flow%20and%20Loops/) | Loops, `range()`, `break`, and `continue` |
| [4. Python Data Structures](Exercises/L4-Python%20Data%20Structures/) | Lists, tuples, indexing, slicing, and string methods |
| [5. Python Functions](Exercises/L5-Python%20Functions/) | Parameters, default values, return values, and generators |
| [6. Python Exceptions](Exercises/L6-Python%20Exceptions/) | Handling and propagating exceptions with `try` and `except` |

Start with an `Exercise1.ipynb` or `Exercise2.ipynb` notebook and run its cells in order. Use the matching `_Solutions.ipynb` notebook to compare your work.

## Run the notebooks locally

The lesson exercises use Python’s standard library. For an environment that also runs the assessed project, use Python 3.12. From the repository root on macOS or Linux, create and activate the project environment and install the repository requirements.

```sh
python3.12 -m venv .venv/pcep
source .venv/pcep/bin/activate
python -m pip install -r requirements.txt
```

To open the notebooks in Jupyter, run `python -m notebook` from the repository root with the environment active. [First exercise](Exercises/L1-Python%20Programming%20Fundamentals/Exercise1.ipynb)

In PyCharm, set the project interpreter to `.venv/pcep/bin/python` so the editor can resolve the same packages the notebook uses. Register the environment as a Jupyter kernel, then select **Python 3.12 (Udacity PCEP)** in the notebook.

```sh
python -m pip install pandas-stubs==2.3.3.260113
python -m ipykernel install --user --name udacity-pcep-py312 --display-name "Python 3.12 (Udacity PCEP)"
```

## Assessed project

**A Data-Driven Approach to AI and Python** streams the first 100 Electronics reviews and the first 100 product metadata records from Amazon Reviews 2023. It uses pandas to select products with a title, a numeric price, and an average rating of at least 4.5. The cleaned sample contains 21 products, 12 of which appear in the dashboard for products rated 4.7 or higher. [Project notebook](Project/Udacity%20-%20PCEP%20Project.ipynb) · [Dataset revision used by the notebook](https://huggingface.co/datasets/McAuley-Lab/Amazon-Reviews-2023/tree/2b6d039ed471f2ba5fd2acb718bf33b0a7e5598e)

Run the notebook from top to bottom with `Project/` as its working directory so it writes the exports and reflection file beside the notebook. Part 1 verifies the Python and Jupyter versions and installs `datasets`, `pandas`, `matplotlib`, `seaborn`, and `pyarrow` in the selected environment. The setup pins `datasets==2.21.0` to support the Hugging Face dataset script used by the course. [Hugging Face release notes](https://github.com/huggingface/datasets/releases/tag/4.0.0)

The classroom rubric calls for four files.

| File | Contents |
| --- | --- |
| [Udacity - PCEP Project.ipynb](Project/Udacity%20-%20PCEP%20Project.ipynb) | Executed notebook with saved cell outputs, figures, and dashboard |
| [user_inputs.txt](Project/user_inputs.txt) | Answers to all seven reflection questions |
| [top_products.csv](Project/top_products.csv) | Cleaned product titles, average ratings, and prices |
| [top_products.parquet](Project/top_products.parquet) | The same product data in Parquet format |

## Security and license

Use the private reporting process for repository security issues. [Security policy](SECURITY.md)

See the repository license for the terms that apply to Udacity educational content. [License](LICENSE.txt)
