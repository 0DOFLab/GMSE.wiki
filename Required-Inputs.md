This file discusses the required inputs into GMSE for the application to operate. Because this application is being designed as a general purpose simulation environment, it must be modular. To further avoid baked in dependencies, paths to directories/files with a specified structure allow GMSE to dynamically link and execute arbitrary items.

In the subsequent sections the method of specifying the paths will be discussed as well as what each of the inputs are and why they are required.

# Configuration File
When GMSE is executed, it shall be provided a path to a YAML file that specifies the following information:

```YAML
sim-exec: [String] # Simulation executables
mock-dir: [String] # Mock directories
topics: [String]   # Topics logging files
plot-dir: [String] # Plotting directories
out-dir: [String]  # Output directories
```
Each of the entries are described in further detail in the following sections.

## Simulation Executables

## Mock Directories

## Topics Logging Files

## Plotting Directories

## Output Directories