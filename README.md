# AI/ML Practice

Python practice exercises, kept as Jupyter notebooks. So far there is one notebook, `day1.ipynb`, with the first problem set on Python basics.

## What is in `day1.ipynb`

- Why `0.1 + 0.2 == 0.3` is `False` (floating point precision)
- Convert a number of days into weeks and days
- Sum the digits of a three-digit number
- Convert Celsius to Fahrenheit
- Swap two variables without a temporary variable

## Run it

The notebook uses only the Python standard library.

```bash
git clone https://github.com/palkingshuk/ai-ml-practice.git
cd ai-ml-practice
pip install jupyterlab
jupyter lab day1.ipynb
```

Some cells call `input()`, so run them one at a time and type a value when asked.

## Known issue

The digit-sum exercise is meant to accept only three-digit numbers, but its check also lets `1000` through.
