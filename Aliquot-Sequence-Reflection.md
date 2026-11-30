# Individual Reflection on Mathematical Programming (template)

## Name

[Your name]

## Project topic and Group number

Aliquot Sequences (Group [number])

## How did your group work together? Comment on any parts that went particularly well or particularly badly.

At the start, several of us wrote our own versions of the same functions, so we spent some time duplicating work. Comparing those versions turned out to be one of the most useful parts of working together. We kept the simple divisor-summing method as a check on the faster version, and the two methods agreed for every starting value from 1 to 1,999. We also combined ideas for factorising larger numbers, detecting cycles and caching divisor sums. If I did the project again, I would suggest agreeing on who would develop each part earlier and setting aside time to compare and test our code together.

## Briefly summarise the project.

We used Python to explore sequences formed by repeatedly taking the sum of the proper divisors of a number. We classified starting values below 20,000 according to whether they reached zero, entered a cycle, reached the term limit or exceeded the value limit. For example, the sequence starting at 562 enters the cycle 284 → 220 → 284, which shows why the code checks for any repeated term.
