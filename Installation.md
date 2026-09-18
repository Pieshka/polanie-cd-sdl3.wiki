# Desktop (Windows, Mac, Linux)
## Pre-built
### Prerequisites
* A copy of the game's files (likely `Polanie.img` and `Polanie.cue`) or the original CD
* A compatible desktop platform, one of:
  * Windows (x64 or arm64)
  * Linux (x64)
  * macOS (arm64)
* [fre:ac](https://www.freac.org/downloads-mainmenu-33) utility for CD Audio ripping

1. Download the latest CI build for your platform from the [Releases](https://github.com/Pieshka/polanie-cd-sdl3/releases/tag/continuous) page.
2. Extract the contents of the download to a location of your choosing.
3. Mount the game's disk image or insert the CD into the CD drive. Copy the files `FONT.DAT`, `GRAF.DAT`, `PAL.DAT`, `PIC.DAT`, and the directories `DATA` and `LEVELS` to the following locations, depending on your system: 
    * Windows: the folder containing the previously extracted game - that is, the one containing the `polanie` and `polanie-editor2` files.
    * Mac, Linux: `~/Games/PolanieCD/`
4. Launch the fre:ac program, then select File, Add, and Audio CD contents from the top menu bar. If a message about an unknown CD appears, click OK. When asked about AccurateRip, click No. Then, at the bottom of the screen, change the Selected encoder option from MP3 to `FLAC Audio Encoder`. In the output folder, select the `music` directory, which you should create in the same location as the other game files from step 3. Then go to Settings > Output files and change the Filename pattern to `track<track>`. Next, select the conversion option from the action bar. After a moment, all the songs should be saved to your hard drive.
5. You can now run the game by simply executing `polanie` (or `polanie.exe`).

## Build from source

### Prerequisites
* A copy of the game's files (likely `Polanie.img` and `Polanie.cue`) or the original CD
* Git
* CMake
* [fre:ac](https://www.freac.org/downloads-mainmenu-33) utility for CD Audio ripping

The process for building `polanie-cd-sdl3` is much like that of a regular CMake project.
```sh
git clone --recursive https://github.com/Pieshka/polanie-cd-sdl3.git
cd polanie-cd-sdl3
mkdir build && cd build
cmake ..
cmake --build . --parallel
```
After the build process is complete, follow along from step 2 in [the instructions above](https://github.com/Pieshka/polanie-cd-sdl3/wiki/Installation#pre-built).
