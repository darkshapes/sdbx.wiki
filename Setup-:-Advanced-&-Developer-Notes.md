### We code a majority of things in Python (sdbx) and React Flow/Typescript/JS (singularity). Feel free to skill up or guide by example!

- >  ### Review the [Contributing documentation ](https://github.com/darkshapes/sdbx/wiki/How-to-Contribute)
  > This will help you understand our project's guidelines and what you might enjoy helping with.
  >
  ##
- > ### Install any build tools you may need.
  >
  > #### For sdbx : 
  > Be sure to run these commands in a terminal environment prepped by your compilers of choice (gcc, Visual Studio Code).
  > ```
  > python3 -m venv .venv_dev
  > ```
  > Enable the venv :
  >> Linux & MacOS :
  >> ```
  >> source .venv_dev\bin\activate
  >> ```
  >> Windows :
  >> ```
  >> .venv_dev/Scripts/activate
  >> ```

  > #### Optional prerequisites
  > ```
  > pip install --upgrade packaging wheel ninja twine
  > ```
  > #### Install xformers
  > ```
  > pip install xformers
  > ```
  > #### Install flash-attention
  > ```
  > pip install flash-attn --no-build-isolation
  > ```

  > #### For singularity :
  > #### Install [Bun](https://bun.sh/) or use Node.js.
  >
  > Linux & MacOS :
  > ```
  > curl -fsSL https://bun.sh/install | bash
  > ```
  > Windows :
  > ```
  > powershell -c "irm bun.sh/install.ps1 | iex"
  > ```
  ##

- > ### Clone the repo to work on, preferably a recent branch.
  > #### For sdbx :
  > ```
  > git clone https://github.com/darkshapes/sdbx
  > ```
  >

  > #### For singularity :
  > ```
  > git clone https://github.com/darkshapes/singularity
  > ```
  >
  > Then install and open your dev copy with bun
  > ```
  > cd singularity
  > bun install
  > bun run dev
  > ```
  > Replace `bun` with `npm` if you use node.js.

  ### Happy Hacking!

