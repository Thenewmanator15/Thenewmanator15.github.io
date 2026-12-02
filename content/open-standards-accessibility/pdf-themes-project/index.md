+++
title = "Colour themes for PDF"
description = "One PDF that carries its author's own light, dark or higher-contrast themes."
[extra]
start = "2026-10"   # from the repo's first commit; Mathew chose to keep it (12 Nov 2026)
end = "now"
featured = false
milestone = false
role = false
panel = true
skills = ["PDF", "accessibility", "open standards", "Typst"]
text_only = false
my_part = "I built the proof of concept for a proposal to the PDF Association, with a live demo."
result = "A reader that supports themes swaps a small palette instead of inverting the page. Other readers show the page exactly as now."
# Key figures, the size cost first (agreed 12 Nov 2026). pdf-themes README.md lines 35-41, commit 7bb9809:
# theme lab light build 34,839 bytes, all 8 themes 36,576 (+5.0%). It read +4.3% before that commit.
[[extra.readouts]]
label = "size for all 8 themes"
value = "+5.0%"
[[extra.readouts]]
label = "standard themes"
value = "8"   # README.md lines 122-125 and 164-172
[[extra.matrix]]
title = "The standard themes"
sub = "theme"
cols = ["Text contrast", "Who it's for"]
rows = [
  ["Light", "4.5:1", "The author's design."],
  ["Dark", "4.5:1", "Light sensitivity, glare, reading at night, some low vision."],
  ["Light, more contrast", "7:1", "Low vision."],
  ["Dark, more contrast", "7:1", "Low vision with light sensitivity."],
  ["Cream, Peach, Yellow, Turquoise", "4.5:1", "Many readers with dyslexia or visual stress find a tinted background easier."],
]
notes = ["The targets are for body text. Large text may go down to 4.5:1 in the more-contrast themes, or 3:1 in the rest. Each theme's text contrast is measured before it goes in the file."]
[[extra.tiles]]
value = "3"   # README.md line 42 (theme lab) and lines 79-80
label = "PDF engines draw each theme like its own build, pixel for pixel: Poppler, MuPDF and PDFium"
[[extra.tiles]]
value = "4,755 bytes"   # README.md lines 94-98
label = "added to a scanned page for all 8 themes, 3.6% of its size"
[[extra.proof]]
kind = "code"
label = "Code on GitHub"
url = "https://github.com/Thenewmanator15/pdf-themes"
[[extra.proof]]
kind = "document"
label = "Live demo"
url = "https://thenewmanator15.github.io/pdf-themes/"
+++

One file carries every theme its author built. Each theme's colours sit in a small palette.

{{ <figure src="sample-themes.png" alt="Eight thumbnails of the same test page, four across in two rows: Light on white, Dark on near-black, Light more contrast on white, Dark more contrast on black, then Cream, Peach, Yellow and Turquoise tinted pages. Each page has the heading Theme test page, a line chart with three channels, a bar chart and a colour gradient picture. The lines, bars and text change colour to suit each background." caption="The test page in all 8 standard themes. Light and Dark are the author's own builds. The tool worked out the other six from them." /> }}

## How it works

{{ <chart name="pdf-themes-merge" alt="Flow diagram. The author's builds, one per theme (Light, Dark and up to 6 more), go into a merge that turns every colour into a palette entry. The result is one themed PDF. It stores the text and shapes once. It lists its themes under /XXThemes. A reader that knows themes swaps the theme's Replace pairs for the theme picked. Any other reader shows the default colours, exactly as today." caption="How a themed file is made and read. The builds may differ only in colour and pictures." /> }}

## Measured

{{ <chart name="pdf-themes-size" alt="Bar chart of file size for the theme lab, one page of plots. Light build alone 34,839 bytes. Themed file with Light and Dark 35,483 bytes, 1.8% more. Themed file with all 8 themes 36,576 bytes, 5.0% more. The 8 builds as separate files 276,935 bytes, about eight times as much." caption="File size of the theme lab, a one-page Typst document of plots built once per theme. One file with all 8 themes is 5.0% bigger than the light build alone." /> }}

{{ <chart name="pdf-themes-contrast" alt="Bar chart of the lowest text contrast in each theme on the test page, with a tick at each theme's target. Light 5.07 to 1, Dark 6.63, Light more contrast 7.18, Dark more contrast 8.18, Cream 4.58, Peach 4.69, Yellow 4.61, Turquoise 4.66. The targets are 7 to 1 for the two more-contrast themes and 4.5 to 1 for the rest. Every bar passes its tick." caption="The lowest text contrast in each theme on the test page. The tick is the theme's target." /> }}

{{ <tiles /> }}

## Who each theme is for

{{ <matrices /> }}

## More detail

<details class="fold"><summary><h2 id="why-i-built-it">Why I built it</h2></summary>

PDF readers that offer a dark mode make it up themselves. They invert the page or swap its
colours, which spoils charts. Readers who need more contrast or a tinted background get the same
treatment. The file has no way to say how it should look in the dark, so I built one. My own CV is a tagged, accessible PDF, so this felt like the next step.

</details>
