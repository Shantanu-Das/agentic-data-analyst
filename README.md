# Data Analyst Agent

An agent that answers questions about a messy sales CSV by writing and running pandas code.
A second, bigger model checks each answer and can send it back to be fixed.

## How it works

```
question -> coder <-> run_python
              |
              v
           verifier -- pass --> answer
              |
              +------ fail, with a reason --> back to the coder (max 2 times)
```

- The coder (Nemotron 3.5 Lightning 30B) writes pandas code, reads the output and repeats until it has an answer.
- The `run_python` tool runs the code in a separate process with a 10 second timeout and blocks some imports. It is a simple filter, not a real sandbox.
- The verifier (Nemotron 3.5 Super 120B) checks the code for skipped cleaning steps and wrong filters, then replies pass or fail in JSON.
- Both models are called through the NVIDIA API.

## The data

The Superstore sales data has 8,399 order lines from 2009 to 2012. The notebook makes a messy copy with 8,651 rows, and the models only see that one:

- mixed upper case, lower case and extra spaces in `Product Category` and `Region`
- numbers stored as text, like `$1,234.5`, in `Sales`, `Profit` and `Shipping Cost`
- two date formats in `Order Date` and `Ship Date`
- 3% duplicate rows

## Results

There are 50 questions, 25 medium and 25 hard. The correct answers are computed from the clean data, and a number counts as correct within 1%. Single-shot is one call to the coder model without tools.

| Setup | Accuracy | Medium | Hard | Avg tool calls | Avg tokens |
|---|---|---|---|---|---|
| single-shot | 42% | 56% | 28% | 0.0 | 3,544 |
| agent | 58% | 64% | 52% | 5.3 | 19,322 |
| agent + verifier | 76% | 88% | 64% | 6.2 | 35,784 |

```mermaid
xychart-beta
    title "Accuracy vs average tokens per question"
    x-axis ["single-shot (3,544)", "agent (19,322)", "agent + verifier (35,784)"]
    y-axis "accuracy (%)" 0 --> 100
    bar [42, 58, 76]
```

- More tokens gave better answers. The full setup uses about 10 times the tokens of single-shot.
- The verifier's feedback fixed 7 wrong answers and broke none.
- The verifier is not reliable. It passed 7 of the 19 wrong first answers, and 7 of its 19 rejections were for answers that were already right.
- Each setup ran only once. The coder's first answers were right 31 times with the verifier and 29 times without it, so a small part of the gap is chance.

## Failure examples

- Q8, agent: it read only one of the two date formats, lost the other rows and answered 7,075 instead of 7,977.
- Q41, agent + verifier: values like `$1,234.5` were turned into missing values, so it answered 450,723.49 instead of 534,336.80. The verifier passed it.
- Q50, agent + verifier: it filtered on `Technology` without fixing the other spellings and answered -1.93 instead of 0.39. The verifier passed it.

## Setup

Use Python 3.12. Get a free API key at https://build.nvidia.com.

```
pip install -r requirements.txt
cp .env.example .env
```

Put your key in `.env`, then run the notebook:

```
python -m nbconvert --to notebook --execute --inplace data_analyst_agent.ipynb
```
