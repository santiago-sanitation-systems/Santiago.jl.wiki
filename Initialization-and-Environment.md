#```Julia (Or maybe with classic markdown? Might be more familiar to users) (Adjust content to page? Font Size fixed?)

Julia comes with a builtin package manager ("Pkg"), that handles operations such as installing, updating and removing packages. 
If you are unfamiliar with Julia you might want to check out the [introduction](https://julialang.github.io/Pkg.jl/v1/) that provides a quick overview of the background and design of the language.
The package manager is initiated with the command `import Pkg`.


With `Pkg.activate(".")`the current directory is activated as the active environment where packages are added, removed and updated. Use `pwd()` to evaluate the current directory. If you downloaded the [[Santiago package|Santiago.jl]]<!--reference might change--> and you open up the [[runfile|runfile.jl]]<!--reference might change-->, you should already be in the right directory. We want to make sure, that the active environment is in the same directory as the `Manifest.toml` and `Project.toml` files that come with the Santiago package, because all the dependencies (packages used by Santiago and the matching versions of the packages) are downloaded and updated via these two files.

In Julia there are two ways to run package manager commands, either with the prefix `Pkg."command"` or with `] "command"`. If you press `]` in the Julia REPL the Pkg REPL is called that also shows the active environment in the brackets in front of the REPL. Usually it should show "(Santiago)" in the brackets since our active environment is located in the "Santiago.jl-master" <!--reference might change--> folder. So for example, the command `Pkg.activate(".")` and the command `] activate .` refer to the same functionality. 

After activating the directory we download and/or update all the dependencies for the Santiago package, by calling `Pkg.instantiate()`. 

At last, we call `using Santiago` and `using Logging` to load the packages "Santiago" and "Logging" at the beggining of the current session. 
(If `"ERROR: ArgumentError: Package Santiago not found in current path:"` occurs, try running 'Pkg.add("Santiago")' to install the Santiago package (note: "import Pkg" needs to be run first)).
For more information visit the [[Pkg manager documentation|https://docs.julialang.org/en/v1/stdlib/Pkg/]].

Code from [[runfile|runfile.jl]]<!--reference might change-->

`import Pkg`
`Pkg.activate(".")`
`Pkg.instantiate()`

`using Santiago`
`using Logging`
