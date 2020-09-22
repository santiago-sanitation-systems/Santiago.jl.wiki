```Julia (Or maybe with classic markdown?)

# Julia comes with a builtin package manager ("Pkg"), which handles operations such as installing, updating and removing packages. 
# The package manager is initiated with the command `import Pkg` (is it really? with "]" there's no need for initiating?)

import Pkg # Initiates the Package Manager to add, update or remove packages ? 
Pkg.activate(".") # This activates the current directory as the active environment (where packages are added, removed and updated). Use 'pwd()' to evaluate current directory. Alternatively, '] activate' refers to the same command as 'pkg.activate'. If you press ']' in the Julia REPL, the Pkg REPL is called. In the brackets in front of the Pkg REPL the active directory is shown. For more visit: https://docs.julialang.org/en/v1/stdlib/Pkg/
Pkg.instantiate() # Downloads all the dependencies for the project. ?But we activated a new directory... where is the new/old project"

using Santiago #The Packages (and correct versions) `Santiago` and `Logging` are already included in the "Project.toml" and "Manifest.toml" files. 
using Logging # The packages are therefore only loaded at the beggining of the Julia session. 
		# If "ERROR: ArgumentError: Package Santiago not found in current path:" occurs, try running 'Pkg.add("Santiago")' to install.
		# the Santiago package (note: "import Pkg" needs to be run first).
