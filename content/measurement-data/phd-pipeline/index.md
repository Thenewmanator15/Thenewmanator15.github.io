+++
title = "PhD data pipeline"
description = "The analysis behind my PhD, rebuilt in Julia: from about 4 TB of compressed captures to decoded spectra, with every number traced to its code."
[extra]
start = "2024-01"   # the Julia package; on and off until the 2026 rebuild (Mathew, 1 Nov 2026)
end = "now"
featured = false
milestone = false
role = false
panel = true
skills = ["Julia", "CUDA", "Python", "Rust", "signal processing", "CI"]
text_only = false
my_part = "I rebuilt the analysis as Julia packages, from raw captures to decoded spectra, with a thesis build that traces every number to its code. I built it with AI coding agents, directing the design and checking the results."
# Result: InstrumentFiles.jl commit 3cad372 (libhdf5 320-460 MB/s); branch raw-chunks,
# bench/results/drive_limit_20261012_9100pro.log line 12 (9,777 MB/s decode only, 20 tasks).
result = "Reading the compressed captures ran on one thread, at 0.32 to 0.46 GB/s. A parallel prototype decoded them at 9.8 GB/s on 20 tasks, 21 to 31 times faster."
# Readouts. "reading" kept as 21-31x (Mathew, 12 Nov 2026): 9,777 MB/s over 320 to 460 MB/s.
[[extra.readouts]]
label = "reading"
value = "21–31× faster"
[[extra.readouts]]
label = "captures"
value = "~4 TB"   # mptofsims-Julia ff1284d: 958 captures, 3,679 GiB = 3.95 TB
[[extra.readouts]]
label = "decode"
value = "17 µs"   # thesis scripts/fmt-bench/data/fmt_realcode_results.csv, n = 13, t_fmtbang_min_s 1.72e-5
# Tiles.
[[extra.tiles]]
value = "87"   # vault Measurements & Rigs/september-2022-multiplex-audit.md l.15-16, 24 Aug to 9 Sep 2022 (a lab note, not in git)
label = "experiments in 17 days, August to September 2022"
[[extra.tiles]]
value = "958"   # mptofsims-Julia ff1284d
label = "capture files from the gate runs"
[[extra.tiles]]
value = "3.95 TB"   # mptofsims-Julia ff1284d: 3,679 GiB
label = "of those captures, compressed"
[[extra.tiles]]
value = "46"   # mptofsims-Julia 6a96e81, out_all/replicate_zare_chain.log last line; README_zare_chain.md l.12
label = "outputs identical when a nine-script chain was rerun"
[[extra.proof]]
kind = "code"
label = "Code"
on_request = true
+++

## Eight steps from capture to figure

{{ <chart name="pipeline-steps" alt="Flow of eight boxes in two columns. Left, top to bottom: 1 read, every lab format behind one interface; 2 remove the converter pattern; 3 select captures; 4 find the ions. Right, top to bottom: 5 fold, at the period measured from the data; 6 combine; 7 decode, six decodes on the same data; 8 figures, drawn in Python from reduced tables." caption="The eight steps, from the raw captures to the thesis figures." /> }}

## Reading the captures

{{ <chart name="pipeline-read" alt="Line chart of throughput in GB/s of file against tasks, from 1 to 20. Decode only rises from 0.85 to 9.8. Read and decode rises from 0.77 to 8.7. The drive alone, dashed, stays between 10.1 and 12.4. A band at 0.32 to 0.46 marks libhdf5 as shipped." caption="Prototype, one capture, 12 October 2026. Decoding alone reached 9.8 GB/s on 20 tasks, 8.7 GB/s with the read. The drive alone gave 10 to 12 GB/s. libhdf5 as shipped decodes on one thread, at 0.32 to 0.46 GB/s." /> }}

## Five steps made faster

{{ <chart name="pipeline-speeds" alt="Five pairs of bars, before and after, each in its own unit. Reading one capture: 21 to 29 s, then 6.0 s. Finding events: 71 ms per frame, then 23 to 29 ms. Fitting pulses on the card: 15,600 windows/s, then 64,900. Searching for the period: 0.702 s, then 0.056 s, with memory from 1,160 MB to 0.3 MB. Folding: 0.108 s on one thread, 0.018 s on eight." caption="Each change was profiled first. Each gave the same results as before. Shorter bars are faster, except for fitting pulses, where more windows per second is faster." /> }}

## Decode time by order

{{ <chart name="pipeline-decode" alt="Log chart of decode time against the order of the m-sequence, from 10 to 16. In-place transform: 1.5 µs at order 10, 17 µs at 13, 170 µs at 16. FFT route: 13 µs, 280 µs, 2.3 ms. Direct matrix, timed to order 13 only: 170 µs, 1.9 ms at order 12, 8.4 ms at 13." caption="The fastest of the runs at each order, from the thesis file fmt_fft_results.csv, 15 September 2026. The in-place transform is 4 to 22 times faster than the FFT route. The direct matrix was timed only to order 13." /> }}

## The packages

{{ <chart name="pipeline-packages" alt="Block diagram, top to bottom. InstrumentFiles.jl, the readers, passes samples to HtTofSims.jl, the processing package. Inside it sit GPU kernels written with KernelAbstractions.jl, run on CUDA, beside a simulator of the beam's ions for tests. Its reduced tables go to the thesis build, where pytask redraws every figure. Values files carry the hashes of their inputs." caption="The readers feed the processing package. Its reduced tables feed the thesis build." /> }}

