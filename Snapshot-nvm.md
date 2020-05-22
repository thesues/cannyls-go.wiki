
## NVM snapshot Logic

Divide the origin file into multiple chunks(default size is 32MB).

When we write to the chunk, snapNVM will copy the origin data into the backing file. And write the ```origin offset``` and `backing file offset` into backing file' s journal region. and insert it into the memory MAP.
The journal region is useful to restore this map. And the max journal size could be calculated by the origin file's capacity.

```
	var sizeOfJouranl = (numberOfRegion) * (4 + 4 + 4)
	//4 bytes for checksum
	//4 bytes for origin offset
	//4 bytes for backing file offset

```



![](https://user-images.githubusercontent.com/475224/82619394-b1436e80-9b8a-11ea-8a20-49d974a5f91b.jpg)

1. Write: If the chunk has been copied into the backing file, call the origin file's write. Or copy the origin
file's chunk first into the backing file, and the write into the origin file.
2. Normal Read, read the origin file.
3. Snapshot Read, if the chunk was copied, read the backing file. or read the origin file.
4. Open the backing file. read the backing file's header first, and from MaxCapacity, we can know the MaxJournaSize, so the real data starts with ```header size + MaxJournalSize```. 

How many chunks have we written?
```(backing file's rawSize - MaxJournalSize - header size)/regionSize```, So we can know how many entries we should read. and check CRC for each entry.


## Format of backing file header.

```golang
type BackingFileHeader struct {
	MajorVersion uint16
	MinorVersion uint16
	UUID         uuid.UUID
	RegionShift  uint16 //Default is 25; 32MB = 1 << 25
	MaxCapacity  uint64 //The capacity of the origin file, MaxCapacity is used to caculate the MaxJournalSize.
	JournalSize  uint64 
	CreateTime   int64
	RawCapacity  uint64 //The size of the origin file when the backing file was created.
}
```


## Split SNAPNVM

Since NVM support the split interface, so we have extra pointer to the raw NVM file. 
When the Write and SnapReade were called, we always use the rawSnap to access the origin file and the backing file.


![](https://user-images.githubusercontent.com/475224/82616729-e946b380-9b82-11ea-8128-b54cd81ac88b.jpg)