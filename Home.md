# Benchmarks

## 8-core, 16-thread Xeon

### Baseline with `domainslib`

#### Without cutoff

```sh
$ P=fib_par.exe; N=37; hyperfine --warmup 1 --shell none "$P 1 $N" "$P 2 $N" "$P 4 $N" "$P 8 $N" "$P 16 $N"
Benchmark 1: fib_par.exe 1 37
  Time (mean ± σ):     17.920 s ±  0.311 s    [User: 17.919 s, System: 0.001 s]
  Range (min … max):   17.497 s … 18.444 s    10 runs

Benchmark 2: fib_par.exe 2 37
  Time (mean ± σ):     12.365 s ±  0.599 s    [User: 24.722 s, System: 0.004 s]
  Range (min … max):   11.551 s … 13.311 s    10 runs

Benchmark 3: fib_par.exe 4 37
  Time (mean ± σ):      9.180 s ±  0.618 s    [User: 36.700 s, System: 0.009 s]
  Range (min … max):    8.033 s …  9.905 s    10 runs

Benchmark 4: fib_par.exe 8 37
  Time (mean ± σ):      8.915 s ±  0.703 s    [User: 71.262 s, System: 0.020 s]
  Range (min … max):    7.365 s …  9.850 s    10 runs

Benchmark 5: fib_par.exe 16 37
  Time (mean ± σ):     22.563 s ±  0.184 s    [User: 289.568 s, System: 0.062 s]
  Range (min … max):   22.268 s … 22.841 s    10 runs

Summary
  'fib_par.exe 8 37' ran
    1.03 ± 0.11 times faster than 'fib_par.exe 4 37'
    1.39 ± 0.13 times faster than 'fib_par.exe 2 37'
    2.01 ± 0.16 times faster than 'fib_par.exe 1 37'
    2.53 ± 0.20 times faster than 'fib_par.exe 16 37'
```

#### With cutoff

```sh
$ P=fib_par_cutoff.exe; N="43 20"; hyperfine --warmup 1 --shell none "$P 1 $N" "$P 2 $N" "$P 4 $N" "$P 8 $N" "$P 16 $N"
Benchmark 1: fib_par_cutoff.exe 1 43 20
  Time (mean ± σ):      4.118 s ±  0.002 s    [User: 4.116 s, System: 0.002 s]
  Range (min … max):    4.114 s …  4.122 s    10 runs

Benchmark 2: fib_par_cutoff.exe 2 43 20
  Time (mean ± σ):      2.067 s ±  0.002 s    [User: 4.128 s, System: 0.003 s]
  Range (min … max):    2.064 s …  2.069 s    10 runs

Benchmark 3: fib_par_cutoff.exe 4 43 20
  Time (mean ± σ):      1.036 s ±  0.001 s    [User: 4.131 s, System: 0.005 s]
  Range (min … max):    1.035 s …  1.038 s    10 runs

  Warning: The first benchmarking run for this command was significantly slower than the rest (1.038 s). This could be caused by (filesystem) caches that were not filled until after the first run. You should consider using the '--warmup' option to fill those caches before the actual benchmark. Alternatively, use the '--prepare' option to clear the caches before each timing run.

Benchmark 4: fib_par_cutoff.exe 8 43 20
  Time (mean ± σ):     536.9 ms ±  15.3 ms    [User: 4250.3 ms, System: 14.8 ms]
  Range (min … max):   525.1 ms … 564.0 ms    10 runs

Benchmark 5: fib_par_cutoff.exe 16 43 20
  Time (mean ± σ):     456.8 ms ±  11.7 ms    [User: 5763.9 ms, System: 21.9 ms]
  Range (min … max):   439.7 ms … 475.6 ms    10 runs

Summary
  'fib_par_cutoff.exe 16 43 20' ran
    1.18 ± 0.05 times faster than 'fib_par_cutoff.exe 8 43 20'
    2.27 ± 0.06 times faster than 'fib_par_cutoff.exe 4 43 20'
    4.52 ± 0.12 times faster than 'fib_par_cutoff.exe 2 43 20'
    9.02 ± 0.23 times faster than 'fib_par_cutoff.exe 1 43 20'
```

### Using `par-ml`

#### Using `main` DCYL work-stealing

##### Using `par` without cutoff

