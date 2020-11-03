# Best Practice Runfile
The best practice runfile should help users execute _Santiago_ properly. It contains all the code necessary to establish an input and output folder, download and install all packages and dependencies and run _Santiago_ with all its functionalities. Check all the chapters of this Wiki for a more detailed explanation of the several execution steps and how to define the input file(s).

```Julia

import Pkg

Pkg.activate(".")  
Pkg.instantiate()

#Pkg.add("Santiago")
#Pkg.add("JSON3")

# If executed for the first time Santiago needs to be installed.
# Use `] add Santiago` or `Pkg.add("Santiago")` on line 6 to install.
# After this, run `using Santiago` to activate Santiago.

using Santiago   
using JSON3     
using Dates     

# -----------
# 0) Define parameters


runName = "uadd-test"
outputFolder = "output/$(runName)"  
if isdir(outputFolder)==false mkpath(outputFolder) end   #Changed from 'mkdir' to 'mkpath'

println("OutputFolder: $(outputFolder)")     

# Create input directory 
inputFolder = "input"  
if isdir(inputFolder)==false mkpath(inputFolder) end   

println("InputFolder: $(inputFolder)")     



# -----------
# 1) Import technologies  
 
# Download the latest version of the technology library

url = "https://raw.githubusercontent.com/santiago-sanitation-systems/Sanitation-technology-library/master/technology_library.json"
date = Dates.today()
download(url, "input/technology_library_$date.json") 

# copy input case file to input directory for modification
cp(joinpath(pkgdir(Santiago), "test/example_case.json"),joinpath(inputFolder, "example_case.json"), force=false)


# define input files
input_tech_file = "input/technology_library_$date.json" 
println("Input technology file: $(input_tech_file)")
input_case_file = "input/example_case.json"
println("Input case file: $(input_case_file)")

#MODIFY CASE INPUT ! JSON EDITOR



#sources, additional_sources, techs = import_technologies(input_tech_file, input_case_file)
sources, additional_sources, techs = import_technologies(input_tech_file, input_case_file);

println("Sources found: $(sources)")
println("Non-toilet sources found: $(additional_sources)")
println("Number of techs found: $(length(techs))")


# -----------
# 2) Build all systems

#allSys = build_systems(sources, techs);
allSys = build_systems(sources, additional_sources=additional_sources, techs);



# number of found systems
println("Number of systems found: $(length(allSys))")

# -----------
# 3) Calculate (or update) system properties

sysappscore!.(allSys);
connectivity!.(allSys);
ntechs!.(allSys);
template!.(allSys)

alltemplates=template!.(allSys);
println("Templates found: $(unique(alltemplates))")

# see all properties of the first system
allSys[1].properties

# -----------
# 4) Mass flows

# Inputs for different sources in kg/year/person equivalent.
# See references below.
input_masses = Dict("Dry.toilet" => Dict("phosphor" => 0.548,
                                         "nitrogen" => 4.550,
                                         "totalsolids" => 32.12,
                                         "water" => 547.1),
                    "Pour.flush" => Dict("phosphor" => 0.548,
                                         "nitrogen" => 4.55,
                                         "totalsolids" => 32.12,
                                         "water" => 1277.1),
                    "Cistern.flush" => Dict("phosphor" => 0.548,
                                            "nitrogen" => 4.55,
                                            "totalsolids" => 32.12,
                                            "water" => 22447.1),
                    # Urine diversion dry toilet
                    "Uddt" => Dict("phosphor" => 0.548,
                                   "nitrogen" => 4.55,
                                   "totalsolids" => 32.12,
                                   "water" => 547.1)
                    )


# Calculate massflows with 20 Mont Carlo iterations (probably not enough)
# for all systems and save to system properties
massflow_summary!.(allSys, Ref(input_masses), n=20);

# Examples how to extract results
allSys[2].properties["massflow_stats"]["entered"]
allSys[2].properties["massflow_stats"]["recovery_ratio"]
allSys[2].properties["massflow_stats"]["recovered"]

allSys[2].properties["massflow_stats"]["lost"][:,"air loss",:]
allSys[2].properties["massflow_stats"]["lost"][:,:,"mean"]
allSys[2].properties["massflow_stats"]["lost"][:,:,"q_0.5"]

# -----------
# 5) select a subset of systems

# For example, select eight systems for further investigation
selectedSys = select_systems(allSys, 8)

# -----------
# 6) write some properties in a DataFrame for further analysis

df = properties_dataframe(selectedSys,
                          massflow_selection = ["recovered | water | mean",
                                                "recovered | water | sd",
                                                "lost | water | air loss| q_0.5",
                                                "entered | water"])

size(df)
names(df)

# export as csv
import CSV  # the package 'CSV' needs to be installed separately: ] add CSV
CSV.write(joinpath(outputFolder, "$(runName)_mysystems.csv"), df)


# -----------
# 7) create a visualization of a system as pdf

# create a subfolder

if isdir("$outputFolder/plots/")==false mkpath("$outputFolder/plots/") end

# create a single pdf per system

i = 0
for sys in allSys
    
    # First write a dot file
    dot_file(sys, "$outputFolder/plots/temp.dot")
    global i += 1
    
    # Then, convert it to pdf (The program `graphviz` must be installed on the system)
    run(`dot -Tpdf $outputFolder/plots/temp.dot -o $outputFolder/plots/systems_$i.pdf`)

end

# Then delete the dot file again

rm("$outputFolder/plots/temp.dot", force=true)

# -----------
# 8) export to JSON

# Note, the JSON export is designed to interface other applications,
# but not for serialization.

open(joinpath(outputFolder, "$(runName)_system_export.json"), "w") do f
    JSON3.write(f, selectedSys)
end
```