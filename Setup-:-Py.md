
<details open><summary>

## Universal <hr></summary>

Install UV from https://docs.astral.sh/uv/getting-started/installation/

Add a python installation -

```
uv python install 3.12
```

Done

</details>



> [!IMPORTANT]
> If you follow the `uv` instructions, ignore the rest of these instructions. If instead you ***don't*** want to use `uv`, follow the platform instructions below, then continue with the environment instructions at the bottom.


## Classic Python Installation Method

<details><summary>

### MacOS <hr></summary>

1. > ### [Homebrew](https://brew.sh) users can open `Terminal` and install python:
   > ```
   > brew install python
   > ```
   >
   > ##
OR

1. > ### App Store users - Install [Xcode](https://apps.apple.com/us/app/xcode/id497799835) or open `Terminal` and install `xcode-select`:
   > ```
   > xcode-select --install
   > ```

</details>

<details><summary> 

## Linux<hr></summary>

1. >  ### Linux users should ensure their repository is up to date and all packages are upgraded
   > #### - ***WSL***/Ubuntu/Debian:
   > ```
   > sudo apt-get -y update & sudo apt-get -y upgrade
   > ```
   > #### - Redhat/Fedora:
   >  ```
   >  sudo dnf update & sudo dnf upgrade
   >  ```
   > #### - Arch:
   >   ```
   >  sudo pacman -Syu
   > ```
   > ##
   > 

</details>

<details><summary>

## Windows <hr></summary>

1. > ####  Download [Python](https://www.python.org/downloads/windows/)
   
2. > ####  Check the `Install for All Users` and `Add Python.exe to Path` boxes in the installer 
   >
   - [x] Install for All Users
   - [x] Add python.exe to Path
         
3. > #### Confirm Python's installation . Hit Windows + R and write
   > ```
   > cmd /k where python && pause
   > ```
   > ##### This command should print a line that says something similar to `C:\Directory\Scripts\python.exe` If not, ensure the entered/ command is identical, then logout/reboot and try again, or repeat the install step, double-checking that the options are selected.

</details>

<details><summary>

## Windows Subsystem for Linux<hr></summary>

> [!NOTE]
>
> WSL may claim 1-2 gigs extra system RAM, and file performance is best when working data is stored entirely within the WSL virtual disk.
>

1. > #### Allow WSL through your firewall using Powershell with the following command in CMD:
   > ```
   > powershell New-NetFirewallRule -Program “%SystemRoot%\System32\wsl.exe” -Action Allow -Profile Domain, Private -DisplayName “Allow WSL” > -Description “Allow WSL” -Direction Outbound
   > ```
2. > #### Enable Control Flow Guard
   > ```
   > powershell Set-ProcessMitigation -Name vmcompute.exe -Enable CFG
   > ```
3. > #### i. [Download And Install Ubuntu LTS for WSL](https://learn.microsoft.com/en-us/windows/wsl/install-manual#downloading-distributions) 
   > ##### OR 
   > #### ii. Download and Install Ubuntu LTS with Windows Subsystem for Linux from Command Line
   > ```
   > wsl --install -d Ubuntu --web-download
   > ```
4. > #### Open WSL
   > ```
   > wsl
   > ```
5. > #### Ensure Latest Python and Git
   > ```
   > sudo apt-get -y install python3 python3-venv python3-pip git
   > ```
6. > #### Dedicate more system RAM by making a .wslconfig file. Follow [these instructions from Microsoft](https://learn.microsoft.com/en-us/windows/wsl/wsl-config#example-wslconfig-file)

</details>

<details><summary>

## Environment<hr></summary>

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

</details>

