# Changelog

Error codes, JSON field names and the film grain table format stay compatible within a major version. Messages meant for people may change in any release.

## 0.6.0 - 2026-12-18

### Changes

- `apply` steps the seed by 3381 per frame within a table entry, in the order frames are shown, as SVT-AV1-Essential does with `--fgs-table`. It added 40503 for every millisecond from the start of the entry. The first frame of an entry still gets the entry's seed. A table now gives the same seeds in regrain and in that encoder.

### Fixes

- `export` merged frames with the same parameters whatever their seeds, so a table with an entry for every frame, as SvtFgEssential writes, lost all seeds but the first of each run. Applying the exported table again gave those frames other seeds than the table had, which changes the grain where the seeds were chosen with `--seed` or `--seed -1`. Frames now stay in one entry only when their seeds step as `apply`, SVT-AV1-Essential or libaom step them, or as regrain 0.5 and earlier did. Other seeds keep an entry for each frame, and applying the exported table again gives every frame its seed.

## 0.5.2 - 2026-12-17

### Fixes

- `apply` accepts tables that start with entries without grain or parameter lines, as SvtFgEssential writes for frames without grain. A later entry that applies grain must provide parameters before any entry can reuse them.

### Other changes

- Updated `anyhow`, `clap`, `clap_complete`, `clap_mangen` and `ctrlc`, along with their locked dependencies.

## 0.5.1 - 2026-11-30

### Fixes

- `diff --allow-vfr` stopped with `frame_rate_mismatch` when the two videos state different nominal frame rates, as a variable frame rate source and its denoised encode can. A Blu-ray remux of mostly 24000/1001 film with 30000/1001 stretches can be stated as 29.970 fps, while mkvmerge states the encode's most common gap, rounded to a millisecond, as 23.810 fps. Their frames are paired in order, so regrain now accepts different rates there and reads the frame times of both videos to find them, then stops with `frame_count_mismatch` when the frame counts differ. Constant frame rate videos with different rates are refused as before.

## 0.5.0 - 2026-11-17

### Changes

- `diff` measures the grain a denoiser took away rather than the difference between the two videos. Most denoisers weaken the finest grain instead of removing it, so part of it stays in the picture, and the difference then holds less grain than was taken away and leans to the coarser grain that was removed in full. regrain put back grain of that strength and pattern, which left the picture weaker and coarser than the source. It now measures how much more the source varies than the denoised picture, and how much more alike its neighbouring pixels are, in every flat block. On a 1080p film scan in H.264 with rabbit-denoise, the grain put back went from 22 to 8 per cent weaker than the source's and finer, from 0.52 to 0.47 neighbouring pixel likeness where the source has 0.38. With NL4D it went from 10 per cent weaker to the source's strength. Tables measured against an encode, which removes the grain it smooths in full, stay about the same.
- The README's workflow measures the grain against the encode rather than the denoised video, so the table also holds the grain the encoder smoothed away. Measuring against the denoised video still works.

## 0.4.0 - 2026-11-16

### Changes

- `apply` and `export` count frame times as libaom does when it encodes with a table: from the first frame, rounded down. regrain rounded them up and counted from the time stamp zero, so `export` of an IVF or MP4 encode placed two of every three changes at 24000/1001 one tick after the time libaom uses, and libaom read such a table with each entry one frame longer. A raw IVF stream that starts later than zero had every entry shifted.
- Constant frame rate video gets the exact time of each frame, worked out from its frame number, so Matroska's millisecond time stamps no longer move a frame across a table boundary. This also holds for an MP4 remuxed from Matroska, which keeps the rounding. A video counts as constant frame rate when every frame sits within a millisecond of a frame of the lowest fitting frame rate among `--fps`, the common rates from 15 to 240 and the one the time stamps give. Frames may be skipped, but not repeated. Variable frame rate video keeps its time stamps.
- A table entry that ends up to a millisecond after a frame ends at that frame, as an entry that starts that close to a frame already started there. Tables that regrain 0.3 exported, or that grav1synth writes, round frame times up, and tables taken from Matroska round them to milliseconds, so their ends sit just after the frame they were written for. With exact frame times that frame would have kept the grain of the entry before a gap. Tables with exact frame times, as libaom and `diff` write them, are read as before.

## 0.3.9 - 2026-11-16

### Fixes

- `apply` gave grain to the frame a table entry ends at when no entry starts there, such as the last frame of a video whose table ends where that frame starts. Matroska rounds frame times to milliseconds, so at 24000/1001 it can store that frame up to half a millisecond before the end, and regrain counted it as inside the entry. `export` then showed the entry one frame longer than the table. regrain now tells from the uneven steps between frame times that the container rounded them, and counts a frame that rounding can have moved before an end as at the end. Containers that store exact times, such as IVF and MP4, look entries up as before.

