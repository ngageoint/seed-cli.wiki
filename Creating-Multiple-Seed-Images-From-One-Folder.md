There are times where multiple seed images may be created from the same code base (i.e. if the code takes a different variable for different modes). The Seed CLI makes it possible to build multiple images from the same code base by specifying the manifest when using the build command:

`seed build -m manifest.1.json ...`

`seed build -m manifest.2.json ...`