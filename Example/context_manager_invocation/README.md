## How to Install Virtual Environments?

Download the virtual environment you need from the `PCARTExampleVenvs` folder on [Google Drive](https://drive.google.com/drive/folders/1Nl8WAJVfsLEzCaJ5P5YNIknqkqjTmXSX?usp=drive_link) or [WPS Docs](https://plus.wps.cn/fab/ent/fl/cbWXVnyAE1R7) (faster in China).

For WPS Docs, sign in with a WPS account, select the file, and choose **普通下载** (Standard Download). If the filename ends in `.tar.gz.zip`, unzip it once to get the original `.tar.gz` archive.

Place the `.tar.gz` archive in your Conda `envs` directory, then extract it with `tar` as shown below. Replace `envName` with the archive name without the `.tar.gz` suffix.

```shell
cd /home/usr/anaconda3/envs
mkdir envName
tar -xzvf envName.tar.gz -C envName
```