```sh
$ P=FibPar.exe; N=37; hyperfine --warmup 1 --shell none "$P --num-workers=1 $N" "$P --num-workers=2 $N" "$P --num-workers=4 $N" "$P --num-workers=8 $N" "$P --num-workers=16 $N"
Benchmark 1: FibPar.exe --num-workers=1 37
  Time (mean ± σ):      2.900 s ±  0.020 s    [User: 2.898 s, System: 0.002 s]
  Range (min … max):    2.880 s …  2.947 s    10 runs

Benchmark 2: FibPar.exe --num-workers=2 37
  Time (mean ± σ):      1.853 s ±  0.045 s    [User: 3.701 s, System: 0.003 s]
  Range (min … max):    1.829 s …  1.979 s    10 runs

  Warning: Statistical outliers were detected. Consider re-running this benchmark on a quiet PC without any interferences from other programs. It might help to use the '--warmup' or '--prepare' options.

Benchmark 3: FibPar.exe --num-workers=4 37
  Time (mean ± σ):      1.011 s ±  0.012 s    [User: 3.993 s, System: 0.015 s]
  Range (min … max):    0.999 s …  1.040 s    10 runs

Benchmark 4: FibPar.exe --num-workers=8 37
  Time (mean ± σ):     599.8 ms ±  38.4 ms    [User: 4688.9 ms, System: 19.2 ms]
  Range (min … max):   557.5 ms … 658.3 ms    10 runs

Benchmark 5: FibPar.exe --num-workers=16 37
  Time (mean ± σ):     520.7 ms ±  59.0 ms    [User: 6547.6 ms, System: 31.6 ms]
  Range (min … max):   494.2 ms … 687.6 ms    10 runs

  Warning: Statistical outliers were detected. Consider re-running this benchmark on a quiet PC without any interferences from other programs. It might help to use the '--warmup' or '--prepare' options.

Summary
  'FibPar.exe --num-workers=16 37' ran
    1.15 ± 0.15 times faster than 'FibPar.exe --num-workers=8 37'
    1.94 ± 0.22 times faster than 'FibPar.exe --num-workers=4 37'
    3.56 ± 0.41 times faster than 'FibPar.exe --num-workers=2 37'
    5.57 ± 0.63 times faster than 'FibPar.exe --num-workers=1 37'
```

##### Using `par` with cutoff

```sh
$ P=FibParCutoff.exe; N="43 20"; hyperfine --warmup 1 --shell none "$P --num-workers=1 $N" "$P --num-workers=2 $N" "$P --num-workers=4 $N" "$P --num-workers=8 $N" "$P --num-workers=16 $N"
Benchmark 1: FibParCutoff.exe --num-workers=1 43 20
  Time (mean ± σ):      4.209 s ±  0.002 s    [User: 4.205 s, System: 0.003 s]
  Range (min … max):    4.207 s …  4.212 s    10 runs

Benchmark 2: FibParCutoff.exe --num-workers=2 43 20
  Time (mean ± σ):      2.108 s ±  0.001 s    [User: 4.212 s, System: 0.002 s]
  Range (min … max):    2.107 s …  2.110 s    10 runs

Benchmark 3: FibParCutoff.exe --num-workers=4 43 20
  Time (mean ± σ):      1.056 s ±  0.002 s    [User: 4.210 s, System: 0.008 s]
  Range (min … max):    1.056 s …  1.062 s    10 runs

  Warning: Statistical outliers were detected. Consider re-running this benchmark on a quiet PC without any interferences from other programs. It might help to use the '--warmup' or '--prepare' options.

Benchmark 4: FibParCutoff.exe --num-workers=8 43 20
  Time (mean ± σ):     551.1 ms ±  18.8 ms    [User: 4380.3 ms, System: 4.0 ms]
  Range (min … max):   530.1 ms … 572.3 ms    10 runs

Benchmark 5: FibParCutoff.exe --num-workers=16 43 20
  Time (mean ± σ):     414.5 ms ±   2.1 ms    [User: 5284.2 ms, System: 11.6 ms]
  Range (min … max):   412.2 ms … 419.5 ms    10 runs

Summary
  'FibParCutoff.exe --num-workers=16 43 20' ran
    1.33 ± 0.05 times faster than 'FibParCutoff.exe --num-workers=8 43 20'
    2.55 ± 0.01 times faster than 'FibParCutoff.exe --num-workers=4 43 20'
    5.09 ± 0.03 times faster than 'FibParCutoff.exe --num-workers=2 43 20'
   10.15 ± 0.05 times faster than 'FibParCutoff.exe --num-workers=1 43 20'
```

#### Using `linked-work-stealing`

##### Using `par` without cutoff

```sh
$ P=FibPar.exe; N=37; hyperfine --warmup 1 --shell none "$P --num-workers=1 $N" "$P --num-workers=2 $N" "$P --num-workers=4 $N" "$P --num-workers=8 $N" "$P --num-workers=16 $N"
Benchmark 1: FibPar.exe --num-workers=1 37
  Time (mean ± σ):      1.835 s ±  0.006 s    [User: 1.833 s, System: 0.002 s]
  Range (min … max):    1.825 s …  1.842 s    10 runs

Benchmark 2: FibPar.exe --num-workers=2 37
  Time (mean ± σ):      1.485 s ±  0.012 s    [User: 2.965 s, System: 0.002 s]
  Range (min … max):    1.468 s …  1.510 s    10 runs

Benchmark 3: FibPar.exe --num-workers=4 37
  Time (mean ± σ):     837.3 ms ±  23.9 ms    [User: 3328.0 ms, System: 12.0 ms]
  Range (min … max):   799.6 ms … 867.3 ms    10 runs

Benchmark 4: FibPar.exe --num-workers=8 37
  Time (mean ± σ):     509.6 ms ±  22.2 ms    [User: 4022.7 ms, System: 23.6 ms]
  Range (min … max):   480.8 ms … 545.5 ms    10 runs

Benchmark 5: FibPar.exe --num-workers=16 37
  Time (mean ± σ):     417.1 ms ±  34.7 ms    [User: 5246.7 ms, System: 66.2 ms]
  Range (min … max):   380.7 ms … 474.6 ms    10 runs

Summary
  'FibPar.exe --num-workers=16 37' ran
    1.22 ± 0.11 times faster than 'FibPar.exe --num-workers=8 37'
    2.01 ± 0.18 times faster than 'FibPar.exe --num-workers=4 37'
    3.56 ± 0.30 times faster than 'FibPar.exe --num-workers=2 37'
    4.40 ± 0.37 times faster than 'FibPar.exe --num-workers=1 37'
```

