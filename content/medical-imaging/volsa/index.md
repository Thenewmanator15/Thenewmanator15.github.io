+++
title = "Volsa: a desktop MRI and CT viewer"
description = "A desktop viewer for MRI and CT scans, written in Rust with GPU shaders."
[extra]
start = "2026-10"   # placeholder from the repo's first commit: Mathew to confirm
end = "now"
featured = true
milestone = false
role = false
panel = true
skills = ["Rust", "WGSL", "ONNX Runtime", "DICOM"]
text_only = false
hero = "volsa-planes.jpg"
hero_alt = "Volsa showing a made-up test ball in three planes beside a 3D view, with a ruler, an angle and a region measured on it"
my_part = "I wrote it with AI coding agents helping: the viewer, the GPU shaders that draw the slices and the brain labelling."
result = "It opens a scan export and shows it as slices, three planes or a 3D volume to measure on. It is not a medical device."
[[extra.readouts]]
label = "views"
value = "3 planes + 3D"
[[extra.readouts]]
label = "labels"
value = "on your machine"
[[extra.proof]]
kind = "photos"
label = "Screenshots"
url = "#photos"
[[extra.proof]]
kind = "code"
label = "Code on GitHub"
url = "https://github.com/Thenewmanator15/volsa"
[[extra.proof]]
kind = "code"
label = "Volsa for Windows, the latest release"
url = "https://github.com/Thenewmanator15/volsa/releases/latest"
+++

## From scan export to picture

{{ <chart name="volsa-flow" alt="Flow diagram, top to bottom. A scan export comes in as a folder, zip or DICOMDIR. Its headers are indexed into studies and series. One series is built into a volume. The GPU draws it as slices, three planes and 3D. Then a length, an angle or a region can be measured. From the volume a side branch labels the parts of a brain. Its labels are drawn back onto the views. A dashed frame around it all says it runs on your computer with no network connections." caption="How Volsa turns a scan export into pictures, from its architecture notes. Labelling is a side branch that draws its labels onto the same views." /> }}

## Brain labels

{{ <chart name="volsa-labels" alt="Flow diagram: a brain scan goes through SynthSeg 2.0's networks, run by ONNX Runtime on this computer. The model weights come in from a dashed box: you fetch them, Volsa ships none. Out come labels with the model's own score for each group of structures. If any group scores under 0.65, the failed check is said first, in the warning colour, with the groups named. If not, the labels are shown with who made them." caption="How Volsa labels a brain scan and checks the result. The model's weights never ship with Volsa." /> }}

## Large made-up scans

{{ <chart name="volsa-open" alt="Bar chart of the time to open three made-up studies, each bar with its budget as a mark. Head: first slice 0.04 s against 0.3 s, 3D preview 0.05 s with no budget, 3D in full detail 0.21 s against 0.6 s. CT of 2,000 slices: 0.19 s against 0.5 s, 0.27 s against 1.0 s, 1.44 s against 2.0 s. Body: 0.16 s against 0.5 s, 0.19 s against 0.8 s, 0.49 s against 1.2 s. Every bar is inside its budget." caption="Time to open three made-up studies, not scans of anyone, on an RTX 5070 Ti. Medians of three runs on a busy machine. Each mark is the design's budget. Three of its 13 budgets were not fully met: memory with the test tool's 4K pictures, one window frame while uploading and private memory under a 512 MiB limit." /> }}

{{ <chart name="volsa-memory" alt="Paired bar chart of the program's peak private memory, 0.6.0 against after the large-scan work. Head: 1,463 MiB down to 668 MiB. CT: 4,859 MiB down to 2,621 MiB. Body zip: 2,491 MiB down to 1,228 MiB. Each is roughly halved." caption="Peak private memory with the same made-up studies, 0.6.0 against after the large-scan work. The CT is now held in full detail, where 0.6.0 halved it. Windows counts the graphics card's copy in this figure too." /> }}

## Releases

{{ <chart name="volsa-releases" alt="Timeline of releases in 2026. 9 October: 0.1.0 slices and 0.2.0 3D. 10 October: 0.3.0 planes and measuring, 0.4.0 labels from files. 22 October: 0.5.0 labels it makes itself, 0.6.0 never published. 1 November: 0.7.0 first public release, 0.7.1 first download." caption="Volsa's releases in 2026, from its changelog. No 0.7.0 download was made, so 0.7.1 was the first." /> }}

## Photos

{{ <figure src="volsa-planes.jpg" alt="Volsa showing a made-up test ball in three planes beside a 3D view, with a ruler, an angle and a region measured on it" caption="Volsa with a made-up test phantom, not patient data." /> }}

## More detail

<details class="fold"><summary><h2 id="why-i-built-it">Why I built it</h2></summary>

I wanted to look at my own brain scan. A lot of scientific software gets little love from
programmers and is left with old interfaces. I wanted the opposite: a viewer written in Rust that
opens a scan quickly, with code that anyone can read and contribute to.

</details>

<details class="fold"><summary><h2 id="labels-you-can-check">Labels you can check</h2></summary>

Volsa can label brain structures on your own machine, so the scan never leaves it. Each label
comes with the model's own quality check, so you know how far to trust it.

</details>
