##

> [!TIP]
>
> ##### For best results, we recommend using Shadowbox with 3D graphics cards. Please ensure you have the current driver installed for your card. [NVIDIA.](https://www.nvidia.com/Download/index.aspx) [AMD.](https://www.amd.com/en/support/download/drivers.html)
##

<details open><summary>

  ## Windows<hr></summary>

</details>

>  #### Typical Installation

1. > ######  Download [Python](https://www.python.org/downloads/windows/)
   
2. > ######  Check the `Install for All Users` and `Add Python.exe to Path` boxes in the installer 
   >
   - [x] Install for All Users
   - [x] Add python.exe to Path
         
3. > ###### Confirm Python's installation . Hit Windows + R and write
   > ```
   > cmd /k where python && pause
   > ```
   > ##### This command should print a line that says something similar to `C:\Directory\Scripts\python.exe` If not, ensure the entered/ command is identical, then reboot and try again, or repeat the install step, double-checking that the options are selected.
   
4. > ###### Download [Git](https://git-scm.com/download/win)
   
5. > ###### In the installer, ensure the Git LFS box is marked
   >
   - [x] Git LFS (Large File Support)
         
6. > ###### Set Git to be usable from Windows Command line
   >
   - [x] Git from the command line and also from 3rd-party software.
        
7. > ###### Set the option to `Use Windows' default console window`
   >
   - [x]  Use Windows' default console window
         
8. > ###### Confirm the install by opening Command Prompt or Powershell. Hit Windows + R and write
   > ```
   > cmd /k where git && pause
   > ```
   > ##### This should print a line that says something similar to `C:\Program Files\Git\git.exe` If not, check your spelling, reboot and try again, or repeat the install step, double-checking that the options are selected.
   
 9. > ##### While the terminal window is open, change the behavior of Command Prompt so it does not freeze when clicked:
    > ##### i. `right click` the Command Prompt title bar
    > ##### ii. choose `Properties` and uncheck the `QuickEdit Mode` box. Hit `OK`.
    > - [ ] QuickEdit Mode
 ##
 ### Please continue your installation by following [the python instructions](https://github.com/darkshapes/sdbx/wiki/Manual-Installation-%E2%80%90-Linux#create-a-virtual-environment-in-your-current-directory)
 ##
  
<details> <summary>

> #### Alternative Windows Subsystem for Linux Installation </summary>
 
> ##### Though more AI components are supporte by WSL, these benefits may not compensate for the performance loss of WSL. For the best experience, we recommend using *[Windows Manual Install instructions](#windows)*.
1. > ######  Allow WSL through your firewall using Powershell with the following command in CMD:
   > ```
   > powershell New-NetFirewallRule -Program “%SystemRoot%\System32\wsl.exe” -Action Allow -Profile Domain, Private -DisplayName “Allow WSL” > -Description “Allow WSL” -Direction Outbound
   > ```
2. > ###### Enable Control Flow Guard
   > ```
   > powershell Set-ProcessMitigation -Name vmcompute.exe -Enable CFG
   > ```
3. > ###### i. [Download And Install Ubuntu LTS for WSL](https://learn.microsoft.com/en-us/windows/wsl/install-manual#downloading-distributions) 
   > ###### OR 
3. > ###### ii. Download and Install Ubuntu LTS with Windows Subsystem for Linux from Command Line
   > ```
   > wsl --install -d Ubuntu --web-download
   > ```
4. > ###### Open WSL
   > ```
   > wsl
   > ```
5. > ###### Ensure Latest Python and Git
   > ```
   > sudo apt-get -y install python3 python3-venv python3-pip git
   > ```
6. > ##### Dedicate more system RAM by making a .wslconfig file. Follow [these instructions from Microsoft](https://learn.microsoft.com/en-us/windows/wsl/wsl-config#example-wslconfig-file)

   
> ##### Next, choose your graphics card type below
> ##
<details><summary>

   > ### NVIDIA </summary>
   1. > ###### i. Get NVIDIA keys
      >  ```
      > wget https://developer.download.nvidia.com/compute/cuda/repos/wsl-ubuntu/x86_64/cuda-keyring_1.1-1_all.deb
      >  ```
      > **OR**
   1. > ###### ii. Add NVIDIA to your repository sources
      > ```
      > sudo 'echo "http://developer.download.nvidia.com/compute/cuda/repos/wsl-ubuntu/x86_64 /" > /etc/apt/sources.list.d/cuda.list'
      > ```
   2. > ###### Install Key
      > ```
      > sudo dpkg -i cuda-keyring_1.1-1_all.deb
      > ```
      >
   3. > ###### Install **CUDA-TOOLKIT**
      > ```
      > sudo apt-get -y install cuda-toolkit-12-5
      > ```
  </details> 
  
  ##
   
 <details><summary>
   
> ### AMD </summary>
 - > ###### Please bear with us, We have yet to test this. If you would like to discuss this documentation, add an Issue at the top menu of the page.

</details>

>
> ##
>
> ### Please continue your Windows Subsystem for Linux installation by following the [linux instructions](https://github.com/darkshapes/sdbx/wiki/Manual-Installation-%E2%80%90-Linux#create-a-virtual-environment-in-your-current-directory)
>
> ##

</details>
</details>