##### Using `par` with cutoff

```sh
$ P=FibParCutoff.exe; N="43 20"; hyperfine --warmup 1 --shell none "$P --num-workers=1 $N" "$P --num-workers=2 $N" "$P --num-workers=4 $N" "$P --num-workers=8 $N" "$P --num-workers=16 $N"
Benchmark 1: FibParCutoff.exe --num-workers=1 43 20
  Time (mean ± σ):      4.169 s ±  0.002 s    [User: 4.167 s, System: 0.002 s]
  Range (min … max):    4.167 s …  4.173 s    10 runs

Benchmark 2: FibParCutoff.exe --num-workers=2 43 20
  Time (mean ± σ):      2.088 s ±  0.002 s    [User: 4.170 s, System: 0.004 s]
  Range (min … max):    2.087 s …  2.093 s    10 runs

Benchmark 3: FibParCutoff.exe --num-workers=4 43 20
  Time (mean ± σ):      1.048 s ±  0.001 s    [User: 4.177 s, System: 0.006 s]
  Range (min … max):    1.047 s …  1.050 s    10 runs

Benchmark 4: FibParCutoff.exe --num-workers=8 43 20
  Time (mean ± σ):     548.2 ms ±  20.2 ms    [User: 4348.5 ms, System: 11.6 ms]
  Range (min … max):   526.3 ms … 572.0 ms    10 runs

Benchmark 5: FibParCutoff.exe --num-workers=16 43 20
  Time (mean ± σ):     415.8 ms ±   5.2 ms    [User: 5312.7 ms, System: 8.0 ms]
  Range (min … max):   412.2 ms … 430.2 ms    10 runs

  Warning: Statistical outliers were detected. Consider re-running this benchmark on a quiet PC without any interferences from other programs. It might help to use the '--warmup' or '--prepare' options.

Summary
  'FibParCutoff.exe --num-workers=16 43 20' ran
    1.32 ± 0.05 times faster than 'FibParCutoff.exe --num-workers=8 43 20'
    2.52 ± 0.03 times faster than 'FibParCutoff.exe --num-workers=4 43 20'
    5.02 ± 0.06 times faster than 'FibParCutoff.exe --num-workers=2 43 20'
   10.03 ± 0.13 times faster than 'FibParCutoff.exe --num-workers=1 43 20'
```

#### Using `linked-stacks` work-sharing

##### Using `par` without cutoff

```sh
$ P=FibPar.exe; N=37; hyperfine --warmup 1 --shell none "$P --num-workers=1 $N" "$P --num-workers=2 $N" "$P --num-workers=4 $N" "$P --num-workers=8 $N" "$P --num-workers=16 $N"
Benchmark 1: FibPar.exe --num-workers=1 37
  Time (mean ± σ):      1.924 s ±  0.060 s    [User: 1.922 s, System: 0.002 s]
  Range (min … max):    1.886 s …  2.094 s    10 runs

  Warning: Statistical outliers were detected. Consider re-running this benchmark on a quiet PC without any interferences from other programs. It might help to use the '--warmup' or '--prepare' options.

Benchmark 2: FibPar.exe --num-workers=2 37
  Time (mean ± σ):      1.113 s ±  0.005 s    [User: 2.219 s, System: 0.005 s]
  Range (min … max):    1.107 s …  1.123 s    10 runs

Benchmark 3: FibPar.exe --num-workers=4 37
  Time (mean ± σ):     570.3 ms ±   2.8 ms    [User: 2258.0 ms, System: 17.6 ms]
  Range (min … max):   566.5 ms … 575.1 ms    10 runs

Benchmark 4: FibPar.exe --num-workers=8 37
  Time (mean ± σ):     387.5 ms ±  33.5 ms    [User: 2890.8 ms, System: 187.7 ms]
  Range (min … max):   343.4 ms … 457.0 ms    10 runs

Benchmark 5: FibPar.exe --num-workers=16 37
  Time (mean ± σ):      1.147 s ±  0.224 s    [User: 7.429 s, System: 5.373 s]
  Range (min … max):    0.852 s …  1.537 s    10 runs

Summary
  'FibPar.exe --num-workers=8 37' ran
    1.47 ± 0.13 times faster than 'FibPar.exe --num-workers=4 37'
    2.87 ± 0.25 times faster than 'FibPar.exe --num-workers=2 37'
    2.96 ± 0.63 times faster than 'FibPar.exe --num-workers=16 37'
    4.97 ± 0.46 times faster than 'FibPar.exe --num-workers=1 37'
```

##### Using `par` with cutoff

