Welcome to the data_canopy wiki!
## Running Data Canopy

### Making the source

`cd src`

`Make`

Based on the version of the data canopy, this will create multiple files in the bin directory. 

### Running binary files

Run as follows:

'**./bin/dc_file  -c** number of columns **-r** number of rows **-s** size of the chunks **-t** number of threads **-f** optional filename to load data from'

### Current files

Currently there are two files created in the bin folder:

* dc_interact: Constructs the data canopy and then starts a terminal to interact with it.
* dc_test: Constructs the data canopy and print various stats.
