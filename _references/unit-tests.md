---
week: 3
title: Running and reading unit tests
lang: python
---

A short help sheet for running unit tests and understanding what they tell you.
It applies to [lab 3.3]({{ "exercises/3.3" | relative_url }}), [lab 3.4]({{ "exercises/3.4" | relative_url }}) and the real assessment.
The examples use a made-up *greeting.py* module and its *test_greeting.py* tests.

## Setting up

1. Unzip your files if they came in a zip.
2. In VS Code, choose *File > Open Folder...* and select the folder that contains your test files.
3. Open the terminal with *Terminal > New Terminal*.
   It opens in the folder you have open.
   The prompt (the text before where you type) shows the folder you are in, and the path should **end in the name of your folder**.

> You could use IDLE instead, but you would need to open each file individually with *File -> Open...*.

**Save your files** before running tests.
The tests import the *saved* version of your code, so unsaved changes make no difference.

## Running tests

Replace `test_greeting.py` with your own test file.

| To run... | Type |
|-----------|------|
| the whole file | `python test_greeting.py` |
| one class | `python test_greeting.py TestGreeting` |
| one test | `python test_greeting.py TestGreeting.test_hello` |

Copy the names from the output: in `test_hello (__main__.TestGreeting.test_hello)` the part you need is whatever comes after `__main__.`.
Tests run in alphabetical order (capital letters first), not the order they appear in the file.

> **If you get an error**
>
> The most common problem is that the terminal is in the wrong folder.
> Python then cannot find the test file.
>
> ```plaintext
> python: can't open file '/.../test_greeting.py': [Errno 2] No such file or directory
> ```
>
> 1. **See where you are.** Look at the path in the prompt, or type `pwd` and press *Enter*.
> 2. **Move into your folder** with `cd`. Put the path in quotes, because folder names such as `practice tests` contain a space. From the folder just above it:
>
>    ```bash
>    cd "practice tests"
>    ```
>
>    Otherwise use the full path, for example `cd "C:\Users\yourname\GAMR1520-labs\practice tests"` on Windows or `cd "/Users/yourname/GAMR1520-labs/practice tests"` on a Mac.
> 3. **Check again** with `pwd`, then run the command again.
>
> If python says `python: command not found` (on Windows something like `'python' is not recognized as an internal or external command`), try `python3` instead (usually on a Mac or Linux) or `py` (on Windows), and use that every time you see `python` on this page.
>
> If the tests start but stop immediately with a `ModuleNotFoundError`, the file being tested is missing or misnamed.
> Create it in the same folder as the tests, with exactly the name in the message (`greeting.py`).
> ```plaintext
> ModuleNotFoundError: No module named 'greeting'
> ```
{: #if-you-get-an-error}

## Reading the results

Each test ends up as `ok`, `FAIL` or `ERROR`, and the last line is a summary: `OK` if everything passed, otherwise something like `FAILED (failures=1, errors=2)`.
(If you see a row of `.`, `F` and `E` characters instead, it is the same information in short form.)
The number to watch is the one that goes **down** as you make progress.

A **FAIL** means the test ran, but the answer was wrong.
The last line of the report is an `AssertionError` showing the two values that were compared.
The first is what your code produced, and the second is what the test wanted.

```plaintext
FAIL: test_hello (__main__.TestGreeting.test_hello)
greeting.hello('Ada') should return 'Hello, Ada!'
----------------------------------------------------------------------
Traceback (most recent call last):
  File ".../test_greeting.py", line 11, in test_hello
    self.assertEqual(result, 'Hello, Ada!')
AssertionError: 'Hello Ada' != 'Hello, Ada!'
- Hello Ada
+ Hello, Ada!
?      +    +
```

An **ERROR** means something crashed before the test could finish, so the last line is a different kind of error (`TypeError`, `NameError`, `AttributeError`...).
Both mean "not passing yet".
See [learning from errors]({{ "references/errors" | relative_url }}) for what each kind of error means.

### Finding the line that matters

Read the traceback as described in [learning from errors]({{ "references/errors#start-at-the-end-and-work-backwards" | relative_url }}).
Tracebacks from tests have one extra feature: they pass through the test file as well as your own code.

1. **Read the last line first.** It names the problem.
2. **Work upwards through the `File` lines** to find the lowest one in a file *you* are allowed to edit. That is where to look first.
3. If there is no such line, your code is missing something the test expected, and the test line at the bottom says what it wanted.

```plaintext
Traceback (most recent call last):
  File ".../test_greeting.py", line 10, in test_hello
    result = greeting.hello('Ada')
  File ".../greeting.py", line 2, in hello
    return 'Hello, ' + nme + '!'
NameError: name 'nme' is not defined. Did you mean: 'name'?
```

The last line says `nme` isn't defined.
The lowest line in your own code is *greeting.py*, line 2, so that is the line to fix.
The *test_greeting.py* line just tells you which test was running.

## Reading a test

```python
def test_hello(self):
    """greeting.hello('Ada') should return 'Hello, Ada!'"""
    result = greeting.hello('Ada')
    self.assertEqual(result, 'Hello, Ada!')
```

A test has two parts to read.

1. **The docstring** (text in triple quotes) says in words what is expected. The report only shows its first line, so open the file and read the rest.
2. **The `assert` lines** are the real check.

Translate the test into a plain sentence: *`hello` should return `'Hello, Ada!'` when given `'Ada'`*.
Check three things: the **name** being used, the **arguments** (how many, and which values) and the **expected result** exactly, character by character.
A test using `with self.assertRaises(ValueError):` is saying that the code *should raise* that error.

## The loop

1. **Pick one failing test.** Just one.
2. **Read it** and translate it into a plain sentence.
3. **Make one small change** to your code.
4. **Save** and **run that test again.**
5. **Read the result.** If it is `ok`, pick the next one. If not, read the new report and go back to step 3.

A different error message is often progress: going from a `TypeError` to an `AssertionError` means python is now running your code and it is just returning the wrong thing.
Don't change ten things at once.
You won't know which change helped.

## When you are stuck

- **Re-read the report,** especially the last line. Compare the two values in an `AssertionError` character by character, because spaces, capitals and full stops all count.
- **Read the whole docstring** in the test file, which often has extra clues.
- **Add a temporary `print()`** in your code, then run just that one test. The output appears above the report. Remove it afterwards.
- **Try an idea in the python shell.** Type `python` in the terminal, try an expression such as `'hello world'[:7]`, and type `exit()` to leave.
- **Check your earlier labs** for something similar.
- **Move on.** Tests are independent, so leave a hard one and come back to it.