## 0.3.8 - 2026-11-12

### Changes

- `diff` puts back grain that shimmers as much as the source's, not more. AV1 draws a new grain pattern for every frame, but part of a source's grain often stays in place from one frame to the next. The grain was put back at the strength of a single frame, so it changed two to three times more between frames than the source's and drew the eye. In a still shot of an anime Blu-ray, the source's grain changed by 0.44 between frames and the grain regrain put back by 0.88. regrain now compares the grain of consecutive frames where the picture stands still and scales each scene's grain to match, here to 0.55. `--full-strength` keeps the strength of a single frame, and `-v` shows each scene's scale as `strength`.

## 0.3.7 - 2026-11-11

### Fixes

- `diff` stopped with `size_mismatch` on a source whose Matroska track has a pixel crop, such as a UHD Blu-ray remux of a 4:3 show stored as 3840x2160 with 480 pixels cropped from each side. ffprobe reports the stored size, but ffmpeg applies the crop when decoding and hands back 2880x2160 frames, so regrain compared the denoised video against a size the source never has. regrain now takes the container crop off the probed size, as ffmpeg does, and `--crop` counts in the picture that is left.

## 0.3.6 - 2026-11-08

### Fixes

- `diff` drew grain coarser and more clumped than the source's. Every flat block counted almost the same in the grain pattern, so faint blocks decided it in scenes with large dark areas, where an encoder or denoiser also smooths dim texture and leaves a coarser difference. In a dark scene of an anime Blu-ray with fine grain, neighbouring grain pixels were alike by 0.11 in the source and by 0.25 in the encode, and still by 0.16 three pixels apart where the source had 0.03. regrain now measures the pattern over the grain of all blocks together, so blocks with strong grain decide it, and takes out the slope of each block first. The same encode now has 0.14 and 0.06.
- `diff --start` began one frame late when the container stored the first frame's timestamp rounded down, as Matroska does in milliseconds for about half the frames at 23.976 fps. Both videos started on the same later frame, so the pairing stayed right, but the table described the video one frame later than asked. regrain now seeks halfway to the frame before, as it already did for every later part of the video.

## 0.3.5 - 2026-11-08

### Fixes

- `diff` gave pure black grain when a scene also had a few flat blocks just below black, as an encode measured against its source often has. The grain was cut to zero only below the darkest measured level, so those few blocks moved the cut under black, and the decoder then drew the grain of the darkest point on every black frame. regrain now counts measured blocks by level, as it counts the grain free ones, and places the cut where it keeps the most blocks right. The same rule now also cuts the grain at clipped white instead of drawing it there. The levels next to a cut keep the grain measured at them, so a highlight just under clipped white gets its own weaker grain and not that of the brighter mid tones.
- `diff` measured an 8 bit source against a 10 bit encode with the rounding of the source's own 8 bits counted as grain, a deviation of 0.29 on the 0 to 255 scale. A screen rounds the output to whole steps again, so faint grain came out too strong: a clean logo got 0.53 where the source had 0.38. regrain now takes that rounding away, unless `--scale` filters the source at the measured depth.

## 0.3.4 - 2026-11-07

### Fixes

- `diff` read every part of an IVF file after the first one starting one frame early, so an AV1 encode measured against its source failed with `misaligned` at the first stretch with enough motion to show it. ffmpeg keeps the frame still on screen at the seek time when frames carry a duration, as in IVF, and drops it when they do not, as in most Matroska files. regrain now seeks two frames early and picks the first frame by its own timestamp, so both kinds of file land on the same frame.

## 0.3.3 - 2026-11-03

### Features

- `diff --allow-vfr` accepts variable frame rate videos whose frames match one to one, such as a source with 24 and 30 fps stretches and an encode of it fed to the encoder frame by frame. regrain reads the timestamp of every frame and seeks to it, pairs the frames in order and times the table at the nominal frame rate. Before, such a source had to be remuxed to a constant frame rate first.

## 0.3.2 - 2026-10-23

### Features

- `apply`, `remove` and `export` report progress: `start` and `progress` events with `--progress json`, with the `stage` they are in (`read`, `write` or `verify`) and a `percent` for the whole command, and a progress line on standard error with text output. Verifying, which decodes the whole output with dav1d, reports the frames decoded. With `--progress json`, their output now begins with a `start` event.
- `diff --scale WIDTHxHEIGHT` scales the source with Lanczos after `--crop`, for a denoised video or encode that was downscaled, such as a 4K original encoded at 1080p. Before, the source had to be scaled into a lossless copy first. Only frames a sampled scan measures are scaled. The table is the same as with a source scaled beforehand.

### Other changes

- Uses rabbit-av1 0.1.2, whose decoder check reports the frames it has decoded.

## 0.3.1 - 2026-10-23

### Features

