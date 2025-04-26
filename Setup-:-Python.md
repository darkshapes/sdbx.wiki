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
   >   ##

2. > ### Activate the environment
   > ##### - Windows (powershell)
   > ```
   > .venv\Scripts\activate.ps1
   > ```
   > ##### - Linux, MacOS and WSL
   > ```
   > source .venv/bin/activate
   > ```
   > ##
   >
   > Powershell users may need to elevate permission:
   > ```
   > Set-ExecutionPolicy Bypass -Scope Process -Force; .\.venv\Scripts\Activate.ps1
   > ```

   <a name="singularity" />

<d
### Shadowbox

3. > #### Clone the 'sdbx' repo to install Shadowbox to your current directory.
   > ```
   >  git clone https://github.com/darkshapes/sdbx/
   >  ```
   > ##
   
4. > #### Install the system
   > ```
   > pip install sdbx
   > ```
   > ##

5. #### Launch Shadowbox
   > ```
   > sdbx
   > ```
   > ##
   
   > #### Your browser will open to [127.0.0.1:8188](https://127.0.0.1:8188)

# Done!

