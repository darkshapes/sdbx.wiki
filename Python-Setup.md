<a name="python" />

> [!IMPORTANT]
>
> *Do not use the same virtual environment as an existing ComfyUI or SDWebUI installation.*
>
##
> [!TIP]
>
> We recommend running this command from an easy to remember location while avoiding `/home`, `/Program Files`, `/Windows`, and other protected directories.
##
   >
1. > ### Create a virtual environment in your current directory
   >
   > ```
   > python -m venv .venv
   > ```
   > OR
   > 
   > ```
   > python3 -m venv .venv
   > ```
   >   ##

2. > ### Activate the environment
   > ##### - Windows
   > ```
   > .venv\Scripts\activate
   > ```
   > ##### - Linux, MacOS and WSL
   > ```
   > source .venv/bin/activate
   > ```
   > ##
   
3. > ### Install PyTorch
   > ###### - NVIDIA: 
   > ```
   > pip install torch==2.4.0+cu121 torchvision torchaudio --index-url=https://download.pytorch.org/whl/cu121
   > ```
   > ###### - AMD Linux: 
   > ```
   > pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/rocm6.0
   > ```
   > ###### - AMD Windows:
   > ``` 
   > pip install torch-directml
   > ```
   > ###### - MacOS/CPU:
   > ```
   > pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cpu
   > ```
   > ##
4. > ### Install xformers
   > ```
   > pip install xformers --index-url https://download.pytorch.org/whl/xformers/
   > ```

   <a name="singularity" />

### Shadowbox

5. > #### Once PyTorch and Friends are installed, clone the 'sdbx' repo to install Shadowbox to your current directory.
   > ```
   >  git clone -b x/node-buildout https://github.com/darkshapes/sdbx/
   >  ```
   > ##
   
6. > #### Install the system
   > ```
   > cd sdbx
   > pip install -e .
   > ```
   > ##

7. #### Launch Shadowbox
   > ```
   > sdbx
   > ```
   > ##
   
   > #### Your browser will open to [127.0.0.1:8188](https://127.0.0.1:8188)

# Done!

[Additional Advanced & Developer Setup](https://github.com/darkshapes/sdbx/wiki/Setup-:-Advanced-&-Developer-Notes)