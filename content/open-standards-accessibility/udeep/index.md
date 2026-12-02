+++
title = "UDeep: figures that keep more of the data"
description = "A draft standard for scientific figures that show values brighter than white on HDR screens."
[extra]
start = "2026-09"   # draft v0.1 is dated 26 Sep 2026 (profile/scientific-hdr-figure-profile-v0.2.md l.7); agreed 12 Nov 2026
end = "now"
featured = false
milestone = false
role = false
panel = true
skills = ["Python", "Rust", "Julia", "HDR imaging", "open standards"]
text_only = false
hero = "sun-sdr.png"
hero_alt = "The Sun in extreme ultraviolet, with a colour bar marking where ordinary white ends"
my_part = "I wrote the draft standard with AI coding agents helping. Its tools are in Python, Rust, JavaScript and Julia."
result = "Values above a chosen level appear brighter than white on an HDR screen. The ordinary figure stays as it was. The file states how the data became light, so a figure can be checked, inverted or reproduced."
# Values from the udeep repo (G:/dev/projects/udeep-public).
[[extra.readouts]]
label = "tools"
value = "4 languages"   # README.md l.139-142: Python, Rust, JavaScript, Julia
[[extra.readouts]]
label = "profile"
value = "draft v0.3"   # profile/udeep-figure-profile-v0.3.md l.1
[[extra.tiles]]
value = "12"   # CHANGELOG.md 2026-10-24; 12 cases in docs/conformance/expected.json
label = "conformance files, each made to pass or break one rule"
[[extra.tiles]]
value = "2"   # evidence/README.md l.9
label = "device records so far: an iPhone 16 Pro, a desktop HDR monitor"
[[extra.tiles]]
value = "6"   # README.md l.181-190
label = "open datasets in the gallery"
[[extra.proof]]
kind = "code"
label = "Code on GitHub"
url = "https://github.com/ultradeeprange/udeep"
[[extra.proof]]
kind = "document"
label = "The draft standard, with examples"
url = "https://ultradeeprange.github.io/udeep/"
+++

## Brighter than white

Values above a declared knee appear brighter than white on an HDR screen. Everything below the knee
is untouched.

{{ <figure src="range-sdr.png" alt="Two panels of a synthetic CT phantom. Left, the ordinary figure: the bone ring is flat white. Right, a simulation of an HDR screen with everything four times dimmer: the bone ring shows its texture." caption="Range, on a synthetic CT phantom. The ordinary figure puts 240 HU at white, so the bone above it is flat. The right panel imitates an HDR screen by dimming everything fourfold." /> }}

{{ <figure src="sun-sdr.png" alt="The Sun in extreme ultraviolet, with a colour bar marking where ordinary white ends" caption="An example from the draft, as an ordinary figure. On an HDR screen the brightest loops rise above white. Data: NASA/SDO." /> }}

## More levels

The file states how large a step in the data one stored level is. It sets that against the data's
own uncertainty.

{{ <figure src="depth-sdr.png" alt="Two panels of the same smooth synthetic field seen through a narrow window of its range. Stored in 8 bits it shows 7 flat bands. Stored in 12 bits it holds 107 levels and looks smooth." caption="Depth, on synthetic data with no noise. A window 2.6% of the full range is stretched to fill the screen. In 8 bits it holds 7 levels. In 12 bits it holds 107." /> }}

## What a UDeep file holds

{{ <chart name="udeep-file" alt="Diagram of one UDeep file, a gain-map JPEG. It holds three parts. First, the SDR figure: the ordinary figure, untouched below the knee. Second, a gain map in the ISO 21496-1 / Ultra HDR layout, holding the range above white. Third, a declaration in one XMP packet: the unit of the data, the mapping from data to light, the knee with the rule that set it, the precision of one stored level against the data's uncertainty, digests of the data in SHA-256 and SHA3-256. An ordinary screen shows the SDR figure. An HDR screen adds the gain map, up to its own headroom." caption="What a gain-map JPEG made by UDeep carries. Each screen uses only as much of the gain map as its own headroom allows." /> }}

## One contract, four languages

{{ <chart name="udeep-contract" alt="Diagram of four implementations, each checked against one file of reference cases, golden.json. Python is the reference implementation. The Rust core has a C interface and is also built as WebAssembly. JavaScript has a port plus a binding to the WebAssembly core. Julia has a binding to the core with a Makie extension. Each reference case carries its own tolerance." caption="Every implementation is held to the same reference cases in golden.json. Python is the reference. The JavaScript port covers the cases it implements." /> }}

## Drafts

{{ <chart name="udeep-drafts" alt="Timeline of the draft standard. Draft v0.1 on 26 September 2026, as the Scientific HDR Figure Profile. Draft v0.2 on 27 September 2026. The first v0.3 draft on 6 October 2026. Renamed UDeep, short for Ultra Deep Range, on 11 October 2026. The v0.3 working draft, the current one, on 24 October 2026." caption="Versions of the draft standard. Until 11 October 2026 it was the Scientific HDR Figure Profile." /> }}

{{ <tiles /> }}

## More detail

<details class="fold"><summary><h2 id="why-i-built-it">Why I built it</h2></summary>

An ordinary figure holds 256 levels and stops at white, so it throws away much of the measurement
behind it. I wanted figures that keep more of that range and say in the file how the data became
brightness. I couldn't find a standard for that, so I started one.

</details>
