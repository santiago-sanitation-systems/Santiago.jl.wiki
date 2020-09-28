### System Builder

After you specified the input case file and as the case may be also a modified input technology file, Santiago proceeds with building all possible sanitation systems. The appropriateness attributes are not yet considered in this step. 

### Code
The according code snippet looks as follows:
```Julia
allSys = build_systems(sources, techs);

# number of found systems
println("Number of systems found: $(length(allSys))")
```