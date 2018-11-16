# DripExecutive

## Brief description
This executive will automatically generate (temporal) plans onboard the vehicle so that it will traverse a river plume multiple times. It is assumed that the AUV starts inside the fresh water plume and that this plume is centered around a known point (river mouth).

## Compilation
In the IMC4J folder, run `ant DripExecutive`. This will generate the jar file **dist/drip/DripExecutive.jar**.

## Running
For running, use `java -jar DripExecutive.jar <file>`, where `<file>` is the file use for configurations. If it doesn't exist, a new file will be created with name with default configurations. 