- `stats` and `check` run on every available thread, or as many as `-j, --threads` gives, and report `start` and `progress` events with `--progress json` and a progress line on standard error with text output.
- With `--progress json`, the output of `check` now begins with a `start` event, before the first `finding`. A table that is done before the first progress report gets no `progress` events.

### Performance

- `stats` builds its grain templates with the rows above each row added up in loops that vectorize, and draws the Gaussian values its templates share only once. `check` simulates filters the same way. On a table with an entry for every frame of a two hour film, about 172,000 entries, `stats` went from about 16 minutes to 16 seconds and `check` from 160 to 7 seconds with 16 threads. The output is the same to the last digit.
- `stats` keeps the grain at every brightness level only with `--curves`, and writes its JSON summary entry by entry. A 172,000 entry table with `--curves` took 10.6 GB of memory and now takes 2.2 GB, and 150 MB without `--curves`.

## 0.3.0 - 2026-10-23

### Features

- `check` lists every problem in a film grain table, with the entry, the line it starts on and its start time. Errors are what `apply` refuses, such as parameters outside what AV1 allows, scaling points out of order or overlapping entries. Warnings mark tables that `apply` accepts with other grain than they seem to describe: chroma points that 4:2:0 AV1 drops, seed 0, which gives luma a constant offset instead of grain, an unstable filter, whose grain grows across the template and looks patchy, and stretches without any entry. With `--progress json` every problem is a `finding` event with a stable code. `--fix` writes a corrected table when every error can be corrected.
- Errors in a table name the line they are on.
- Tables are written in the layout of the FGS table convention, with parameter lines indented by two spaces and single spaces between values. libaom, SVT-AV1 and grav1synth read it as they read libaom's layout with tabs, which regrain still reads.
- Comments above the `filmgrn1` line are skipped. `check` warns about them, because libaom then encodes without grain and SVT-AV1 and grav1synth refuse the table, and `--fix` drops them. Other versions such as `filmgrn2` and a second header are refused.
- `check` warns about entries with `update_parameters` 0. regrain gives them the parameters of the entry before, as the convention says, but libaom gives them no grain. `--fix` writes the parameters out.

### Fixes

- Tables with entries that end where they start are read. Such entries cover no frame and are ignored, as libaom ignores them. Before, `apply` and `stats` refused the whole table. Netflix's film grain table for Dune: Part Two has 30 of them.
- When ffmpeg fails at the end of reading the input, `apply` and `remove` delete the output they were writing instead of leaving a `.part` file behind.

### Other changes

