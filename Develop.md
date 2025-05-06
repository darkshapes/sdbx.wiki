
# Development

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
  > then:
  > ```
  > uv sync
  > uv pip install -e ".[dev]"
  > ```

  > You can also try Zodiac, sdbx, or nnll commands without any installation:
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

> [!TIP]
>
> To use 3D graphics cards, please ensure current drivers are installed.<br>
> 
> ### [NVIDIA Drivers](https://www.nvidia.com/Download/index.aspx) 
> ### [AMD Drivers](https://www.amd.com/en/support/download/drivers.html)
> ### [INTEL drivers](https://www.intel.com/content/www/us/en/developer/articles/tool/pytorch-prerequisites-for-intel-gpu/2-7.html#driver-installation)<br>
> If you are developing or using `.gguf` format, it is likely you will also need to compile with the installed toolkit appropriate for your card.<br>
> ### [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads)<br>
> ### [ROCm/HIP SDK Windows](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html) / [ROCm SDK Linux](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/)<br>
>
> MacOS users with M-series GPU who wish to use `llamafile` with `.gguf` should install XCode Command Line Tools (1.2gb) using `Terminal`:
> ```
> xcode-select --install
> ```
> or via [Apple developer site](https://developer.apple.com/download/), or through the [XCode app](https://apps.apple.com/us/app/xcode/id497799835) (40gb)
> ### 
##

<details open><summary>

## Pip Setup<hr></summary>

- > ### Follow the [Python instructions](https://github.com/darkshapes/sdbx/wiki/_1-Setup-:-Python#classic-python-installation-method)

- > ### [Install Git](https://github.com/darkshapes/sdbx/wiki/_Setup-:-Git-%E2%80%90Windows-only%E2%80%90) (Windows Only)

- > ### Configure [advanced GPU settings](https://github.com/darkshapes/sdbx/wiki/_Setup-:-GPU-Advanced-Setup) (OPTIONAL. Linux, flash-attn, PyTorch compile, etc)

- > ### Clone your repo(s)

  > #### For sdbx :
  > ```
  > git clone https://github.com/darkshapes/sdbx
  > pip install -e "sdbx[dev]"
  > sdbx
  > ```<hr>

  > #### For Zodiac :
  > ```
  > git clone https://github.com/darkshapes/zodiac.git
  > pip install -e "zodiac[dev]"
  > ```
  > 
  > Linux users want to ensure `libportaudio2` is installed via system package manager. This doesn't apply to Windows or MacOS.
  >
  > Ensure [Ollama](https://ollama.com/), [LMStudio](http://lmstudio.ai/), [Cortex](http://cortex.so), [Llamafile](http://github.com/Mozilla-Ocho/llamafile) is running your models of choice. Then use this command to open the terminal client:
  > ```
  > zodiac
  > ```
  > Furthermore, Zodiac is designed to work on a mobile device using the [`serve` command](#zodiac-cli-commands).
  > An independent session can be opened with the method from the same Wi-Fi network using browser or SSH.<hr>

  > #### For nnll :
  > ```
  > git clone https://github.com/darkshapes/nnll
  > ```
  > - bare minimum (no dependencies):
  > ```
  > pip install nnll
  > ```
  > - install select packages:
  > ```
  > pip install -e "nnll[nnll_33,nnll_56]"
  > ```
  > - install all packages :
  > ```
  > pip install -e "nnll[all]"
  > ```
  > - install all + development packages :
  > ```
  > pip install -e "nnll[dev]"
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

