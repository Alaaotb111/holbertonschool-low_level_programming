# Green Efficiency Analysis
## Measurement Methodology
All three programs were compiled with gcc using the required flags (all
warnings enabled, warnings treated as errors, pedantic mode and the c99
standard) and executed in the same sandbox environment. Timing was done
inside each program with clock() from time.h, and every difference of
clock ticks was converted to seconds by dividing by CLOCKS_PER_SEC.
Because clock() measures processor time used by the process, the results
are not affected by waiting time in the terminal.
The baseline program (baseline_loop.c) was run three consecutive times.
The comparison program (comparison_algorithms.c) was also run three
times, and an average was computed for each implementation. In
instrumentation_lab.c, I placed one clock() call before build_dataset(),
one between each phase, and one after reduce_checksum(). This way the
three phases are measured back to back with no gap, and TOTAL covers
exactly the same span as the three phases together. The instrumented
program was run three times and the values below are averages.
## Observed Performance Differences
The baseline loop of 100000000 iterations took 0.229347, 0.229893 and 0.232115 seconds,
an average of 0.230452 seconds. The values are close but not identical,
which shows that the same deterministic work does not always take
exactly the same time.
In the comparison program, the naive version recounts the array from the
start for every index, so it performs about 1.25 billion checks instead
of 50000. This is visible in the outputs: the naive result was 625025000,
because it counts the even values of every prefix again, while the
single-pass result was 25000. The naive algorithm took 2.796754 seconds on
average, while the single-pass algorithm took 0.000110 seconds. The naive
implementation was therefore about 25425 times slower.
In the instrumented program, TOTAL was 0.000796 seconds, with BUILD_DATA at
0.000295 seconds, PROCESS at 0.000355 seconds and REDUCE at 0.000146 seconds. TOTAL is
greater than or equal to every phase, and the three phases are all very
short because each one is a single pass over 50000 values.
## Relation Between Runtime and Energy Consumption
Energy used by a processor is roughly its power multiplied by the time
it stays busy. In these programs the CPU is fully busy during the
measured sections, so a longer runtime means more energy for the same
useful result. The naive algorithm kept the CPU busy for 2.796754 seconds
to produce a count that the single-pass version produced in 0.000110
seconds. Under the assumption of similar power draw, the naive version
would consume roughly 25425 times more energy for this task. Reducing
wasted computation is therefore the most direct way to make this code
greener.
## Limitations of the Experiment
Energy was not measured directly; it is only estimated from runtime, so
the power draw assumption may not hold exactly. Only three runs were
done for each program, which is a small sample. The sandbox may share
its CPU with other workloads, which explains part of the variation
between runs. Finally, clock() has limited resolution, so the very small
times of the single-pass algorithm and of the instrumented phases are
less precise than the long naive time.
## Practical Engineering Takeaway
The largest gain in this experiment came from choosing a better
algorithm, not from tuning small details. Removing the repeated inner
loop changed the runtime from 2.796754 seconds to 0.000110 seconds. Before
optimizing, engineers should measure each phase consistently, find where
the time is actually spent, and remove repeated work first, because
saving CPU time also saves energy.
