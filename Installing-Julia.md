# Julia

* If you have a problem installing Julia, consult the page https://julialang.org/downloads/platform/  (note that on Windows, I do not recommend modifying the PATH environment variable)

# Potential issues

* The package manager can take some time, be patient. Only interrupt the package manager if you see no new screen output after say 30 minutes.
* The package manager keeps a list of available software. If the list is incomplete or corrupted, then delete the folder `/home/username/.julia` or `c:\Users\username\.julia` (where  `username` is your username) (see https://discourse.julialang.org/t/registry-toml-missing/24152)
    * For Macs, view hidden files with Command+Shift+Dot in Finder (https://setapp.com/how-to/show-hidden-files-on-mac).
    * Open the ["File Explorer"](https://en.wikipedia.org/wiki/File_Explorer), go to "This PC" and navigate to `c:\Users\username\`
* On Windows the antivirus software can significantly slow down or interfere with the installation (of julia or its packages). It might be necessary to disable it temporarily. 
* If you have a previous anaconda installation, make sure that its installation directory is not in your `PATH` environment variable.
* On Windows, if the notebook interface does not appear in a web browser, look for a dialog asking you which browser to use (with the question "How do you want to open this file?" It is preferable to choose Firefox, Google Chrome or Chromium rather than Internet Explorer/Edge).

# Reporting an issue:

If you need to report an issue, please include the following information:

* Operating system and its version (e.g. Windows 10, Ubuntu 20.04)
* Copy and paste the error message text (avoid screenshots if you can; this makes searching the error message much simpler)
* Steps done so far that led to the error
* Do you have Anaconda installed? If yes, is Anaconda activated by default?
* The content of the environment variable `PATH` 
    * for windows see https://www.computerhope.com/issues/ch000549.htm
    * for Linux or Mac: open a terminal and type `echo $PATH`
* Only for problems with `IJulia`: 
    * search for the file `jupyter-notebook` on your computer and provide the full paths found (there can be several)
    * In a Julia session, paste the following commands and provide the output that you are getting.

```julia
ENV["IJULIA_DEBUG"]=true
using Pkg
Pkg.build("IJulia",verbose=true)
using IJulia
IJulia.notebook()
```
Providing the information for all these points helps a lot to help a user.