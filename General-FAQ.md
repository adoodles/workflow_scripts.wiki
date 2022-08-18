# Upload data to Google Cloud Platform

Uploading sequencing files (large in both individual file size and file number) is usually not recommended to be done manually using the upload button on the website.

## gsutil

Large sample files can be uploaded easily using the `gsutil` commands. However this is requires installation. The official guide to installation can be accessed [here](https://cloud.google.com/storage/docs/gsutil_install).

Assuming all sample .fastq files are in the same folder (`src_folder`) and it is to be uploaded into the Google Storage folder with the link `gs://dst_folder/`. The command for uploading them would be:
```
gsutil cp -m path/to/src_folder/*.fastq gs://dst_folder/
```
The command dictates: "All files that has the .fastq extension in the folder `path/to/src_folder` will be copied to the Google Storage directory located at `gs://dst_folder/`". More options and configurations can be found on Google's own [documentation page](https://cloud.google.com/storage/docs/gsutil/commands/cp).

`path/to/src_folder` will need to be replaced with the actual location of the folder containing all the input files in the system. This can be found by going to the computer terminal, navigating to `src_folder` and running the `pwd` command.