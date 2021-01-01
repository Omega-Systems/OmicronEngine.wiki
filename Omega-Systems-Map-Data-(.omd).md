The Omega Systems map data file format is designed to hold all the information about a map used by the Omicron Engine. It contains 

# General Structure
All information in a omd-File is part of an object. Every object belongs to an object type and has an optional index. An object is defined by using the following syntax:

```
def OBJECT_TYPE (INDEX)
COMMAND ARG0 ARG1 …
enddef
```
Note that specifying the index is optional and if is not given it is assumed to be zero. Comments can be started with an double slash and a trailing space and end at the end of the line:

```
// COMMENT_TEXT
```

# Object Types

The following section contains a list of all possible object types in a omd-File.

## header
`version VERSION`			This command checks if the file is written
						in the same version as the file handler uses

## spawn
`pos X Y Z`			This command sets the player spawn position  
`rot ANGLE`			This command sets the player spawn rotation  

## sector
`area X1 Y1 X2 Y2`		This command defines the area of the sector  
`wall X1 Y2 X2 Y2 COLOR`	This command adds a wall to the sector  
`queue INDEX`			This command adds a reference to a visible sector

# Versions

## Version 1

In version one there were no 