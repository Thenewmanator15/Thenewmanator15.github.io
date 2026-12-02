+++
title = "Decoding the signal"
description = "Turning a coded record back into a spectrum: which decode to trust, where the gate's echoes come from."
weight = 6
[extra]
panel = true
skills = ["signal processing", "Julia", "Python"]
# Tiles: thesis assets/values/multiplex-decode.json.
[[extra.tiles]]
value = "1.7 against 5"   # ds-best-loss 1.73 (l.104), ions-loss 5.01 (l.154)
label = "samples lost at each gate transition: predicted from the driver's bench edges, against what the ions imply"
[[extra.tiles]]
value = "56 to 36"   # halfwidth-linear 56.48 (l.142), halfwidth-wiener-edge 36.00 (l.146)
label = "silver-107 line width in samples, simple decode to Wiener decode"
[[extra.tiles]]
value = "0.84"   # area-wiener-edge 0.839 (l.32)
label = "the Wiener decode's line area over noise, against the simple decode's"
[[extra.proof]]
kind = "data"
label = "Simulation: when multiplexing beats pulsing"
url = "https://thenewmanator15.github.io/mptofsims-supplementary/multiplex-acquisition/"
[[extra.proof]]
kind = "document"
label = "Decode comparison and scorecard"
on_request = true
+++

## Reading a coded record

{{ <chart name="decode-fold" alt="Bar chart of the scatter between fold bins for one coded run. Folded at the code's period: 77 events. Folded at a wrong period: 33 events. Counting alone predicts 33." caption="One order-11 run, 9,148,909 ions in 10 captures, folded three ways. At the code's period the scatter is 77 events. At a wrong period it is 33, the same as counting alone." /> }}

## Removing the echo

{{ <chart name="decode-copy" alt="Dot chart of the copy behind the silver-107 line, as a percentage of the line. Simple decode −4.4%, from −6.8 to −2.5% across five runs. Told the driver's bench edges −4.4%. Told a wider beam −4.6%. Lossy-edge model +0.4%, from 0.03 to 2.0% across the runs. Wiener with the lossy-edge model −0.4%." caption="The copy each decode leaves behind the silver-107 line, median over five runs. Bands show the run-by-run range where it was recorded. Below zero is a negative copy. Only the decodes told the lossy-edge model remove it." /> }}

{{ <tiles /> }}

## Sharper lines, lost small ones

{{ <chart name="decode-small-lines" alt="Bar chart of a small simulated line as recovered, as a share of its true size. Simple decode 1.00. Wiener with the lossy-edge model 0.96. Non-negative least squares 0.12 with the lossy-edge model, 0.03 with the ideal sequence. Poisson likelihood 0.03. Richardson-Lucy 0.04. A dashed line marks the true size." caption="Simulated: a line 1/100 the size of the largest, through a lossy gate. The simple decode returns it whole. The Wiener decode returns 96% of it. Methods that force the spectrum to be non-negative return 3 to 12%." /> }}

## A code that cancels its own echo

{{ <chart name="decode-inverse-repeat" alt="Bar chart of the copy behind a simulated line, as a percentage of the line. First half, the m-sequence: −5.87%. Second half, its complement: +5.77%. Average of the halves: −0.05%. Half the difference: −5.82%." caption="Simulated: an inverse-repeat code through the fitted gate. The copy flips sign between the two halves. Their average cancels it to −0.05%. Half their difference keeps it at −5.8%." /> }}

## More detail

<details class="fold"><summary><h2 id="what-a-coded-record-looks-like">What a coded record looks like</h2></summary>

A coded run looks like noise. One order-11 run held 9.1 million detected ions in 10 captures.
Folded at the code's period, they spread over every bin and no line stood out. But the scatter
between bins was 77 events, against 33 for counting alone. Folded at a wrong period, the same
events scattered by 33. That excess is the spectrum, written into the record by the code.
Correlating the fold with the code brings it back. All five runs gave the same lines at the same
flight times.

</details>

<details class="fold"><summary><h2 id="three-decodes-that-are-one">Three decodes that are one</h2></summary>

The correlation, the fast m-sequence transform and an inverse filter through the FFT gave the
same spectrum, to within about one part in 10¹⁵ of the peak. So choosing between them is a question of
speed, not of information.

</details>

<details class="fold"><summary><h2 id="the-echoes">The echoes</h2></summary>

The simple decode left a negative copy behind every line, about 4% of its size (2.5 to 6.8%
from run to run). That is the signature of beam lost each time the gate opens or closes.

Telling the decode about the driver's measured edges didn't help: the copy stayed at 4.4%. Nor
did a wider beam. A lossy-edge model did. It shortens each open run and dims the symbol after a
closed one. I fitted its three numbers on one run and carried them unchanged to the other four.
The median copy fell to 0.4% with no loss of sensitivity, though run by run it ranged up to 2%. The caveat is that the model was fitted to the
copies it removes. On a run from a different day it overcorrected, so it describes that day's
gate, not the gate in general.

The driver isn't where most of the loss arises. Its bench edges predict at most 1.7 samples lost
at each transition. The ions imply about 5. So the drive accounts for a third at most. The rest
happens in the gate or the beam.

</details>

<details class="fold"><summary><h2 id="resolution-against-sensitivity">Resolution against sensitivity</h2></summary>

A Wiener decode inverts the code instead of correlating with it. With the lossy-edge model it
fully resolved the two silver isotopes, narrowed the silver-107 line from 56 to 36 samples and
left no copy. The price was sensitivity: the line's area over noise fell to 0.84 of the simple
decode's.

Methods that force the spectrum to be non-negative drew every line sharper. But in simulation a
line 1/100 the size of the largest came back at only 3 to 12% of its true size. Small lines
weren't measured badly; they were set to zero. A sharper picture isn't a better estimate.

So the choice depends on the question. To find lines and measure their areas, use the
equalised decode. To separate close lines or measure their ratios, use the Wiener decode. Keep
the simple decode as the reference, because it assumes nothing beyond the code that was played.

</details>

<details class="fold"><summary><h2 id="fixing-the-echoes-at-the-source">Fixing the echoes at the source</h2></summary>

A decode can only undo what it's told about. The better fix is a code that is immune. An
inverse-repeat sequence plays the m-sequence, then its complement with every symbol flipped. The
copies change sign between the two halves but the lines don't, so averaging the halves cancels
the copies.

In simulation through the fitted gate, the copy fell from 6.3% to 0.05%, with no loss of
signal-to-noise. Half the difference of the two halves cancels the lines instead and leaves the
copy. So every run would measure its own gate's loss, with no calibration run and no fitted
model. This is simulated, not yet run on the instrument.

</details>