```sh
$ P=FibParCutoff.exe; N="43 20"; hyperfine --warmup 1 --shell none "$P --num-workers=1 $N" "$P --num-workers=2 $N" "$P --num-workers=4 $N" "$P --num-workers=8 $N" "$P --num-workers=16 $N"
Benchmark 1: FibParCutoff.exe --num-workers=1 43 20
  Time (mean ± σ):      4.082 s ±  0.047 s    [User: 4.081 s, System: 0.001 s]
  Range (min … max):    4.045 s …  4.167 s    10 runs

Benchmark 2: FibParCutoff.exe --num-workers=2 43 20
  Time (mean ± σ):      2.048 s ±  0.013 s    [User: 4.091 s, System: 0.002 s]
  Range (min … max):    2.029 s …  2.074 s    10 runs

Benchmark 3: FibParCutoff.exe --num-workers=4 43 20
  Time (mean ± σ):      1.023 s ±  0.004 s    [User: 4.078 s, System: 0.006 s]
  Range (min … max):    1.019 s …  1.031 s    10 runs

Benchmark 4: FibParCutoff.exe --num-workers=8 43 20
  Time (mean ± σ):     533.7 ms ±  21.6 ms    [User: 4237.8 ms, System: 6.8 ms]
  Range (min … max):   513.7 ms … 564.9 ms    10 runs

Benchmark 5: FibParCutoff.exe --num-workers=16 43 20
  Time (mean ± σ):     414.7 ms ±   6.8 ms    [User: 5277.9 ms, System: 13.6 ms]
  Range (min … max):   410.2 ms … 433.6 ms    10 runs

Summary
  'FibParCutoff.exe --num-workers=16 43 20' ran
    1.29 ± 0.06 times faster than 'FibParCutoff.exe --num-workers=8 43 20'
    2.47 ± 0.04 times faster than 'FibParCutoff.exe --num-workers=4 43 20'
    4.94 ± 0.09 times faster than 'FibParCutoff.exe --num-workers=2 43 20'
    9.84 ± 0.20 times faster than 'FibParCutoff.exe --num-workers=1 43 20'
```

## 64-core, 128-thread, dual socket AMD

### Baseline with `domainslib`

#### Without cutoff

```sh
$ T="taskset --cpu-list 4-63,68-127 chrt -r 1"; P=fib_par.exe; N=37; hyperfine --warmup 1 --shell none "$T $P 1 $N" "$T $P 2 $N" "$T $P 4 $N" "$T $P 8 $N" "$T $P 16 $N" "$T $P 32 $N" "$T $P 64 $N" "$T $P 120 $N"
Benchmark 1: taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par.exe 1 37
  Time (mean ± σ):     12.828 s ±  0.188 s    [User: 12.182 s, System: 0.004 s]
  Range (min … max):   12.625 s … 13.170 s    10 runs

Benchmark 2: taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par.exe 2 37
  Time (mean ± σ):     19.666 s ±  8.798 s    [User: 37.360 s, System: 0.007 s]
  Range (min … max):   14.022 s … 32.608 s    10 runs

  Warning: The first benchmarking run for this command was significantly slower than the rest (32.330 s). This could be caused by (filesystem) caches that were not filled until after the first run. You should consider using the '--warmup' option to fill those caches before the actual benchmark. Alternatively, use the '--prepare' option to clear the caches before each timing run.

Benchmark 3: taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par.exe 4 37
  Time (mean ± σ):     16.169 s ±  2.735 s    [User: 61.380 s, System: 0.035 s]
  Range (min … max):   12.331 s … 19.401 s    10 runs

Benchmark 4: taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par.exe 8 37
  Time (mean ± σ):     16.470 s ±  2.690 s    [User: 125.150 s, System: 0.050 s]
  Range (min … max):   13.371 s … 19.853 s    10 runs

Benchmark 5: taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par.exe 16 37
  Time (mean ± σ):     18.053 s ±  2.693 s    [User: 274.204 s, System: 0.136 s]
  Range (min … max):   13.027 s … 20.368 s    10 runs

Benchmark 6: taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par.exe 32 37
  Time (mean ± σ):     10.750 s ±  0.604 s    [User: 326.544 s, System: 0.231 s]
  Range (min … max):    9.064 s … 11.116 s    10 runs

  Warning: Statistical outliers were detected. Consider re-running this benchmark on a quiet PC without any interferences from other programs. It might help to use the '--warmup' or '--prepare' options.

Benchmark 7: taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par.exe 64 37
  Time (mean ± σ):      5.094 s ±  0.239 s    [User: 308.322 s, System: 0.667 s]
  Range (min … max):    4.944 s …  5.759 s    10 runs

  Warning: Statistical outliers were detected. Consider re-running this benchmark on a quiet PC without any interferences from other programs. It might help to use the '--warmup' or '--prepare' options.

Benchmark 8: taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par.exe 120 37
  Time (mean ± σ):      3.551 s ±  0.071 s    [User: 399.051 s, System: 1.625 s]
  Range (min … max):    3.467 s …  3.681 s    10 runs

Summary
  'taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par.exe 120 37' ran
    1.43 ± 0.07 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par.exe 64 37'
    3.03 ± 0.18 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par.exe 32 37'
    3.61 ± 0.09 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par.exe 1 37'
    4.55 ± 0.78 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par.exe 4 37'
    4.64 ± 0.76 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par.exe 8 37'
    5.08 ± 0.77 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par.exe 16 37'
    5.54 ± 2.48 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par.exe 2 37'
```

