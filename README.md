# Timing a Sum of N Numbers to Choose a Reliable Trial Count

## Objective
This project measures how long a Python program takes to add a large list of numbers, then uses those timings to find out how many trials are needed before the average result can be trusted. I built timing and analysis libraries, ran repeated experiments, and graphed the results to confirm the algorithm's order of growth. Timing experiments like these are common in performance testing, and they show why one slow run or one background process can change a result. Choosing a trial count based on the data helps make any performance claim more reliable.

## Skills Learned
- Measuring the running time of a Python program with a stopwatch class
- Using minimum, maximum, mean, and confidence interval values to compare experiment groups
- Choosing between average and median when only a few values are available
- Comparing trial counts to find the most stable result
- Measuring how run time grows as the input size grows
- Using an R^2 value and a trendline to judge how close the growth is to a straight line

## Tools Used
- Python 3.13.14
- IDLE, used to run the timing tests and view the results
- Microsoft Excel, used to build the graph and trendline
- Claude and ChatGPT, used for requirements planning, debugging, and fixing syntax and spelling errors, with my own review of every change

## Steps

### Part 1: SumNTimeTest Execution
I ran SumNTimeTest five times. Each run adds the first one billion integers as a double and prints the time in milliseconds. The first run is shown below.

![Ref 1: IDLE Shell output from SumNTimeTest, showing the sum result and a time of 35349.89979999885 milliseconds for the first run.](images/ref1.png)
*Ref 1: IDLE Shell output from SumNTimeTest, showing the sum result and a time of 35349.89979999885 milliseconds for the first run.*

The five runs took between 34669.75 and 35349.90 milliseconds. The average was 34922.60 ms and the median was 34822.71 ms. The two values were about 100 ms apart, so the runs were consistent. With only five values, I would still trust the median more, because one unusually fast or slow run can pull the average away from the typical result.

### Part 2: Trial Experiment
I ran SumNTimeAnalysis to find out how many trials I need before the average becomes reliable. It ran the algorithm 11, 21, 31, 41, and 51 times and printed the minimum, maximum, mean, and 99.9% confidence interval for each group. I used 10,000,000 integers instead of one billion, because one billion took about a minute per run and my laptop crashed. Because every group used the same N, the trial counts can still be compared fairly.

![Ref 2: IDLE Shell output from SumNTimeAnalysis, showing the minimum, maximum, mean, and confidence interval for trial counts of 11, 21, 31, 41, and 51 at N equals 10,000,000.](images/ref2.png)
*Ref 2: IDLE Shell output from SumNTimeAnalysis, showing the minimum, maximum, mean, and confidence interval for trial counts of 11, 21, 31, 41, and 51 at N equals 10,000,000.*

The 41-trial group had the tightest confidence interval, only 1.9 ms wide, from 341.8 to 343.7. The 31-trial and 51-trial groups had the widest intervals. Both had one spike, up to 368 ms and 376 ms, while every other group stayed under 350 ms. That spike was most likely a background process interrupting the run, not a problem with the code. I used 41 trials for the growth experiment because it avoided that problem.

### Part 3: Growth Experiment
I kept the trial count at 41 and increased N from 10 million to 100 million in steps of 10 million. I stopped at 100 million instead of one billion because larger values would have crashed my laptop or taken more than three hours.

![Ref 3: IDLE Shell output from the growth experiment, showing the minimum, maximum, mean, and confidence interval for N from 10,000,000 to 100,000,000 with 41 trials each.](images/ref3.png)
*Ref 3: IDLE Shell output from the growth experiment, showing the minimum, maximum, mean, and confidence interval for N from 10,000,000 to 100,000,000 with 41 trials each.*

The mean time was 367.5 ms at N equals 10 million and 3717.4 ms at N equals 100 million, which is about 10.1 times larger. When N doubled from 10 million to 20 million, the mean went from 367.5 ms to 738.3 ms, almost exactly double.

### Part 4: Order of Growth
The algorithm has one loop that runs from 1 to N and does the same small amount of work each time, so the total time should increase in step with N. This is linear growth, or O(N). My chart supports this, with a linear trendline that has an R^2 of 0.9999. The line increases by about 372.6 ms for every 10 million values added. This matches the theoretical expectation. The fit was very clean, which told me the algorithm behaved the way the theory predicted.

### Part 5: Reflection
I learned that a program with no visible output is not always broken, because it may be doing a lot of slow work. I also learned that more trials do not automatically produce a tighter interval, since one interrupted run can affect a whole group. I used AI to find missing pieces in my code and fix errors, but I ran every experiment myself, chose the reduced N range, and wrote my own comments.