- [docs/filmgrn1.md](docs/filmgrn1.md) describes the table format as regrain reads and writes it, and what libaom, SVT-AV1 and grav1synth do with a table, as measured.
- The AV1 parsing, IVF, Annex B and container code moved into the [rabbit-av1](https://crates.io/crates/rabbit-av1) library, which retone uses too. Outputs, error codes and messages stay the same.

## 0.2.3 - 2026-10-16

### Features

- `stats --curves` shows the grain at every brightness level from 0 to 255 for luma, Cb and Cr, as a deviation and as the peak for the entry's seed. The peak comes from grain templates built bit for bit as an AV1 decoder builds them. Chroma curves follow the chroma multipliers and offsets of the entry, with neutral chroma. On a test video decoded with dav1d the deviation matched within 1.5% and the peak exactly. Editors can plot these instead of reimplementing film grain synthesis.
- `stats --progress json` gives each entry's `seed`.

### Fixes

- `stats` builds the scaling function with the integer steps of an AV1 decoder instead of exact interpolation, so brightness levels between two scaling points show what the decoder really adds. Those values change by up to about 2%, for example 0.383 to 0.390 at brightness 224 for `generate --strength 0.5`. Values at the scaling points themselves do not change.

## 0.2.2 - 2026-10-15

### Features

- `apply --static-grain` gives every frame of a table entry the entry's seed instead of a new seed per frame, so the grain pattern stands still.

## 0.2.1 - 2026-10-15

### Fixes

- `diff` could write a scene with 15 luma scaling points, one more than AV1 allows, and `apply` then refused the table with `too many luma scaling points (15, limit 14)`. Room for the points that cut grain to zero at black or white was set aside from the measured levels before they were reduced to fit the limit. When the reduction dropped the darkest or brightest level and the constant level sat right next to it, one more point was added than was set aside. The points are now counted against the reduced levels, so a scene never has more than 14. Scenes that stayed within the limit give the same tables as 0.2.0.
- Reading a damaged table with a negative or very large point count no longer panics in debug builds. It is rejected as a table whose point count does not match its values, as release builds already did.

## 0.2.0 - 2026-10-15

### Features

- `generate` writes a table without measuring a video, with `--strength` for a grain deviation on the 0 to 255 scale or `--iso` for camera sensor noise after libaom's photon noise model. `--size fine|medium|coarse` sets how large the grain is and `--chroma` adds chroma grain. regrain builds the grain the way a decoder does, so the decoder output has the requested strength.
- `diff --just-enough` puts back only enough grain to hide banding: the measured grain, limited to a deviation of 0.5 on the 0 to 255 scale or the value given. On a dark gradient shown in 8 bit, it took the banding from 0.24 levels to 0.09, the same as the encode itself has in 10 bit.

### Fixes

- 0.1.3 cut the grain one level above the black or white of letterbox bars, to cover encoders that miss black by one level next to the picture. That level is also where pure black picture areas with grain sit, and on a letterboxed anime clip the error in the picture rose from 2.4% to 4.8% for almost no gain in the bars. The grain is now cut at the level of the bars only, which gives 3.0% in the picture and no grain in the bars. Picture areas at exactly that level still lose their grain, since AV1 sets grain by brightness alone.

### Tests

- `scripts/accuracy.py` has two more columns. `vs source` compares the noise in the grained decode with the noise in the source, so it also counts grain the encoder smoothed away, and a row for the encode without grain shows how much is missing to begin with. `spill` is the grain added where the source is perfectly constant, which the error never looked at.

## 0.1.3 - 2026-10-14

### Fixes

- Letterbox bars, black frames and other areas without grain in the source got grain in the encode. AV1 gives every brightness below the darkest measured level the grain of that level, so black bars at 16 got the grain of the darkest picture area, as strong as in the picture itself on a test with a grey picture between bars. `diff` now notes the levels where the source is perfectly constant and sets the grain to zero there when they lie outside the measured levels, one level further in to cover encoders that miss black by one level next to the picture. The same holds for constant white. Scenes without such areas give the same tables as 0.1.2.

## 0.1.2 - 2026-10-14

### Fixes

- `diff` compared the wrong frames when the source video starts later than its container, which is common in Blu-ray remuxes whose audio starts first. Every chunk after the first was read a few frames early in the source, so grain was measured on frames that did not match. Often this ended with `misaligned` partway through the video, even though both videos were in step. Seeks now count from the first frame of the video, so every chunk starts on the frame it should. Videos whose video track starts with the container give the same tables as 0.1.1.

## 0.1.1 - 2026-10-14

### Fixes

- `diff --no-chroma` measured luma grain too strong, by 20% to 35% on the test material, because ffmpeg stretched luma to full range while converting to gray. Videos are now decoded in their own format and regrain keeps only the luma, so `--no-chroma` measures the same luma as a run with chroma. Results are also the same whether the denoised video comes from a file or from standard input. Runs without `--no-chroma` give the same tables as 0.1.0.

## 0.1.0 - 2026-10-14

First release.

### Commands

- `diff` measures the grain a denoiser removed and writes a film grain table, one entry per scene.
- `apply` writes a table into an AV1 video, with `--verify` to read the result back and decode it with dav1d before keeping it.
- `export` reads the table out of an AV1 video.
- `remove` takes film grain synthesis out of an AV1 video.
- `stats` shows every table entry with the grain strength a decoder produces.
- `completions` and `manual` print shell completions and the manual page.

### Measuring

- Native bit depth, multithreaded, with `--scan full`, `half`, `quarter` and `eighth`.
- Grain strength is the mean block strength per brightness level, leaving out blocks far above the median.
- `--output-depth` sets the bit depth of the encode the grain goes into, so rounding in the decoder is accounted for.
- Chroma grain is measured only where luma is flat as well.
- Flat blocks use a fixed limit. Scenes with too few of them, such as foliage, also use loosely flat blocks.
- The denoised video can come from standard input as y4m.
- Short intra only videos are split into more chunks, so every thread has work.
- The two videos are checked frame by frame and `diff` stops with `misaligned` when they are off by a frame.
- Videos with a variable frame rate are refused with `variable_frame_rate`.
- `--crop`, `--start` and `--duration` measure part of a video without making copies.

### Writing grain

- Frames that share parameters with a reference frame point at it instead of repeating them.
- Every frame gets the grain of the time it is shown, also when it is decoded earlier.
- Tables from any tool are made to follow the AV1 rules for the video's format.
- Tables written by libaom with entries that reuse earlier parameters are read correctly.
- An empty table gives the input without grain.
- IVF, low overhead OBU streams and Annex B are read and written directly. `--fps` sets the frame rate for streams without timestamps.
- MKV, WebM and MP4 are muxed from a finished video file, so ffmpeg interleaves the tracks by time.
- Outputs and tables are written under a temporary name, so a failed write leaves nothing behind.

### Output

- `--progress json` writes one JSON object per line, `-q` prints only errors.

### Project

- MIT licence.
- Every failure has a stable error code. Cancelling with Ctrl+C or SIGTERM stops ffmpeg, removes partial output and exits with code 130.
