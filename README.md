# Hi, I'm Luiz Junqueira 👋

**Infrastructure & renewable energy investment professional (20+ years, PMP) who builds private, local-first AI tools.**
Zürich, Switzerland · [junqueira.ch](https://www.junqueira.ch) · [LinkedIn](https://www.linkedin.com/in/luizjunqueira/)

I have spent nearly two decades developing, financing and delivering hydropower, solar and gas assets across Latin America, Africa and Europe. Today I combine that domain knowledge with hands-on AI engineering.

## What I'm working on

**Turning expert knowledge into private AI.** Energy and infrastructure companies hold know-how and trade secrets they cannot paste into a public chatbot. I am building the pipeline to make that knowledge usable by AI *on their own infrastructure*:

`recordings / PDFs / documents / subtitles` → **clean Markdown corpus** → **AI revision, checked** ([tcqa](https://github.com/junqueirach/transcript-corpus-qa)) → **RAG** (retrieval-augmented generation) → *later:* **fine-tuning** a model on the company's own material

<p align="center"><img src="assets/pipeline.png" alt="From expert knowledge to private AI" width="900"></p>

## Power systems on a map

Two free public websites that show how a country's power system works, from public data. They come straight from my day job: these are the questions I ask when I look at an energy market. Nothing to install, no account, no cookies. Built with Claude, like the tools below.

| Site | What it shows |
|---|---|
| 🇧🇷 **Atlas SIN** · [open the site](https://junqueirach.github.io/atlas-sin/en/) · [code](https://github.com/junqueirach/atlas-sin) | Brazil's interconnected power system: live generation and flows between regions, reservoirs, spot price and marginal cost, wind and solar curtailment since 2021, plants, lines and substations, and blackouts since 2007. In Portuguese, English and Spanish |
| 🇨🇭 **Netzatlas** · [open the site](https://junqueirach.github.io/netzatlas/en/) · [code](https://github.com/junqueirach/netzatlas) | Switzerland's power system, day by day: generation by source, storage lakes against every year since 2000, exchange with the neighbours, price, winter imports, cantons, plants, lines and substations. In German, French, Italian and English |

Every figure carries its source and its date. When data is missing, the page says so and never fills the gap with a guess.

| Atlas SIN | Netzatlas |
|---|---|
| [![Atlas SIN: plants and grid in Brazil](https://github.com/junqueirach/atlas-sin/raw/main/docs/images/plants-en.png)](https://junqueirach.github.io/atlas-sin/en/?tab=plants) | [![Netzatlas: plants, lines and substations in Switzerland](https://github.com/junqueirach/netzatlas/raw/main/docs/images/grid-en.png)](https://junqueirach.github.io/netzatlas/en/?tab=grid) |

## Projects

All tools were built with Claude (Anthropic) as coding partner. I write the requirements, test on real data and iterate. Every earlier version is kept in each repo's `archive/` folder.

| Project | What it does | Size |
|---|---|---|
| [**TranscriptLab**](https://github.com/junqueirach/transcriptlab) | Whisper transcription with checked model downloads, YouTube/podcast capture and Markdown polishing into a RAG-ready corpus. Windows .exe download in Releases, update check built in | ~34.9k lines, 77 versions |
| [**MD Converter**](https://github.com/junqueirach/md-converter) | PDF/Office/HTML/EPUB, subtitles and more to Markdown with local engines: light ones run in parallel workers, heavy ones (Docling, marker, MinerU, Surya…) in isolated environments with checked installs. Batch queue that survives a restart, quality badges, corpus export. Windows .exe download in Releases, update check built in | ~11.4k lines, 50 versions |
| [**tcqa**](https://github.com/junqueirach/transcript-corpus-qa) | AI revision of speech-to-text transcripts that can be checked: a Claude Code agent corrects a whole corpus and a second agent re-checks every correction; then an offline checker (no AI) proves each transcript changed only what its log says, before the text enters a RAG or fine-tuning corpus | Agent + checker, 14 checks, 238 tests, CI on Ubuntu and Windows |
| [**RadioSave**](https://github.com/junqueirach/radiosave) | Scheduled recorder for online radio: captures interviews and author programs unattended, as raw material for the transcript pipeline. Records every station in its own time zone, resumes dropped streams. Windows .exe download in Releases, update check built in | ~11.4k lines, 7 versions |
| [**Tiny Recorder**](https://github.com/junqueirach/tiny-recorder) | Very light meeting recorder: everything the computer plays and everything you say in one tagged MP3, with no AI and no cloud. Captures meetings and calls as raw material for the transcript pipeline. Windows .exe download in Releases | ~4.3k lines, 5 versions |
| [**SRT Studio**](https://github.com/junqueirach/srt-studio) | Subtitle translation, repair and sync with Claude (formerly SRT Translator): SRT, ASS/SSA, WebVTT and other text formats, sync to another subtitle or to the video's audio, subtitles taken from MKV/MP4, a quality check with a score (reading speed, line length, timing), translations that fit the screen, live pricing and cost estimates. Interface in English, Portuguese and Spanish. Windows .exe and Linux downloads in Releases, updates from the app | ~18.8k lines, 16 versions |

<p align="center"><img src="assets/iterations.png" alt="Iteration history" width="700"></p>

## How I work with AI

- Write a clear brief first, then iterate in small versioned steps
- Give the AI rules it must obey (module boundaries, naming, safety checklists); [MediaClinic](https://github.com/junqueirach/mediaclinic) shows this written contract in practice
- Test on real data, log everything, fix the root cause
- Keep the history public
- Keep confidential data local and secrets out of the code

## Engineering roots

Not everything here is AI. I am a civil engineer by training, and one older project belongs on this page.

**[dlearn-ppd](https://github.com/junqueirach/dlearn-ppd)** is my 2001 civil-engineering graduation project at UNESP Bauru, rebuilt for current machines. It comes from research on dynamic structural analysis: DLEARN, the finite-element program published with T.J.R. Hughes' textbook, extended with Prof. Heitor M. Bottura's Hermitian time-integration algorithms. The pre-processor I wrote in Turbo Pascal generates DLEARN's input files from a question-and-answer dialogue. In 2026 I rebuilt DLEARN with gfortran and, with Claude, added a tested Python rewrite of the pre-processor. Checking my 2001 program against the Fortran exposed three bugs in it, documented in the repo.

## Off the clock

Things I build for myself and for people I know: my own film library, my mother-in-law's embroidery, and my daily bus. They sit apart from the professional pipeline above.

### 🎬 My own media library

One of my hobbies is keeping my films and series in my own offline library: rips of the DVDs and Blu-rays I have bought, served from a home media server or NAS to **Plex, Kodi, Emby or Jellyfin**. I use the tools below every day, and they are built for people who run the same kind of library.

**Why keep your own copies?** Streaming catalogues change without asking you. Titles leave with little or no notice, sometimes in the middle of a series, and the subscription price does not go down when the catalogue shrinks. A disc on my shelf and a file on my disk are still there next year: in the quality I chose, with the audio and subtitle languages I want, with no account, no licence server and no internet connection needed.

The catch is that a big library only works if it is tidy. Missing artwork, wrong IDs, broken metadata files and inconsistent genres make **Plex, Kodi, Emby or Jellyfin** show the wrong movie, or none at all. These tools keep it healthy:

| Tool | What it does |
|---|---|
| [**MediaClinic**](https://github.com/junqueirach/mediaclinic) | For **Plex, Kodi, Emby and Jellyfin users**: scans a movie library, shows every metadata, artwork and video problem in one colour-coded table and fixes the common ones safely. You tick the programs that play your movies (Kodi, Plex, Jellyfin, Emby, Infuse, old Windows media centers): the checks and the file names a fix writes follow what each one really reads, tested on real servers and an Apple TV. Latest release: **v0.20.3**: pick whether a new image becomes the poster, folder.jpg or both, accept one movie as an exception to a rule, move movies you want to delete into a discard folder that the media servers skip (nothing is deleted, Undo moves them back), and folders holding several movies read one row per movie. [Windows .exe and Linux downloads](https://github.com/junqueirach/mediaclinic/releases/latest) |
| [**Kodi Files Generator**](https://github.com/junqueirach/kodi-files-generator) | For **Kodi, Jellyfin and Emby users**: opens a TV series folder, takes the episode data from your own CSV or Excel list or from free sources (TheTVDB pages, TVmaze), and writes every episode and series NFO, XML and image after a preview, with backup and undo. Windows .exe download in Releases |

Subtitles are part of the same job: I use [**SRT Studio**](https://github.com/junqueirach/srt-studio) (formerly SRT Translator, listed under AI projects above) to translate, repair and sync the subtitles of the films I own; [MD Converter](https://github.com/junqueirach/md-converter) turns subtitle files into Markdown for my transcript corpus.

<p align="center"><img src="https://github.com/junqueirach/mediaclinic/raw/main/docs/screenshots/mediaclinic.png" alt="MediaClinic" width="800"></p>

*This is about keeping what I have bought, not about piracy. Rules on copying discs differ by country, so check yours.*

### 🧵 Embroidery: tools for my mother-in-law

My mother-in-law embroiders a lot, and I watch the same difficulties come back: it is hard to see how a design will actually be stitched before the machine runs, and turning a picture into a file the machine can read takes many manual steps. I built two tools from those difficulties, with her as the first tester, and they are now one Windows program: **[Atlan Studio](https://github.com/junqueirach/atlan-studio-download)** (v0.5.0, in English, Portuguese and Spanish). The download is public, with a 30-day trial with everything included; the source code is private.

| Tool | What it does |
|---|---|
| **Catalog and viewer** (was PES Viewer) | All your embroidery designs, from the PC's folders and USB sticks, in one catalog with search, favourites, tags and duplicates. Opens PES and about 40 other formats and shows how a design is stitched: every stitch, colour, trim and jump, the stitching order, the time, the thread used and whether it fits your hoop. The original file is never changed. |
| **Generator** (was PES Generator) | Turns images and names into embroidery files ready for the machine, with a card, the stitching time and a warning when something needs checking; joins designs, converts between 48 file types and copies to the machine's USB stick checking its hoops. The automatic stitching works best for flat-colour drawings and logos and is weaker for photos, so a test stitch on scrap fabric is always advised. |

### 🚌 Pünktli: when my bus really leaves

My bus is always late, and I would rather not wait for it in the cold. **[Pünktli](https://github.com/junqueirach/puenktli)** (v0.3.1) is a tiny always-on-top desktop window for Swiss public transport: it shows the *real*, live departure time of my next bus, tram or train (the operators' predictions, from the open data of transport.opendata.ch), counts down to it with my walking time, and turns orange when it is time to leave. It follows a trip from A to B with the fastest change, or chosen lines at a stop, and the tray icon shows the minutes left. Windows and Linux downloads in Releases, updates from the app. About 2,500 lines of Python, 2 releases.

<p align="center"><img src="https://github.com/junqueirach/puenktli/raw/main/docs/widget-mixed.png" alt="Pünktli at Zürich Oerlikon: a tram, a bus and a train with their real departure times and countdowns" width="413"></p>

## Tech

Python · Tkinter · WASAPI audio capture · Whisper · MarkItDown · Docling · ffmpeg · yt-dlp · pysubs2 · Claude API · Claude Code agents · Markdown pipelines · RAG concepts · Kodi/Plex NFO and XML metadata · Swiss public transport open data · TypeScript · Svelte · d3-geo and SVG maps · ONS, CCEE, EPE and SFOE energy data · pytest · GitHub Actions CI · GitHub Pages · PyInstaller and Nuitka builds for Windows and Linux

## Get in touch

Open to senior roles in infrastructure and renewables, and to conversations about private AI for energy companies.
📧 junqueira.ch@gmail.com · 🌐 [junqueira.ch](https://www.junqueira.ch)
