# readme_propagate

propagate README.md descriptions through directories

## detailed description

when run in a directory, it will take the first plaintext line (not heading) from each subdirectory's readme file
and add them as a list at the end of the CWD's readme. 
It will not overwrite anything, but will create root readme file.

overwriting, and recursing will both be options

