## About building for channel

channel is compatible with most Qualcomm ROMs, if you can get them to fit in the partition layout. They must be 2.2 gb to fit without a repartition. 

## How to build

This is based on the official ErfanGSIs guide.

### Download tools
```
git clone --recurse-submodules https://github.com/00p513-dev/ErfanGSIs-channel
cd ErfanGSIs
```

### Setting up dependencies
`bash setup.sh`

### Generating GSI from stock firmware URL
Example: for making MIUI of Redmi 7 China, you can use this command
```
./url2GSI.sh https://bigota.d.miui.com/V12.0.1.0.QFLCNXM/miui_ONCLITE_V12.0.1.0.QFLCNXM_97a4945d61_10.0.zip MIUI --ab
```
This generates only AB images, which is what is needed for channel. To make a only as well remove the --ab.

The image will be in the output folder. Check the .txt file for the raw image size to make sure it will fit :)