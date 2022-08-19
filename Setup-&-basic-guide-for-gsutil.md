## Things you need before installation

Prerequisite accounts:
- A Google account to use for Google Cloud
- Permissions/invitation for the relevant required projects

Prerequisite software:
- Python3 
- Terminal (for macOS/Linux)
- Command Prompt or preferred command interface (for Windows)

**Python 3**

Download and launch install package. After installation, type 
```
python --version
```
to ensure proper installation. If it displays `python: command not found` then try `python3 --version`. As long as one of them works it is fine.

Recommended version: Python 3.9. 

Since Python 3.10 is a new release, 3.9 might be more stable. Overall, python version should not affect isntallation.

[Download page](https://www.python.org/downloads/) 

**Terminal/Command Prompt**

Search for Terminal in spotlight search for macOS.

Search for `cmd` in Windows search.

## Installation

gsutil is installed as part of the gcloud CLI package. Follow the instruction in the given [link](https://cloud.google.com/sdk/docs/install).

To test installation, run 
```
gcloud version
```
and it should display an output similar to :
```
Google Cloud SDK 314.0.0
alpha 2020.10.09
app-engine-java 1.9.82
app-engine-python 1.9.91
bq 2.0.62
cloud-datastore-emulator 2.1.0
core 2020.10.09
gsutil 4.53
```
### Set up gcloud CLI

If this is your first installation of gcloud, run `gcloud init` to login to your Google Account and setup your configurations.

### Check gsutil installation

To check if gsutil can be used properly, run 
```
gsutil version
```
which should print the current installed version of gsutil.

## Basic gsutil commands

### `ls` command

`ls` refers to the list command. It prints all files in the given directory as a list. To try it locally, in your own Terminal or Command Prompt window, type `ls` if you are working in macOS or Linux, and type `dir` in Windows. 

The structure of `ls` command when using gsutil is:
```
gsutil ls gs://folder/to/check
```
The common use of `gsutil ls` command is mentioned under the [General FAQ section](wiki/General-FAQ#generate-list-file-for-workflow-inputs).

It is common to pair `gsutil ls` command with the `>` operator. `>` refers to the redirection operator which indicates that all outputs of the command before the operator will be written to the location given after the operator.

`ls > output.txt` would mean that the output that `ls` is supposed to print as a response to your command will be written to the `output.txt` file.

### `cp` command

`cp` refers to the copy command. It copies all given files to the destination provided. This can be done locally as well, the structure of the command to type is `cp source destination`

**File to Folder copy**

This takes the form
```
gsutil cp path/to/folder/* gs://destination_folder/
```
The `*` given here is referred to as a "wildcard", in this case it means all files within the given folder.

**Folder to Folder copy**

This takes the form
```
gsutil cp -r path/to/folder/ gs://destination_folder/
```
The `-r` option given is a recursion flag, meaning gsutil will go into the folder and check all its subfolders as well. Note that this creates an additional folder at the destination. If `path/to/folder/` contains file a, then this file's URI will be `gs://destination_folder/folder/a`
