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