#### With cutoff

```sh
$ T="taskset --cpu-list 4-63,68-127 chrt -r 1"; P=fib_par_cutoff.exe; N="43 20"; hyperfine --warmup 1 --shell none "$T $P 1 $N" "$T $P 2 $N" "$T $P 4 $N" "$T $P 8 $N" "$T $P 16 $N" "$T $P 32 $N" "$T $P 64 $N" "$T $P 120 $N"
Benchmark 1: taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par_cutoff.exe 1 43 20
  Time (mean ± σ):      3.241 s ±  0.026 s    [User: 3.074 s, System: 0.004 s]
  Range (min … max):    3.220 s …  3.281 s    10 runs

Benchmark 2: taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par_cutoff.exe 2 43 20
  Time (mean ± σ):      1.743 s ±  0.098 s    [User: 3.301 s, System: 0.008 s]
  Range (min … max):    1.608 s …  1.897 s    10 runs

Benchmark 3: taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par_cutoff.exe 4 43 20
  Time (mean ± σ):     836.4 ms ±  26.3 ms    [User: 3186.7 ms, System: 11.2 ms]
  Range (min … max):   790.7 ms … 871.7 ms    10 runs

Benchmark 4: taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par_cutoff.exe 8 43 20
  Time (mean ± σ):     438.7 ms ±  21.3 ms    [User: 3323.0 ms, System: 19.6 ms]
  Range (min … max):   398.2 ms … 468.9 ms    10 runs

Benchmark 5: taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par_cutoff.exe 16 43 20
  Time (mean ± σ):     281.5 ms ±  27.1 ms    [User: 4248.7 ms, System: 35.6 ms]
  Range (min … max):   261.1 ms … 357.6 ms    11 runs

Benchmark 6: taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par_cutoff.exe 32 43 20
  Time (mean ± σ):     193.7 ms ±  20.2 ms    [User: 5487.2 ms, System: 99.6 ms]
  Range (min … max):   160.7 ms … 225.1 ms    15 runs

Benchmark 7: taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par_cutoff.exe 64 43 20
  Time (mean ± σ):     129.9 ms ±   4.9 ms    [User: 5806.2 ms, System: 203.4 ms]
  Range (min … max):   119.5 ms … 141.7 ms    23 runs

Benchmark 8: taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par_cutoff.exe 120 43 20
  Time (mean ± σ):     128.2 ms ±   3.4 ms    [User: 7613.8 ms, System: 540.8 ms]
  Range (min … max):   121.4 ms … 134.3 ms    22 runs

Summary
  'taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par_cutoff.exe 120 43 20' ran
    1.01 ± 0.05 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par_cutoff.exe 64 43 20'
    1.51 ± 0.16 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par_cutoff.exe 32 43 20'
    2.20 ± 0.22 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par_cutoff.exe 16 43 20'
    3.42 ± 0.19 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par_cutoff.exe 8 43 20'
    6.52 ± 0.27 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par_cutoff.exe 4 43 20'
   13.60 ± 0.84 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par_cutoff.exe 2 43 20'
   25.28 ± 0.70 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 fib_par_cutoff.exe 1 43 20'
```

### Using `par-ml`

#### Using `main` DCYL work-stealing

##### Using `par` without cutoff

```sh
$ T="taskset --cpu-list 4-63,68-127 chrt -r 1"; P=FibPar.exe; W=--num-workers=; N=37; hyperfine --warmup 1 --shell none "$T $P ${W}1 $N" "$T $P ${W}2 $N" "$T $P ${W}4 $N" "$T $P ${W}8 $N" "$T $P ${W}16 $N" "$T $P ${W}32 $N" "$T $P ${W}64 $N" "$T $P ${W}120 $N"
Benchmark 1: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=1 37
  Time (mean ± σ):      2.171 s ±  0.022 s    [User: 2.060 s, System: 0.003 s]
  Range (min … max):    2.148 s …  2.205 s    10 runs

Benchmark 2: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=2 37
  Time (mean ± σ):      1.662 s ±  0.109 s    [User: 3.170 s, System: 0.007 s]
  Range (min … max):    1.364 s …  1.732 s    10 runs

  Warning: Statistical outliers were detected. Consider re-running this benchmark on a quiet PC without any interferences from other programs. It might help to use the '--warmup' or '--prepare' options.

Benchmark 3: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=4 37
  Time (mean ± σ):     937.8 ms ±   9.2 ms    [User: 3534.3 ms, System: 17.3 ms]
  Range (min … max):   924.0 ms … 951.3 ms    10 runs

Benchmark 4: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=8 37
  Time (mean ± σ):     560.2 ms ±  15.6 ms    [User: 4092.5 ms, System: 41.8 ms]
  Range (min … max):   533.4 ms … 579.7 ms    10 runs

Benchmark 5: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=16 37
  Time (mean ± σ):     330.6 ms ±   9.5 ms    [User: 4523.6 ms, System: 156.8 ms]
  Range (min … max):   318.9 ms … 344.8 ms    10 runs

Benchmark 6: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=32 37
  Time (mean ± σ):     261.5 ms ±  18.1 ms    [User: 6595.9 ms, System: 442.2 ms]
  Range (min … max):   221.6 ms … 287.7 ms    11 runs

Benchmark 7: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=64 37
  Time (mean ± σ):     251.7 ms ±  14.5 ms    [User: 11899.3 ms, System: 1070.7 ms]
  Range (min … max):   225.8 ms … 273.1 ms    12 runs

Benchmark 8: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=120 37
  Time (mean ± σ):     249.6 ms ±  12.9 ms    [User: 19687.2 ms, System: 2586.9 ms]
  Range (min … max):   230.2 ms … 273.3 ms    12 runs

Summary
  'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=120 37' ran
    1.01 ± 0.08 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=64 37'
    1.05 ± 0.09 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=32 37'
    1.32 ± 0.08 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=16 37'
    2.24 ± 0.13 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=8 37'
    3.76 ± 0.20 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=4 37'
    6.66 ± 0.55 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=2 37'
    8.70 ± 0.46 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=1 37'
```

