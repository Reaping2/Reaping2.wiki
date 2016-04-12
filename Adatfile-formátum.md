============================ UNDER CONSTRUCTION ====================================

# File format:

The file format consists of these major parts:

Header

* General data
* Entries (number of file times) file metadata

Data
* raw data dump

## Header:

* general data:
  * magic number
  * version
  * checksum
  * number of files

* (a single) Entry:
 * file path (path size + path serialized)
 * compressed location: file offset + size

This header is constructed in the memory and before storing it in a regular file. It is compressed before written into file.

## Data
* the files are compressed and the compressed data is concatenated in the order specified by the header entries


### What's in the files
The required resources like UI descriptor JSONs, textures, ...

### Why have one single file
Simplicity. The application is planned to consist of 2 files: the program and the data. This simplifies resource handling because only 1 file needs to be taken care of.

### Why not tar.gz
Seeking in tar.gz is inefficient, because tar.gz is slow

### What do we gain with the proposed (and implemented) file format compared to tar.gz
* the full directory tree is available by reading only the header
* seeking to a specific file is simple because position and size info is in the header

### Drawbacks
Too big data file can have large impact on loading speed.

