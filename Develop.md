
# Development

> [!TIP]
> 
> <details><summary>
>
> ### OPTIONAL: Graphics card installation instructions<br></summary>
> <details><summary>
> 
> ## NVIDIA</summary>
> ### [NVIDIA Drivers](https://www.nvidia.com/Download/index.aspx) 
> #### [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads) for gguf support
> linux [```export CMAKE_ARGS="-DGGML_CUDA=on"```] -windows [```setx CMAKE_ARGS="-DGGML_CUDA=on"```] for `OUTETTS` support</details>
>
> <details><summary>
> 
> ## AMD</summary>
> ### [AMD Drivers](https://www.amd.com/en/support/download/drivers.html)
> #### [ROCm/HIP SDK Windows](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html) for gguf support
> #### [ROCm SDK Linux](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/) for gguf support
> linux [```export CMAKE_ARGS="-DGGML_HIPBLAS=on"```] -windows [```setx CMAKE_ARGS="-DGGML_HIPBLAS=on"```] for `OUTETTS` support<br></details>
>
> <details><summary>
>
> ## INTEL</summary>
> ### [INTEL drivers](https://www.intel.com/content/www/us/en/developer/articles/tool/pytorch-prerequisites-for-intel-gpu/2-7.html#driver-installation)<br> </details>
>
><details><summary>
>
> ## APPLE</summary>
> 
> ### [XCode ( via. Developer Site](https://developer.apple.com/download/) | [Via App Store)](https://apps.apple.com/us/app/xcode/id497799835) (40gb) 
> or just open `Terminal` and type:
> ```
> xcode-select --install
> ```
> type ```export CMAKE_ARGS="-DGGML_METAL=on"``` for OUTETTS support<br></details>
> </details>



> [!IMPORTANT]
>
> ## Prerequisites:<br><br>
>
> <details><summary>
>
> ## Windows</summary>
>
> #### [Install Git](https://github.com/darkshapes/sdbx/wiki/_Setup-:-Git-%E2%80%90Windows-only%E2%80%90)<br><br></details>
> <details><summary>
>
> ## Linux</summary>
>
> #### Install `libportaudio2`, [gobject](https://pygobject.gnome.org/getting_started.html#ubuntu-logo-ubuntu-debian-logo-debian),[pycairo](https://pycairo.readthedocs.io/en/latest/getting_started.html)
> ```
> libportaudio2 libgirepository-2.0-dev gcc libcairo2-dev pkg-config python3-dev gir1.2-gtk-4.0
> ```
> </details>
> <details><summary>
>
> ## MacOS</summary>
> Install xcode-select (optionally [brew](https://brew.sh)) from Terminal app:
> ```
> xcode-select --install
> ``` 
> ```
> brew install ffmpeg
> ```
> </details>
> 
> ## All Systems
> Run local providers for LLMs if needed: [Ollama](https://ollama.com/), [LMStudio](http://lmstudio.ai/), [Jan](https://jan.ai) [Cortex](http://cortex.so), [Llamafile](http://github.com/Mozilla-Ocho/llamafile), or [vLLM](https://github.com/vllm-project/vllm)<br>
<br>

- > Our Python tools are set up to use [`uv`](https://github.com/astral-sh/uv#installation). Simply `git clone` a repo:
  > ```
  > git clone https://github.com/darkshapes/nnll
  > cd nnll
  > ```
  > ```
  > git clone https://github.com/darkshapes/zodiac
  > cd zodiac
  > ```
  > ```
  > git clone https://github.com/darkshapes/sdbx
  > cd sdbx
  > ```
  > ```
  > git clone https://github.com/darkshapes/mir
  > cd mir
  > ```
  > then:
  > ```
  > uv sync --group dev
  > ```

  > You can also try commands from Zodiac, MIR, sdbx or nnll without any installation:
  > ```
  > uvx --from git+https://github.com/darkshapes/zodiac zodiac
  > ```

- >  #### For singularity :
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



<details><summary>

## Pip Setup</summary>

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

### [Directions for use](https://github.com/darkshapes/sdbx/wiki/Usage-Guides)

### General Development Reference

```
*  Environment   : uv
*  Logging       : structlog (viztrace on crashes) to `/log` folder
*  Testing       : pytest -vv tests
*  Formatting    : ruff/better align
*  Linting       : ruff/pylint
*  Type Checking : pylance/pyright
*  Spelling      : typos vsc
*  Docstrings    : sphinx
```

> [!IMPORTANT]
> ### Review the [Contributing documentation ](https://github.com/darkshapes/sdbx/wiki/Contribute) for more information.
> This will help you understand our project's guidelines and what you might enjoy helping with.


### Happy Hacking!

