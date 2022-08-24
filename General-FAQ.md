# Upload data to Google Cloud Platform

Uploading sequencing files (large in both individual file size and file number) is usually not recommended to be done manually using the upload button on the website.

## gsutil

Large sample files can be uploaded easily using the `gsutil` commands. However this is requires installation. It is recommended to install the entire Google Cloud CLI package. The official guide to installation can be accessed [here](https://cloud.google.com/storage/docs/gsutil_install).

Assuming all sample .fastq files are in the same folder (`src_folder`) and it is to be uploaded into the Google Storage folder with the link `gs://dst_folder/`. The command for uploading them would be:
```
gsutil -m cp path/to/src_folder/*.fastq gs://dst_folder/
```
The command dictates: "All files that has the .fastq extension in the folder `path/to/src_folder` will be copied to the Google Storage directory located at `gs://dst_folder/`". More options and configurations can be found on Google's own [documentation page](https://cloud.google.com/storage/docs/gsutil/commands/cp).

`path/to/src_folder` will need to be replaced with the actual location of the folder containing all the input files in the system. This can be found by going to the computer terminal, navigating to `src_folder` and running the `pwd` command.

# Generate list file for workflow inputs

Most workflows expect a file listing all the input files like this:
<img width="674" alt="Screenshot 2022-08-18 at 6 04 16 PM" src="https://user-images.githubusercontent.com/85982111/185369360-fe0fbca6-839c-4e1c-b468-82cf7c118743.png">

And to generate such a file a user guide is provided by Terra [here](https://support.terra.bio/hc/en-us/articles/360033353952-Creating-a-list-file-of-reads-for-input-to-a-workflow).

In essence, the command is the following:
```
gsutil ls gs://folder_of_inputs/ > file_list.list
```
`ls` command lists all the files in the given folder.

gsutil needs to be installed for this to work. `file_list.list` can be renamed into any filename but keep it mind it is a text file.