##### Using `par` with cutoff

```sh
$ T="taskset --cpu-list 4-63,68-127 chrt -r 1"; P=FibParCutoff.exe; W=--num-workers=; N="43 20"; hyperfine --warmup 1 --shell none "$T $P ${W}1 $N" "$T $P ${W}2 $N" "$T $P ${W}4 $N" "$T $P ${W}8 $N" "$T $P ${W}16 $N" "$T $P ${W}32 $N" "$T $P ${W}64 $N" "$T $P ${W}120 $N"
Benchmark 1: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=1 43 20
  Time (mean ± σ):      2.899 s ±  0.047 s    [User: 2.754 s, System: 0.002 s]
  Range (min … max):    2.806 s …  2.953 s    10 runs

Benchmark 2: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=2 43 20
  Time (mean ± σ):      1.710 s ±  0.139 s    [User: 3.287 s, System: 0.007 s]
  Range (min … max):    1.521 s …  2.014 s    10 runs

Benchmark 3: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=4 43 20
  Time (mean ± σ):     796.4 ms ±  32.3 ms    [User: 3019.4 ms, System: 9.6 ms]
  Range (min … max):   763.0 ms … 875.8 ms    10 runs

Benchmark 4: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=8 43 20
  Time (mean ± σ):     428.6 ms ±  34.6 ms    [User: 3255.6 ms, System: 23.8 ms]
  Range (min … max):   396.9 ms … 489.8 ms    10 runs

Benchmark 5: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=16 43 20
  Time (mean ± σ):     232.3 ms ±  20.2 ms    [User: 3511.1 ms, System: 33.6 ms]
  Range (min … max):   205.0 ms … 260.4 ms    13 runs

Benchmark 6: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=32 43 20
  Time (mean ± σ):     147.2 ms ±   6.5 ms    [User: 4258.7 ms, System: 93.7 ms]
  Range (min … max):   132.3 ms … 159.7 ms    21 runs

Benchmark 7: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=64 43 20
  Time (mean ± σ):      86.4 ms ±   3.7 ms    [User: 4366.4 ms, System: 196.2 ms]
  Range (min … max):    80.5 ms …  96.9 ms    35 runs

Benchmark 8: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=120 43 20
  Time (mean ± σ):      67.4 ms ±   1.2 ms    [User: 4603.6 ms, System: 396.6 ms]
  Range (min … max):    65.0 ms …  70.3 ms    43 runs

Summary
  'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=120 43 20' ran
    1.28 ± 0.06 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=64 43 20'
    2.19 ± 0.10 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=32 43 20'
    3.45 ± 0.31 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=16 43 20'
    6.36 ± 0.53 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=8 43 20'
   11.82 ± 0.52 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=4 43 20'
   25.38 ± 2.10 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=2 43 20'
   43.05 ± 1.02 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=1 43 20'
```

#### Using `linked-work-stealing`

##### Using `par` without cutoff

