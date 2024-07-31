##

> [!TIP]
>
> ##### For best results, we recommend using Shadowbox with 3D graphics cards. Please ensure you have the current driver installed for your card. [NVIDIA.](https://www.nvidia.com/Download/index.aspx) [AMD.](https://www.amd.com/en/support/download/drivers.html)
##

<details open><summary>

## Linux<hr></summary>
</details>

> [!NOTE]   
> ### Linux users should update and upgrade repository
> ###### - ***WSL***/Ubuntu/Debian:
> ```
> sudo apt-get -y update & sudo apt-get -y upgrade
> ```
> ###### - Redhat/Fedora:
>  ```
>  sudo dnf update & sudo dnf upgrade
>  ```
> ###### - Arch:
>   ```
>  sudo pacman -Syu
> ```
> ##
> 

<a name="python" />

   >
1. > ### Python - Create a virtual environment in your current directory
   >
   >   ##

> [!IMPORTANT]
>
> *Do not use the same virtual environment as an existing ComfyUI installation.*
>
##

> [!TIP]
>
> We recommend running this command from an easy to remember location while avoiding `/home`, `/Program Files`, `/Windows`, and other protected directories.
> ```
> python3 -m venv .venv
> ```
##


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
   > pip3 install torch==2.3.0+cu121 torchvision torchaudio --index-url=https://download.pytorch.org/whl/cu121
   > ```
   > ###### - AMD Linux: 
   > ```
   > pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/rocm6.0
   > ```
   > ##### - AMD Windows:
   > ``` 
   > pip install torch-directml
   > ```
   > ###### - MacOS/CPU:
   > ```
   > pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cpu
   > ```

##

<a name="singularity" />

### Shadowbox


5. > ### Once PyTorch and Friends are installed, clone the 'sdbx' repo to install Shadowbox to your current directory.
   > ```
   >  git clone https://github.com/darkshapes/sdbx.git
   >  ```
   > ##### Anticipated functionality of [ComfyUI](https://github.com/comfyanonymous/ComfyUI) will also allow you to run Singularity from command line.
   > ##
   
5. > ### Install from the requirements.txt file
   > ```
   > cd sdbx
   > pip install --no-build-isolation -r requirements.txt
   > ```
   > ##

<details><summary>

- Linux/WSL Developer Notes

</summary>

 - > ##### Install build tools. WSL users should run in a Visual Studio Code prompt environment.
   > ```
   > pip install packaging wheel ninja
   > ```
- >  ##### Install xformers
   > ```
   > pip install xformers==0.0.26.post1
   > ```
   > ##
- > ##### Install flash-attention
   > ```
   > pip install flash-attn --no-build-isolation
   > ```
</details>

6. ### Launch Shadowbox
   > ```
   > python main.py --output-directory /YOUR_FOLDER_NAME --input-directory /YOUR_FOLDER_NAME/input
   > ```
   > ##### AMD DIRECTML
   > ```
   > python main.py --directml --output-directory /YOUR_FOLDER_NAME --input-directory /YOUR_FOLDER_NAME/input
   > ```
   > ##### OLDER COMPUTERS
   > ```
   > python main.py --force-fp16 --output-directory /YOUR_FOLDER_NAME --input-directory /YOUR_FOLDER_NAME/input
   > ```
   > ##
   
7. > ### Open your browser to [127.0.0.1:8188](https://127.0.0.1:8188)

# Done!
