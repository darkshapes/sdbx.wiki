<details open><summary>

## Git on Windows<hr></summary>

4. > #### Download [Git](https://git-scm.com/download/win)
   
5. > #### In the installer, ensure the Git LFS box is marked
   >
   - [x] Git LFS (Large File Support)
         
6. > #### Set Git to be usable from Windows Command line
   >
   - [x] Git from the command line and also from 3rd-party software.
        
7. > #### Set the option to `Use Windows' default console window`
   >
   - [x]  Use Windows' default console window
         
8. > #### Confirm the git install by opening Command Prompt or Powershell and using the `where` command. Hit Windows + R and write
   > ```
   > cmd /k where git && pause
   > ```
   > ###### This should print a line that says something similar to `C:\Program Files\Git\git.exe` If not, check your spelling, reboot and try again, or repeat the install step, double-checking that the options are selected.
   
 9. > #### While the terminal window is open, change the behavior of Command Prompt so it does not freeze when clicked:
    > ##### i. `right click` the Command Prompt title bar
    > ##### ii. choose `Properties` and uncheck the `QuickEdit Mode` box. Hit `OK`.
    > - [ ] QuickEdit Mode
 ##
  
</details>

### Development Instructions [Continue here](https://github.com/darkshapes/sdbx/wiki/Develop)