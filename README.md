# JarvisForgeUA

I build small, offline tools for video editors and subtitle translators.

## [CueCheck](https://github.com/JarvisForgeUA/cuecheck) · Subtitle quality control

A caption appears a tenth of a second too early. Finding it by replaying a long video takes time. CueCheck points to the line in the subtitle file.

```console
$ python cuecheck.py demo.srt
demo.srt:6 overlap
```

In the [sample file](https://github.com/JarvisForgeUA/cuecheck/blob/main/demo.srt), the first caption ends at **00:02.000** and the next starts at **00:01.900**. Move the second start forward by 100 ms and the check passes.

**Python 3.10+** · No dependencies · Batch checks · JSON output · MIT

[Try the example](https://github.com/JarvisForgeUA/cuecheck#try-it) · [Українською](https://github.com/JarvisForgeUA/cuecheck#українською) · [По-русски](https://github.com/JarvisForgeUA/cuecheck#по-русски)

## Collaborate

I’m looking for examples of how different editors export SRT files. If a valid file triggers a warning, [open an issue](https://github.com/JarvisForgeUA/cuecheck/issues) with the editor name, two anonymized captions and the output you expected. Please keep client footage and private transcripts out of public reports.