```sh
$ T="taskset --cpu-list 4-63,68-127 chrt -r 1"; P=FibPar.exe; W=--num-workers=; N=37; hyperfine --warmup 1 --shell none "$T $P ${W}1 $N" "$T $P ${W}2 $N" "$T $P ${W}4 $N" "$T $P ${W}8 $N" "$T $P ${W}16 $N" "$T $P ${W}32 $N" "$T $P ${W}64 $N" "$T $P ${W}120 $N"
Benchmark 1: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=1 37
  Time (mean ± σ):      1.321 s ±  0.096 s    [User: 1.256 s, System: 0.002 s]
  Range (min … max):    1.277 s …  1.591 s    10 runs

  Warning: Statistical outliers were detected. Consider re-running this benchmark on a quiet PC without any interferences from other programs. It might help to use the '--warmup' or '--prepare' options.

Benchmark 2: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=2 37
  Time (mean ± σ):     958.3 ms ±  51.7 ms    [User: 1814.9 ms, System: 11.6 ms]
  Range (min … max):   905.6 ms … 1082.7 ms    10 runs

Benchmark 3: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=4 37
  Time (mean ± σ):     575.6 ms ±  22.7 ms    [User: 2162.0 ms, System: 29.6 ms]
  Range (min … max):   529.8 ms … 608.5 ms    10 runs

Benchmark 4: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=8 37
  Time (mean ± σ):     332.7 ms ±  15.9 ms    [User: 2458.1 ms, System: 63.8 ms]
  Range (min … max):   309.5 ms … 360.9 ms    10 runs

Benchmark 5: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=16 37
  Time (mean ± σ):     225.8 ms ±  18.0 ms    [User: 3069.2 ms, System: 187.9 ms]
  Range (min … max):   192.1 ms … 257.3 ms    13 runs

Benchmark 6: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=32 37
  Time (mean ± σ):     182.7 ms ±   9.2 ms    [User: 4489.9 ms, System: 488.5 ms]
  Range (min … max):   165.6 ms … 200.9 ms    17 runs

Benchmark 7: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=64 37
  Time (mean ± σ):     166.5 ms ±   6.8 ms    [User: 6855.3 ms, System: 1281.5 ms]
  Range (min … max):   151.4 ms … 176.5 ms    17 runs

Benchmark 8: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=120 37
  Time (mean ± σ):     218.0 ms ±  11.2 ms    [User: 15341.8 ms, System: 3422.4 ms]
  Range (min … max):   201.2 ms … 231.7 ms    12 runs

Summary
  'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=64 37' ran
    1.10 ± 0.07 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=32 37'
    1.31 ± 0.09 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=120 37'
    1.36 ± 0.12 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=16 37'
    2.00 ± 0.13 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=8 37'
    3.46 ± 0.20 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=4 37'
    5.76 ± 0.39 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=2 37'
    7.93 ± 0.66 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=1 37'
```

##### Using `par` with cutoff

```sh
$ T="taskset --cpu-list 4-63,68-127 chrt -r 1"; P=FibParCutoff.exe; W=--num-workers=; N="43 20"; hyperfine --warmup 1 --shell none "$T $P ${W}1 $N" "$T $P ${W}2 $N" "$T $P ${W}4 $N" "$T $P ${W}8 $N" "$T $P ${W}16 $N" "$T $P ${W}32 $N" "$T $P ${W}64 $N" "$T $P ${W}120 $N"
Benchmark 1: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=1 43 20
  Time (mean ± σ):      2.958 s ±  0.001 s    [User: 2.808 s, System: 0.001 s]
  Range (min … max):    2.956 s …  2.961 s    10 runs

Benchmark 2: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=2 43 20
  Time (mean ± σ):      1.644 s ±  0.169 s    [User: 3.155 s, System: 0.007 s]
  Range (min … max):    1.459 s …  2.022 s    10 runs

Benchmark 3: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=4 43 20
  Time (mean ± σ):     818.5 ms ± 114.0 ms    [User: 3112.0 ms, System: 5.6 ms]
  Range (min … max):   711.2 ms … 1086.0 ms    10 runs

Benchmark 4: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=8 43 20
  Time (mean ± σ):     467.6 ms ±  79.7 ms    [User: 3573.2 ms, System: 21.5 ms]
  Range (min … max):   388.4 ms … 619.7 ms    10 runs

Benchmark 5: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=16 43 20
  Time (mean ± σ):     261.5 ms ±  17.5 ms    [User: 3895.0 ms, System: 67.0 ms]
  Range (min … max):   241.6 ms … 299.3 ms    11 runs

Benchmark 6: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=32 43 20
  Time (mean ± σ):     152.3 ms ±   6.6 ms    [User: 4406.3 ms, System: 80.3 ms]
  Range (min … max):   140.3 ms … 167.4 ms    18 runs

Benchmark 7: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=64 43 20
  Time (mean ± σ):      81.7 ms ±   1.8 ms    [User: 4002.5 ms, System: 172.4 ms]
  Range (min … max):    78.0 ms …  85.8 ms    38 runs

Benchmark 8: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=120 43 20
  Time (mean ± σ):      70.9 ms ±   1.3 ms    [User: 4975.7 ms, System: 298.1 ms]
  Range (min … max):    68.2 ms …  73.9 ms    42 runs

Summary
  'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=120 43 20' ran
    1.15 ± 0.03 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=64 43 20'
    2.15 ± 0.10 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=32 43 20'
    3.69 ± 0.26 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=16 43 20'
    6.59 ± 1.13 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=8 43 20'
   11.54 ± 1.62 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=4 43 20'
   23.17 ± 2.42 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=2 43 20'
   41.69 ± 0.78 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=1 43 20'
```

#### Using `linked-stacks` work-sharing

##### Using `par` without cutoff

