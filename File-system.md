### Conditions
Block link is a number of block from start of disk. Also is number of block for read/write used by LBA functions.

### HDD image has this dimention:

- Block size then you usin LBA mode is 512 bytes for sector
- File allocation system use 32 bits registers so data aligned to 4 bytes pointers


###Structure of AT:
| Offset from start | Length | Name | Description |
|:------------------|:-------|:-----|:------------|
|0x0000000|0x400|bootStage0|Startup code for loading kernel|
|0x0000400|0x200|superBlock|Super block has some parametres of FS (see below)|
|0x0000600|0x5a00|allocationTable|Allocation table of files on disk|
|0x0006000||rootDirectory|Fist block of data on disk used for root directory|


### superBlock
| Name | Size | Value | Description |
|:-----|:-----|:------|:------------|
|sbSIG|word|0xfcb0|Signature of AT|
|sbTotalBlocks|double||Total blocks on disk|
|sbBlockSize|double|1|Size of block equal as multiple of 512|
|sbAllocationTableSize|double||Size of AT|
|sbAllocationTable|double||Block link to AT|
|rootDescr|double||Block link to root description|
|rootData|double||Block link to root data|
|rootCache|double||Block link to root cache|
|secondStageLoader|double||Block link to kernel data. Use for quick loading kernel from boot stage 1|
|secondStageLoaderSize|double||Size of kernel data file|

### AT table
Table contrain link to next block of data. If next block equal -1 (or 0xffffffff for x64) then next
Unused block equal 0x88888888

### File records
Each file is a record of three blocks.

| Name | Decription |
|:-----|:-----------|
|Desription|Data with desction of file. Format like INI file. Have some required fields:<br>Name - name of file/directory<br>Type = type of this record (see below)<br>Other types specific on type.|
|Data|Content of file.|
|Cache|Contain some data for system use only|

#### File types and some description values
Each records can have:<br>
Description - with contain description of file<br>
TypeDescription - contain description of this type

**Directory** - no addition params<br>
&nbsp;&nbsp;Data contain records of tripple links to blocks of files<br>
**CABC** - compiled archived binary code<br>
&nbsp;&nbsp;Data contain binary file of precompiled and arcived kernel code.<br>
**CPE** - compiled code<br>
&nbsp;&nbsp;Such as CABC but not archived<br>
**TEXT** - this plane text data file<br>
**SS** - shell script<br>
**IMG** - image file<br>
&nbsp;&nbsp;can has params of Width, Height, BPP, etc.<br>
