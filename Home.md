# Gentlemen, BEHOLD!

## Perf Measurements
### Data import
Numbers indicate time (as measured by `time`) to write to an empty directory vs. one that already contains a noms file store, specifically its tiered directory structure. A "Dumb copy" entails opening every file in a file store, reading every byte, and writing every byte to a new file in another location. This is intended to mimic a best-case noms importer that doesn't need to do any processing at all, but does need to create the same number of files and populate them with the same data.
* Dumb copy: **3.5s**/**2.4s**
* xml_importer: **8.5s**/**6.2s**

### AWS
For one full day of MLB pitch data:
* xml_importer: 35m32s
* pitchmap/index: 10m48s