<details open><summary>

## Universal <hr></summary>

Install UV from https://docs.astral.sh/uv/getting-started/installation/

Add a python installation -

```
uv python install 3.12
```

Done

## Classic Python Installations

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