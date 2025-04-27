<details open><summary>

## Universal <hr></summary>

Install UV from https://docs.astral.sh/uv/getting-started/installation/

Add a python installation -

```
uv python install 3.12
```

Done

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

## Windows Subsystem for Linux<hr>

</summary><br>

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