{{ <tiles /> }}

## More detail

<details class="fold"><summary><h2 id="why-it-mattered">Why it mattered</h2></summary>

In 2022 the first coded data looked flat, as if the experiment hadn't worked.

Rebuilding the analysis is what found the answer. The gate's pattern repeated slightly sooner
than the capture expected, so it drifted out of step with the data. The likeliest cause is samples
lost in the capture. Folded at the right period, the same data gave the
[PhD's main result](/instruments/phd/): the same signal-to-noise about 30 times faster, at the cost
of a higher dose.

A pipeline that traces every number to its code is what makes that result checkable by someone
else.

</details>

<details class="fold"><summary><h2 id="the-data">The data</h2></summary>

Each capture is 4 s of the detector, sampled at 1 GS/s with 16 bits: about 8 GB raw. Blosc
compression with zstd stores it at about half that. The August to September 2022 campaign ran 87 experiments
in 17 days. Its gate runs alone left 958 files, 3.95 TB compressed.

</details>

<details class="fold"><summary><h2 id="the-pipeline">The pipeline</h2></summary>

1. Read. One package reads every format the lab produced (HDF5, TDMS, LeCroy, Keysight and
   MATLAB files) behind a single interface. It reads ahead on its own task.
2. Remove the converter pattern. The ADC interleaves four converters with slightly different
   offsets, which leaves a pattern repeating every four samples. Subtracting each converter's
   median removes it.
3. Select captures. Each capture is screened on its ion rate and on a statistical test
   against the same data folded at a wrong period.
4. Find the ions. A threshold at eight standard deviations, with crossings closer than
   50 samples merged. A matched filter was tested against it and gained nothing.
5. Fold. Events fold at the period measured from the data, not the one commanded, because
   the gate repeated 2,297 ppm early ([the timing problem](/instruments/phd/timing-problem/)).
6. Combine. The folds sum without weights, which the thesis shows is the maximum-likelihood
   estimate.
7. Decode. Six decodes, from the fast m-sequence transform to Richardson–Lucy, compared on
   the same data ([decoding the signal](/instruments/phd/decoding/)).
8. Figures. Python draws every figure from reduced tables.

</details>

<details class="fold"><summary><h2 id="speeds">Speeds</h2></summary>

All measured on an i7-12700K with an RTX 5070 Ti, in September and October 2026.

| Step | Before | After | How |
|---|---|---|---|
| Reading compressed captures | 0.32–0.46 GB/s, one thread | 9.8 GB/s decoding on 20 tasks, 8.7 GB/s with the read (prototype) | The chunks are decoded outside the HDF5 library, one task per chunk, from a memory-mapped file. |
| Reading one capture, as shipped | 21–29 s | 6.0 s | A cache that holds four chunks, so none is decoded twice. Blosc decodes on up to 8 threads. |
| Finding events, per frame | 71 ms | 23–29 ms on the GPU | Batched statistics, one FFT shared by all ten filters, buffers made once, two workers. |
| Fitting pulses | 15,600 windows/s | 64,900 windows/s on the GPU | Each sample's values are worked out once. The card gets the windows in order of length. |
| Searching for the period | | 12.6× faster, 3,600× less memory | One pass per trial period, with the harmonics from the angle-addition formulas. It used to build 40 arrays per trial. |
| Folding | | 6× faster on 8 threads | The 40,001 trial periods run in parallel, each with its own histogram. |

The decode itself is fast. At order 13, 8,191 symbols, the in-place fast m-sequence transform
takes 17 µs. That's 499 times faster than the direct matrix method. Against an FFT route it is about
17 times faster at this order. Across orders 10 to 16 the gain runs from 4 to 22 times.

</details>

<details class="fold"><summary><h2 id="the-architecture">The architecture</h2></summary>

- HtTofSims.jl, the processing package: the transform, event finding, folding, period
  search, Wiener decoding, the converter-pattern fix and pulse fitting. It also models the
  converter card. A simulator of the beam's ions lets every step be tested on data with a known
  answer.
- GPU kernels written with KernelAbstractions.jl, so they aren't tied to one vendor. They
  run on CUDA here. A hand-written CUDA kernel undoes Blosc's bitshuffle, in a GPU decode
  prototype.
- InstrumentFiles.jl, the readers, tested in CI.
- A Rust decoder for the compact pulse-record format.
- The thesis build. pytask drives 33 figure folders. About 445 numbers in the text come from
  21 values files. Each file carries the hashes of the inputs that made it. A replication check re-ran a nine-script chain and got all 46 outputs back identical.

The heavy reductions from raw captures run in Julia as their own step. The build then redraws
every figure from their tables.

</details>

<details class="fold"><summary><h2 id="how-it-got-here">How it got here</h2></summary>

During the PhD the analysis was in MATLAB, then Julia. In 2024 it moved into a Julia package,
which I worked on and off. In September and October 2026 I rebuilt it as it stands now. I've also designed an FPGA core
that would timestamp the gate and each ion on the capture card, for the host to fold. It runs in
simulation only, so far.

</details>
