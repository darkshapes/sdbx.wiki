- >  ### Review the `CONTRIBUTING.md` documentation 
  > This will help you understand our project's guidelines and what you might enjoy helping with.
  > [CONTRIBUTING.md](https://github.com/darkshapes/singularity/blob/170209d99430315406102e8329e24dd01df9e5c7/CONTRIBUTING.md)
  >
  ##
- > ### Install any build tools you may need.
  >
  > #### For sdbx : 
  > Be sure to run these commands in a terminal environment prepped by your compilers of choice (gcc, Visual Studio Code).
  > #### Install prerequisites (optionally, [poetry](https://python-poetry.org/docs/#installing-with-pipx))
  > ```
  > python3 -m venv .venv_dev
  > pip install --upgrade packaging setuptools wheel ninja twine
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
  >

  ### Happy Hacking!

