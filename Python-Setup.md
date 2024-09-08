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
   > ```
   > pip install uv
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
   
   <a name="singularity" />

### Shadowbox

3. > #### Clone the 'sdbx' repo to install Shadowbox to your current directory.
   > ```
   >  git clone https://github.com/darkshapes/sdbx/
   >  ```
   > ##
   
4. > #### Install the system
   > ```
   > uv pip install -e /sdbx
   > ```
   > ##

5. #### Launch Shadowbox
   > ```
   > sdbx
   > ```
   > ##
   
   > #### Your browser will open to [127.0.0.1:8188](https://127.0.0.1:8188)

# Done!

[Additional Advanced & Developer Setup](https://github.com/darkshapes/sdbx/wiki/Setup-:-Advanced-&-Developer-Notes)