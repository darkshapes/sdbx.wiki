

# Setup

> [!IMPORTANT]
> ### Prerequisites:
> <details><summary>Windows 10+ <h6>- show</h6></summary>
>
> ****[Install Git](https://github.com/darkshapes/sdbx/wiki/_Setup-:-Git-%E2%80%90Windows-only%E2%80%90)****<br><br></details>
> <details><summary>Linux <h6>- show</h6></summary>
>
> ****Install [libportaudio2](https://files.portaudio.com/download.html), [ffmpeg](https://ffmpeg.org/download.html) [and toga](https://toga.readthedocs.io/en/latest/reference/platforms/linux.html)****</details>
> <details><summary>MacOS 13+ (Ventura-Sequoia) <h6>- show</h6></summary>
>
> ****Install xcode-select (optionally [brew](https://brew.sh)) from Terminal app:****
> ```
> xcode-select --install
> ``` 
> ```
> brew install ffmpeg
> ```
> </details>
<br>

> [!TIP]
> 
> <details><summary>
>
> #### OPTIONAL: Graphics card installation instructions <h6>- show</h6>
> </summary>
> <details><summary>
> 
> ### NVIDIA <h6>- show</h6></summary>
> #### [NVIDIA Drivers](https://www.nvidia.com/Download/index.aspx) 
> ##### [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads) for gguf support
> linux [```export CMAKE_ARGS="-DGGML_CUDA=on"```] -windows [```setx CMAKE_ARGS="-DGGML_CUDA=on"```] for `OUTETTS` support</details>
>
> <details><summary>
> 
> ### AMD <h6>- show</h6></summary>
> #### [AMD Drivers](https://www.amd.com/en/support/download/drivers.html)
> ##### [ROCm/HIP SDK Windows](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html) for gguf support
> ##### [ROCm SDK Linux](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/) for gguf support
> linux [```export CMAKE_ARGS="-DGGML_HIPBLAS=on"```] -windows [```setx CMAKE_ARGS="-DGGML_HIPBLAS=on"```] for `OUTETTS` support<br></details>
>
> <details><summary>
>
> ### INTEL <h6>- show</h6></summary>
> #### [INTEL drivers](https://www.intel.com/content/www/us/en/developer/articles/tool/pytorch-prerequisites-for-intel-gpu/2-7.html#driver-installation)<br> </details>
>
><details><summary>
>
> ### APPLE <h6>- show</h6></summary>
> Open `Terminal` and type:
> ```
> xcode-select --install
> ```
> type ```export CMAKE_ARGS="-DGGML_METAL=on"``` for OUTETTS support<br><br>
> If you have XCode or are interested in Apple's code editor, you can opt to use that instead. [XCode ( via. Developer Site](https://developer.apple.com/download/) | [Via App Store)](https://apps.apple.com/us/app/xcode/id497799835) (40gb) 
</details>
> </details>



 Our Python tools use [`uv`](https://github.com/astral-sh/uv#installation). Use a terminal to `git clone` a project:
- > The main Shadowbox repo 
  > ```
  > git clone https://github.com/darkshapes/sdbx
  > cd sdbx
  > ```
  >
  > Windows systems only:
  > ```
  > uv python install 3.12
  > uv python pin 3.12
  > ```
  >
  > then:
  > ```
  > uv sync --group dev --extra cuda
  > ```
  > If you have a different graphics card (or none), replace `cuda` with ```xpu```,```mps```, ```rocm```, or just use ```cpu```

Once installed, activate the python environment in
- >
  > Linux/Macos:
  > ```
  > source .venv/bin/activate
  > ```
  
  > Windows Powershell:
  > ```
  > Set-ExecutionPolicy Bypass -Scope Process -Force; .venv\Scripts\Activate.ps1
  > ```

You can also run a single session without installation (from sdbx, Zodiac, or nnll):
- > Run Shadowbox without installing
  > ```
  > uvx --from git+https://github.com/darkshapes/sdbx sdbx
  > ```

<details><summary>

## Other projects [Optional]</summary>

  >
  > These repos may be cloned separately to work on individual components of Shadowbox
  > ```
  > git clone https://github.com/darkshapes/nnll
  > cd nnll
  > ```
  > ```
  > git clone https://github.com/darkshapes/zodiac
  > cd zodiac
  > ```
  > ```
  > git clone https://github.com/darkshapes/mir
  > cd mir
  > ```
  > then:
  > ```
  > uv sync --group dev
  > ```

  >  #### For singularity :
  > We use [Bun](https://bun.sh/) for TypeScript/React projects.
  >
  > Clone the repo
  > ```
  > git clone https://github.com/darkshapes/singularity
  > ```
  >
  > Then install and open your dev copy:
  > ```
  > cd singularity
  > bun install
  > bun run dev
  > ```
  > </details>


<details><summary>

## Alternative Pip Setup [Legacy, Not recommended..]</summary>

- > ### Follow the [Python instructions](https://github.com/darkshapes/sdbx/wiki/_Setup-:-Python#classic-python-installation-method)

- > ### Configure [advanced GPU settings](https://github.com/darkshapes/sdbx/wiki/_Setup-:-GPU-Advanced-Setup) (OPTIONAL. Linux, flash-attn, PyTorch compile, etc)

- > ### Clone your repo(s)

  > #### For sdbx :
  > ```
  > git clone https://github.com/darkshapes/sdbx
  > pip install -e "sdbx[dev]"
  > sdbx
  > ```<hr>

  > #### For nnll :
  > ```
  > git clone https://github.com/darkshapes/nnll
  >  pip install -e "zodiac[dev]"
  > ```

  > #### For mir :
  > ```
  > git clone https://github.com/darkshapes/nnll
  >  pip install -e "zodiac[dev]"
  > ```

  > #### For Zodiac :
  > ```
  > git clone https://github.com/darkshapes/zodiac.git
  > pip install -e "zodiac[dev]"
  > ```
</details><br>

# [Directions for use](https://github.com/darkshapes/sdbx/wiki/Usage-Guides)


### Happy Hacking!

