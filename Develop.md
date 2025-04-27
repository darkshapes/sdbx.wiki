> [!IMPORTANT]
> We use Python for sdbx, nnll, Zodiac<br>
> and React Flow/Typescript for Singularity

# Development

- >  ### Review the [Contributing documentation ](https://github.com/darkshapes/sdbx/wiki/Contribute)
  > This will help you understand our project's guidelines and what you might enjoy helping with.
  >
  ##

- > Our python tools are set up to use [`uv`](https://github.com/astral-sh/uv#installation). Simply `git clone` a repo:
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
  > ```

  > You can also try Zodiac, sdbx, or nnll commands without any installation:
  > ```
  > uvx --from git+https://github.com/darkshapes/zodiac zodiac
  > ```

- >  #### For singularity :
  > Install [Yarn](https://yarnpkg.com/getting-started/install), [Bun](https://bun.sh/) or use [Node.js](https://nodejs.org/)
  >
  > Clone the repo
  > ```
  > git clone https://github.com/darkshapes/singularity
  > ```
  >
  > Then install and open your dev copy:
  > ```
  > cd singularity
  > yarn install
  > yarn run dev
  > ```
  > Or use `bun` or `npm` as preferred.


> [!TIP]
>
> ### For best results, we recommend using 3D graphics cards for AI work. Please ensure you have the current driver installed for your card. [ [NVIDIA](https://www.nvidia.com/Download/index.aspx)+[CUDA.](https://developer.download.nvidia.com/compute/cuda/12.1.1/network_installers/cuda_12.1.1_windows_network.exe) ] [ [AMD](https://www.amd.com/en/support/download/drivers.html)+[ROCm.](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html) ]
##

<details open><summary>

## Pip Setup<hr></summary>

- > ### Follow the [Python instructions](https://github.com/darkshapes/sdbx/wiki/1-Setup-:-Python#classic-python-installation-method)

- > ### [Install Git](https://github.com/darkshapes/sdbx/wiki/_Setup-:-Git-%E2%80%90Windows-only%E2%80%90) (Windows Only)

- > ### Install [necessary drivers](https://github.com/darkshapes/sdbx/wiki/_Setup-:-GPU-%E2%80%90Linux-or-WSL-only%E2%80%90) (Linux & WSL Only)

  > #### Optional build tool prerequisites
  > Be sure to run these commands in a terminal environment prepped by your compilers of choice (gcc, Visual Studio Code).  
  > ```
  > pip install --upgrade packaging wheel ninja twine
  > ```
  > ```
  > pip install flash-attn --no-build-isolation
  > ```

- > ### Clone your repo(s)

  > #### For sdbx :
  > ```
  > git clone https://github.com/darkshapes/sdbx
  > pip install -e sdbx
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
  > pip install -e "nnll[dev]"
  > ```

</details><br>


> [!WARNING]
> Be aware that even though Zodiac is local first, huggingface/ollama/vllm/operating system may not be set up this way. Zodiac changes the options in Python, but you can also change environment settings to ensure that you are only using cached data before the program launches:
>
> <details ><summary>Linux/MacOS</summary>
>
> ```
> export HF_HUB_DISABLE_TELEMETRY=1
> export export HF_HUB_OFFLINE=1
> ```
>  </details>
>
> <details ><summary>Windows</summary>
>
> ```
> set HF_HUB_DISABLE_TELEMETRY=1
> set export HF_HUB_OFFLINE=1
> ```
>  </details>


### General Development Reference

```
*  Environment   : uv
   Telemetry     : False
HFHub Cache Only : True
*  Logging       : structlog (viztrace on crashes) to `/log` folder
*  Testing       : pytest -vv tests
*  Formatting    : ruff/better align
*  Linting       : ruff/pylint
*  Type Checking : pylance/pyright
*  Spelling      : typos vsc
*  Docstrings    : sphinx
```


### Zodiac CLI Commands
```
zodiac  [-h] [-n] [-t]            = Run Zodiac in the current terminal window
  -h, --help   show this help message and exit
  -n, --net    Allow network access (for downloading requirements)
  -t, --trace  Enable full tracelogging
textual     console [-x EVENTS]  = Run a live console logging session (use before textual --devzodiac/textual serve --dev)
textual     serve [--dev] zodiac = Host a localmachine server (shows CSS edits live, Python edits on refresh)
textual     run --dev zodiac     = Run an instance in command prompt using dev options (shows CSS edits live, relaunch for Python edits)
```


### Zodiac Keyboard Reference

```
        Tab          : Switch Focus
Up/Down Arrow        : Change option
        Enter        : Begin recording audio
        Space        : Playback audio
        Ctrl-Z       : Undo
        Ctrl-Shift-Z : Redo
        ALT-Backspace: Clear input
        ESC          : Cancel Generation
        ESC/Ctrl-Qx2 : Quit
        Ctrl-C       : Copy (only in console mode)
        Ctrl-V/⌘-V   : Paste (only in console mode)
        Ctrl-X       : Cut (only in console mode)
```
### Notes about Zodiac

Zodiac works by graphing available local model services, then pathing a route through the graph to complete the user request. The system relies heavily on the [Textual](https://github.com/Textualize/textual), [dspy](https://github.com/stanfordnlp/dspy), and [networkx](https://github.com/networkx/networkx) libraries.

Currently we support models hosted using:
- [Ollama](https://ollama.com/)
- [LMStudio](http://lmstudio.ai/)
- [Cortex](http://cortex.so)
- [Llamafile](http://github.com/Mozilla-Ocho/llamafile)

Support is being considered for:
[TensorBlock](https://github.com/TensorBlock/TensorBlock-Studio) and [VLLM](https://github.com/vllm-project/vllm) (Compile-only for cpu).

Support is planned for:
- STS/TTS/Image/Video/LoRA models and MLX from Huggingface/CivitAI/ModelScope using <a href="https://github.com/darkshapes/sdbx">sdbx</a>
- Model recognition for non-diffusers standards using <a href="https://github.com/darkshapes/nnll">nnll</a>
- No-code node-graph workflow modification using <a href="https://github.com/darkshapes/singularity">Singularity</a>

As mentioned above, the system can be served to a mobile device on the LAN (textual serve). Because the interface runs in terminal console, Zodiac can also be run via ssh from a remotely-accessed computer.

### nnll CLI commands
```
astra         - Live diagnostic console<br>
nnll-hash    - Hash the layer metadata from models within a directory and write out to console.<br>
nnll-parse   - Process metadata headers from a model file or directory of models and write out to individual JSON files.<br>
nnll-find    - Search a local directory of model layer files (HuggingFace🤗 index.json, JSON from `nnll-parse`)<br>
```
### Notes about nnll
Each module contains 1-5 functions or 1-2 classes and its own test routines. There are multiple ways to integrate nnll into a project (sorted by level of involvement)

- *Recommended* : Add the project as a dependency including only modules that are needed with `"nnll[nnll_04,nnll_16]" @ git+https://github.com/darkshapes/nnll`
- Install the entire project as a dependency via `nnll @ git+https://github.com/darkshapes/nnll`
- Basic clone or fork of the project
-  Use a [submodule](https://github.blog/open-source/git/working-with-submodules/)
- [Filter](https://github.com/newren/git-filter-repo/) a clone of the project to a single subfolder and include it in your own

`nnll` is a 'living' project. Like a spoken language, it evolves over time. For this reason, we prefer 'living' duplications of the repo. If you still want a static hard copy, you are welcome to copy and paste folders or code wherever you please.<br><br>

Discussion topics, issue requests, reviews, and code updates are encouraged. Talk to us in our <A href="https://discord.gg/RYaJw9mPPe">Discord</a> to catch up-to-date information.

### Happy Hacking!

