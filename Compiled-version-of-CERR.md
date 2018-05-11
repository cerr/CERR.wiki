### Compiling on your own

The first step is to download the "master" branch of CERR. This can be done using the git bash. After switching to the directory where you want to download the files, use the following command to download the "master" branch:

` git clone git@github.com:cerr/CERR.git --branch master --single-branch `

After downloading the "compiled" branch to (say) /home/.../.../linux_master/, follow the steps listed below to generate the CERR Exceutable file.

1. Fire up Matlab. Go to Home --> Set Path. Set the path to "Default". Add /home/.../.../linux_master/ with sub-directories to the Matlab path.
2. Issue the following command on Matlab command line:
`compile_CERR('/home/.../.../linux_master/CERR', '/home/.../.../target_executable_dir')`
3. To test if CERR compiled correctly, change Matlab current directory to `/home/.../.../target_executable_dir` and issue the following command on Matlab command line:
`!CERR `

Note that it might take couple of minutes for the CERR GUI to load, if this is the first time you are invoking `!CERR`. Subsequent calls to the executable should be fast to load the GUI.


### Using the compiled version
1. Install the [Matlab Component Runtime](http://www.mathworks.com/supportfiles/downloads/R2015b/deployment_files/R2015b/installers/win64/MCR_R2015b_win64_installer.exe). This needs to be installed just once.
2. Download the Executable version for 64-bit Windows 7 operating system at [CERR binaries](http://www.cerr.info/files/compiled_cerr_win7_64bit_Feb_25_2016.zip).

