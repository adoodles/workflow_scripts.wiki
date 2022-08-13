Expand common errors:
- ___ not found (megahit, conda etc)
-- usually caused by $PATH not correct. Add additional line of export PATH="added path:$PATH" to command.
- ___ permission denied: unix's file permission system. Usual solution add `chmod a+rx ___`


TODO:
- current iteration of mspminer Docker has line ```RUN yes "yes" | bash /Downloads/Anaconda3-2022.05-Linux-x86_64.sh``` which causes Anaconda to be installed in a folder called 'yes'. Workarounds are currently in place but does not look nice.
- Add numpy installation to mspminer Dockerfile
- bam2counts.py script used in MaptoCount step in mspminer workflow does not raise error since it uses subprocess.getoutput. Consider changing to subprocess.check_output.
- In the same vein, bam2counts.py script is taken from external sources and is coded for python 2, it uses the `commands` module that is deprecated. In current workflow it is changed to `subprocess` using sed command. Not a good fix. Perhaps uploading an edited script to own github repo?
