# Ex.No. 6 -- AI-Assisted Programming and Debugging

**Date:** 05.12.2026

**Register No.:** 212224040018

## Aim

To generate Python code using AI assistance, test the generated programs, identify possible errors, improve the prompts, and analyse the quality of the resulting code.

## AI Tools Required

-   ChatGPT
-   Python 3.x
-   Python IDLE / VS Code / Google Colab (any one)

## Explanation

AI-assisted programming uses artificial intelligence tools to help
generate, explain, test, debug, and optimise computer programs.

In this experiment, a simple prompt is first given to an AI tool to
generate a Python program. The generated code is then examined and
executed. A second, more specific prompt is used to improve the code by
stating the expected behaviour and adding requirements.

The two code versions are compared based on correctness, clarity, input
handling, and error prevention. The same approach can also be extended
to C and Java.

## Problem Selected

**Student Marks Average Calculation**

Write a program that accepts the number of marks, reads the marks, and
calculates the average.

## Prompt 1 -- Simple Prompt

> Write a Python program to calculate the average of student marks.

### AI-Generated Code -- First Attempt

``` python
n = int(input("Enter the number of subjects: "))

total = 0

for i in range(n):
    mark = float(input(f"Enter mark {i + 1}: "))
    total += mark

average = total / n

print("Total Marks:", total)
print("Average Marks:", average)
```

### Input / Execution

``` text
Enter the number of marks: 3
Enter mark 1: 80
Enter mark 2: 90
Enter mark 3: 70
```

**Expected calculation:**

-   Total marks = 80 + 90 + 70 = 240
-   Average = 240 / 3 = 80

**Observation:** The first program calculates the total and average.
However, it does not check whether the number of marks is greater than
zero. If the user enters `0`, the program attempts to divide by zero.
The input prompt also says "subjects" while the recorded execution uses
"marks".

## Prompt 2 -- Improved Prompt

> The previous code needs better input handling and a clear output
> format. Modify the Python program to calculate the average of student
> marks. For the input marks 80, 90, and 70, the expected output should
> be `Average: 80.00`. Ensure the program handles different numbers of
> marks correctly and avoids division-by-zero errors. If no marks are
> entered, display an appropriate message.

### AI-Generated Code -- Improved Version

``` python
n = int(input("Enter the number of marks: "))

if n > 0:
    marks = []

    for i in range(n):
        mark = float(input(f"Enter mark {i + 1}: "))
        marks.append(mark)

    average = sum(marks) / len(marks)

    print(f"Average: {average:.2f}")

else:
    print("No marks available")
```

### Input / Execution

``` text
Enter the number of marks: 3
Enter mark 1: 80
Enter mark 2: 90
Enter mark 3: 70
```

**Expected output:**

``` text
Average: 80.00
```

**Observation:** The improved program checks whether the number of marks
is positive before calculating the average. It uses a list to store the
marks and formats the average to two decimal places. When the number of
marks is zero or negative, it displays an appropriate message instead of
attempting division.

## Comparison of the Two Prompts

| Criteria               | Prompt 1 – Simple Prompt                               | Prompt 2 – Improved Prompt                                  |
|:-----------------------|:-------------------------------------------------------|:------------------------------------------------------------|
| Prompt detail          | Basic requirement only                                 | Specifies expected behaviour and edge case                  |
| Total calculation      | Calculates total                                       | Not required in displayed output                            |
| Average calculation    | Yes                                                    | Yes                                                         |
| Zero-input handling    | Not handled                                            | Handled                                                     |
| Output formatting      | Default numeric format                                 | Two decimal places                                          |
| Code structure         | Uses a running total                                   | Stores marks in a list                                      |
| Overall observation    | Meets the basic requirement for positive input         | Includes additional input validation and clearer output formatting |

## Debugging and Code Quality Analysis

1.  **First version:** The program works for a positive number of marks,
    but entering zero causes a division-by-zero error.
2.  **Improved version:** The program checks `n > 0` before calculating
    the average, preventing division by zero when no marks are entered.
3.  **Prompt improvement:** Specifying the expected output and
    zero-input behaviour gives the AI clearer requirements.
4.  **Further testing:** Test with one mark, multiple marks, zero marks,
    and a negative number of marks. Also consider non-numeric input and
    marks outside the valid range.

**Note:** The improved version handles zero and negative counts, but it
does not yet validate non-numeric input or enforce a mark range such as
0--100.

## Time and Space Complexity

Let `n` be the number of marks.

| Version          | Time Complexity | Auxiliary Space Complexity |
|:-----------------|:---------------:|:--------------------------:|
| First version    | O(n)            | O(1)                       |
| Improved version | O(n)            | O(n)                       |

The first version uses a running total and does not store all marks. The
improved version stores the marks in a list, so its auxiliary space
grows linearly with the number of marks.

## Unit Test Cases

| Test case | Number of marks | Marks         | Expected result    |
|:---------:|:---------------:|:--------------|:-------------------|
| 1         | 3               | 80, 90, 70    | Average: 80.00     |
| 2         | 1               | 75            | Average: 75.00     |
| 3         | 4               | 60, 70, 80, 90 | Average: 75.00    |
| 4         | 0               | None          | No marks available |
| 5         | -2              | None          | No marks available |

## Conclusion

The experiment demonstrates how an AI-generated program can be improved
through iterative prompting. The first simple prompt generated a program
that calculated the total and average for positive input values. The
improved prompt specified the expected output, formatting, and
zero-input handling, resulting in a more robust version.

This shows that providing clear requirements and expected behaviour can
improve AI-generated code. However, the generated program must still be
executed and tested to verify its correctness.

## Result

The Python program for calculating student marks average was generated
using AI with a simple prompt and then improved using a more specific
prompt. The two versions were compared, and the importance of clear
prompting, input validation, and testing in AI-assisted programming was
analysed successfully.
