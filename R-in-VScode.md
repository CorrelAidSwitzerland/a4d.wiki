## General

In this guidelines it is descibed how to set R in vscode for vscode programming experience. More details can be found in the vscode documentation [https://code.visualstudio.com/docs/languages/r]()

![image](https://code.visualstudio.com/assets/docs/languages/r/overview.png)


## Steps

The main steps: 

1. Install R in your system [link](https://cloud.r-project.org/).

1. Start R console or Rgui (It could be that it needs admin right in case the required packages are install in 
directories that you do not have rights) 

1. Install languageserver on your R Console. 
    ```console
    > install.packages("languageserver")
    ```

1. You can install some addtition packages such as "rmarkdown" to see formatted R help.
    ```console
    > install.packages("rmarkdown")
    ```

1. Install the R Extension for vscode from "Extensions" in vscode. 

At this point, since the R.exe can be seen from your PATH env variable, you can work with R in vscode, but you do not have the basic terminal and the no debugger. 

To enhance the experience, you need to install some additional packages:

1. Install [radian](https://github.com/randy3k/radian), this is a R terminal for interactive use. Since it is built with python you need to have python installed in your system.
    ```console
    $ pip3 install -U radian
    ```
    - Go to vscode settings to define radian as the default terminal.
        - Activate the R bracketed paste  ```"r.bracketedPaste": true```
        - Set the R terminal to the radian path for example in windows  ```"r.rterm.windows": "C:\\Users\\user\\AppData\\Local\\Programs\\Python\\Python37\\Scripts\\radian.exe"```. Notice the backslash with the escape charachter if you edit the json file.

1. Debugger capabilities can implemented by R Debugger extension and it is depended on ["vscDebugger"](https://github.com/ManuelHentschel/vscDebugger) R package.
    - Install the R Debugger extension from the vscode extensions.
    - Install the "vscDebugger". One option is to download the zip file and install it locally, for example: 
        ```console
        > install.packages('C:/temp/vscDebugger_0.5.2.zip', repos=NULL, type='source')
        ```
     
1. Ploting can be enhanced using [httpgd](https://github.com/nx10/httpgd) which is a package to provide graphic device.
    - Install "httpgd" 
        ```console
        > install.packages('httpgd')
        ```
    - Enable the use of httpgd in vscode settings
      ```"r.plot.useHttpgd": true"```

## Tips
1.  Make sure that the R Interactive Terminal is activated by Terminal tab.

1. To run a script use the "Run Source" button (triangle arrow) at the upper right of the screen or press ctrl+shift+s (in windows).

1. To Debug a script set breakpoints where you want and press F5. 