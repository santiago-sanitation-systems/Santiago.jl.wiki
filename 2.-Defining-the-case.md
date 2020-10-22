In order to generate appropriate sanitation system options for a chosen location (case) we need to specify the local conditions and circumstances (case attributes). On the other hand we have sanitation technologies that have predefined attributes. By combining these two, we can create an appropriateness score that indicates how good a certain sanitation technology fits to the given circumstances (case attributes). For more information see [_"Spuhler et al. - Sanitation technology library: details and data sources for appropriateness profiles and transfer coefficients"_](https://opendata.eawag.ch/dataset/sanitation-technology-library/resource/9dfbbe55-b608-4dec-adb9-baa21fab2d85).

### Input files
Santiago needs two input files in order to generate appropriate sanitation systems for a given location. One input file is the **case input file** and the other one is the **technology library file**. The **case input file** is a file that contains all the information about the location itself (e.g. temperature variations, social aspects etc.). The **technology library file** is a file that contains all the sanitation technologies and informations about them (e.g. the performance of a technology under a given temperature, the workload required to maintain the technology etc.). The latest version of the **technology library** can be found on the [Technology Library Github Repository](https://github.com/santiago-sanitation-systems/Sanitation-technology-library). 

Usually the **technology library** does not need to be modified. It contains all the technologies of the [Sanitation Compendium](https://www.eawag.ch/en/department/sandec/publications/compendium/) and additional emergent technologies and will be updated to account for newer technologies. Only if you want to add a new technology that has not yet been implemented it is necessary to modify the **technology library** file, by manually adding a technology with all its attributes. This procedure is shown in the [[Technology Library Documentation|add link here]].

### Create input/output directory
In chapter [[1. Initialization and Environment|1. Initialization and Environment]] we installed Santiago and all its dependencies. In order to have a well-arranged analysis we want to create an input and output directory in the folder that we created and yet only contains the **Runfile.jl**. Here, we also want to download the latest version of the technology library and add the case input template to the input folder. To do so, use the following code:
```Julia
# 0) Define parameters


runName = "uadd-test"
outputFolder = "output/$(runName)"  
if isdir(outputFolder)==false mkpath(outputFolder) end   #Changed from 'mkdir' to 'mkpath'

println("OutputFolder: $(outputFolder)")     

# Create input directory 
inputFolder = "input"  
if isdir(inputFolder)==false mkpath(inputFolder) end   

println("InputFolder: $(inputFolder)")     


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
```
Now, you should see a input and an output folder in the folder where you put your **Runfile.jl**. In the input folder you should see an _example_case.json_ file and a _technology_library_YYYY-MM-DD_. The output folder does not contain anything yet.

### Edit .JSON files
To edit the **case input file**, you need a .json editor, where you can change, delete or add attributes of the input case template according to your case. There are various .json editors, either as a standalone application, visual studio code extensions or extensions for Firefox. What you want to use is up to you. If you are using VS Code, you can download the [.json editor extension](https://marketplace.visualstudio.com/items?itemName=nickdemayo.vscode-json-editor) to change .json files. After installing the extension (and maybe restarting VS Code) you can just open the **input case template** within VS Code and start the .json editor extension (View > Command palette... > JSON Editor: Start JSON Editor Session) to modify your case file (don't forget to save your changes). 



### Appropriateness attributes
As mentioned in the sections above, both the **case input file** and the **technology library file** contain attributes to specify either the circumstances (e.g. temperature variations in that region) or the performance (e.g. performance of a technology under given temperature variations). [[Table 1|https://github.com/santiago-sanitation-systems/Sanitation-technology-library/blob/85bc4bb97978f1518839cde813195042df9672e7/Technology%20Library%20Table.pdf]] shows all of the attributes used in the input files. This [[Table 1|https://github.com/santiago-sanitation-systems/Sanitation-technology-library/blob/85bc4bb97978f1518839cde813195042df9672e7/Technology%20Library%20Table.pdf]] was taken from [_"Spuhler et al. - Sanitation technology library: details and data sources for appropriateness profiles and transfer coefficients"_](https://opendata.eawag.ch/dataset/sanitation-technology-library/resource/9dfbbe55-b608-4dec-adb9-baa21fab2d85) and some keywords were changed due to simplicity and consistency. The respective changes are shown below [[Table 1|https://github.com/santiago-sanitation-systems/Sanitation-technology-library/blob/85bc4bb97978f1518839cde813195042df9672e7/Technology%20Library%20Table.pdf]]. 

### Appropriateness scores
By overlaying the attributes for a certain case with the attributes of the technologies (=appropriateness profile), a appropriateness score for every technology can be generated. This score can also be interpreted as a score that indicates how good a certain technology fits to this case. Check the [[Appropriateness Profiles|https://github.com/santiago-sanitation-systems/Sanitation-technology-library/blob/85bc4bb97978f1518839cde813195042df9672e7/Appropriateness%20Profiles.pdf]] and [[Calculation of Technology Appropriateness Scores|https://github.com/santiago-sanitation-systems/Sanitation-technology-library/blob/85bc4bb97978f1518839cde813195042df9672e7/Calculation%20of%20technology%20appropriateness%20scores.pdf]] for a visual representation. The expressions "triangle", "categorical", "continuous" etc. are different density functions and can also be obtained in the [[Appropriateness Profiles|https://github.com/santiago-sanitation-systems/Sanitation-technology-library/blob/85bc4bb97978f1518839cde813195042df9672e7/Appropriateness%20Profiles.pdf]]. Notice that the function "range" is called "UNIFORM" in the input case file. 

As you can see, to create an appropriateness score we need to combine a probability density function (PDF) and a performance function (PERFORMANCE).
An example: For the attribute "energy supply" there is a categorical probability density function describing the availability of electricity with a corresponding uncertainty (therefore we need a Pdf, because the energy supply might vary in time and can not be quantified definitely). This is defined by the case. For the technology there is a categorical performance function describing the performance of the technology at a given energy availability. The overlay of these two results in an appropriateness score. 

Mostly, the case contains a probability density function and the technology contains a performance function. But for some attributes it is different.  
For example, the attribute "odour" has a probability density function for the technology (How likely is this technology going to cause odour?) and a performance function for the case (To what extent is the population tolerating bad odour?). 

Not every attribute has to be specified, if there is an attribute that is specified in the technology file but not in the case file, it gets neglected and vice versa. 

### Code
If you modified your input case file, the case file and the technology files are imported with the following code (same as in [[3. Import Technologies|3. Import Technologies]]):
```Julia
input_tech_file = joinpath(pkgdir(Santiago), "test/example_techs.json")
input_case_file = joinpath(pkgdir(Santiago), "test/example_case.json")

sources, additional_sources, techs = import_technologies(input_tech_file, input_case_file)
```

### Files  
-[[Table 1|https://github.com/santiago-sanitation-systems/Sanitation-technology-library/blob/85bc4bb97978f1518839cde813195042df9672e7/Technology%20Library%20Table.pdf]]  
-[[Appropriateness Profiles|https://github.com/santiago-sanitation-systems/Sanitation-technology-library/blob/85bc4bb97978f1518839cde813195042df9672e7/Appropriateness%20Profiles.pdf]]  
-[[Calculation of Technology Appropriateness Scores|https://github.com/santiago-sanitation-systems/Sanitation-technology-library/blob/85bc4bb97978f1518839cde813195042df9672e7/Calculation%20of%20technology%20appropriateness%20scores.pdf]]  