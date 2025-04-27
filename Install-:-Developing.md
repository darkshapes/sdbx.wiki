### You will need Python (for sdbx, nnll, Zodiac), or React Flow/Typescript/JS (for Singularity).

- >  ### Review the [Contributing documentation ](https://github.com/darkshapes/sdbx/wiki/Contribute)
  > This will help you understand our project's guidelines and what you might enjoy helping with.
  >
  ##

- > Our python tools are set up to use  using [`uv`](https://github.com/astral-sh/uv#installation). Simply git clone the repo, `cd` into it, then:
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

The remainder of the instructions are devoted to legacy Python methods.

<details><summary>

## Legacy Dev Setup </summary>

- > ### Install build tools
  >
  > Be sure to run these commands in a terminal environment prepped by your compilers of choice (gcc, Visual Studio Code).
  > ```
  > python3 -m venv .venv_dev
  > ```
  > Enable the venv :
  >  Linux & MacOS :
  >  ```
  >  source .venv_dev\bin\activate
  >  ```
  >  Windows powershell:
  >  ```
  >  Set-ExecutionPolicy Bypass -Scope Process -Force; .venv\Scripts\Activate.ps1
  >
  >  ```
  >  Windows (cmd):
  >  ```
  >  .venv_dev/Scripts/activate.bat
  >. ```
  
> [!NOTE]
>
> #### Optional prerequisites
> ```
> pip install --upgrade packaging wheel ninja twine
> ```
> ```
> pip install flash-attn --no-build-isolation
> ```

- > ### Clone your repo(s):

  > #### For sdbx :
  > ```
  > git clone https://github.com/darkshapes/sdbx
  > pip install -e sdbx
  > sdbx
  > ```


  > #### For Zodiac :
  > ```
  > git clone https://github.com/darkshapes/zodiac.git
  > pip install -e "zodiac[dev]"
  > zodiac
  > ```
  > 
  > Furthermore, Zodiac is designed to work on a mobile device using this `serve` command.
  > An independent session can be opened with the method from the same Wi-Fi network using browser or SSH.

  > ```
  > textual serve zodiac
  > ```

  > #### For nnll :
  > ```
  > git clone https://github.com/darkshapes/nnll
  > pip install -e "nnll[dev]"
  > ```

</details><br>


> [!CAUTION]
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

### Happy Hacking!