```sh
$ T="taskset --cpu-list 4-63,68-127 chrt -r 1"; P=FibPar.exe; W=--num-workers=; N=37; hyperfine --warmup 1 --shell none "$T $P ${W}1 $N" "$T $P ${W}2 $N" "$T $P ${W}4 $N" "$T $P ${W}8 $N" "$T $P ${W}16 $N" "$T $P ${W}32 $N" "$T $P ${W}64 $N" "$T $P ${W}120 $N"
Benchmark 1: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=1 37
  Time (mean ± σ):      1.359 s ±  0.024 s    [User: 1.289 s, System: 0.002 s]
  Range (min … max):    1.339 s …  1.388 s    10 runs

Benchmark 2: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=2 37
  Time (mean ± σ):     723.9 ms ±  24.4 ms    [User: 1378.0 ms, System: 12.0 ms]
  Range (min … max):   690.2 ms … 760.1 ms    10 runs

Benchmark 3: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=4 37
  Time (mean ± σ):     377.5 ms ±  16.7 ms    [User: 1433.0 ms, System: 24.2 ms]
  Range (min … max):   363.7 ms … 421.4 ms    10 runs

  Warning: The first benchmarking run for this command was significantly slower than the rest (421.4 ms). This could be caused by (filesystem) caches that were not filled until after the first run. You should consider using the '--warmup' option to fill those caches before the actual benchmark. Alternatively, use the '--prepare' option to clear the caches before each timing run.

Benchmark 4: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=8 37
  Time (mean ± σ):     227.5 ms ±   6.4 ms    [User: 1570.9 ms, System: 143.9 ms]
  Range (min … max):   218.2 ms … 238.1 ms    13 runs

Benchmark 5: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=16 37
  Time (mean ± σ):     382.2 ms ± 157.3 ms    [User: 2685.9 ms, System: 2867.5 ms]
  Range (min … max):   224.4 ms … 750.5 ms    13 runs

Benchmark 6: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=32 37
  Time (mean ± σ):      1.972 s ±  0.256 s    [User: 6.980 s, System: 50.635 s]
  Range (min … max):    1.666 s …  2.407 s    10 runs

Benchmark 7: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=64 37
  Time (mean ± σ):      3.233 s ±  0.274 s    [User: 11.505 s, System: 174.883 s]
  Range (min … max):    2.835 s …  3.609 s    10 runs

Benchmark 8: taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=120 37
  Time (mean ± σ):      4.892 s ±  0.363 s    [User: 27.797 s, System: 498.557 s]
  Range (min … max):    4.303 s …  5.567 s    10 runs

Summary
  'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=8 37' ran
    1.66 ± 0.09 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=4 37'
    1.68 ± 0.69 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=16 37'
    3.18 ± 0.14 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=2 37'
    5.98 ± 0.20 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=1 37'
    8.67 ± 1.15 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=32 37'
   14.21 ± 1.27 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=64 37'
   21.51 ± 1.70 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibPar.exe --num-workers=120 37'
```

##### Using `par` with cutoff

```sh
$ T="taskset --cpu-list 4-63,68-127 chrt -r 1"; P=FibParCutoff.exe; W=--num-workers=; N="43 20"; hyperfine --warmup 1 --shell none "$T $P ${W}1 $N" "$T $P ${W}2 $N" "$T $P ${W}4 $N" "$T $P ${W}8 $N" "$T $P ${W}16 $N" "$T $P ${W}32 $N" "$T $P ${W}64 $N" "$T $P ${W}120 $N"
Benchmark 1: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=1 43 20
  Time (mean ± σ):      2.957 s ±  0.003 s    [User: 2.806 s, System: 0.004 s]
  Range (min … max):    2.953 s …  2.961 s    10 runs

Benchmark 2: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=2 43 20
  Time (mean ± σ):      1.671 s ±  0.098 s    [User: 3.217 s, System: 0.004 s]
  Range (min … max):    1.482 s …  1.794 s    10 runs

Benchmark 3: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=4 43 20
  Time (mean ± σ):     795.9 ms ±  92.9 ms    [User: 3021.1 ms, System: 11.6 ms]
  Range (min … max):   708.4 ms … 1041.4 ms    10 runs

Benchmark 4: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=8 43 20
  Time (mean ± σ):     441.4 ms ±  60.3 ms    [User: 3329.8 ms, System: 26.3 ms]
  Range (min … max):   379.3 ms … 573.2 ms    10 runs

Benchmark 5: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=16 43 20
  Time (mean ± σ):     260.5 ms ±  32.0 ms    [User: 3935.6 ms, System: 29.2 ms]
  Range (min … max):   214.9 ms … 320.5 ms    11 runs

Benchmark 6: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=32 43 20
  Time (mean ± σ):     170.1 ms ±  10.8 ms    [User: 4996.7 ms, System: 89.6 ms]
  Range (min … max):   152.3 ms … 192.5 ms    16 runs

Benchmark 7: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=64 43 20
  Time (mean ± σ):     103.0 ms ±  12.3 ms    [User: 4433.3 ms, System: 358.7 ms]
  Range (min … max):    82.9 ms … 130.9 ms    36 runs

Benchmark 8: taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=120 43 20
  Time (mean ± σ):     189.2 ms ±  27.0 ms    [User: 4446.0 ms, System: 3712.9 ms]
  Range (min … max):   150.2 ms … 241.3 ms    12 runs

Summary
  'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=64 43 20' ran
    1.65 ± 0.22 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=32 43 20'
    1.84 ± 0.34 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=120 43 20'
    2.53 ± 0.43 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=16 43 20'
    4.29 ± 0.78 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=8 43 20'
    7.73 ± 1.29 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=4 43 20'
   16.23 ± 2.15 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=2 43 20'
   28.72 ± 3.42 times faster than 'taskset --cpu-list 4-63,68-127 chrt -r 1 FibParCutoff.exe --num-workers=1 43 20'
```
