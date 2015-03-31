This page describes the setup of your environment
# Introduction

Certainly, the application checks the parameters passed to it. If there is some troubles with them, it will show an error message, that will help to figure out what is the problem, and abort. The next step is to create a tree of objects containing rules. So the application looks through the NXFile and for each nxobject it is trying to find a declared xml rule. If there is a match it validates the rule and if there are any errors in the xml rule description or there is at least one required option missing the rule will be omitted and the error message with the details is logged. Therefore if rule is trying to be applied to a nxobject it validates before it. Thus if rule do not match to any nxobject it does not validate, that means the xml file does not validate fully, only the rules that are in use are validating.
How to use

After application was installed it could be started by a command: NXFS [FUSE options] [XML file] <NeXus_file> <mountdir>. Parameters description:

1. FUSE options can be found by typing the command: NXFS -h.
2. XML file is optional. There is a default xml file stored in install_prefix}/share/rules.xml. So there are two ways to set up or update a xml rules description. First one is to change the default xml file, second one is to create xml file and pass it as a parameter to application.
3. [NeXus]([NeXus]) file. Up to now the only supported NeXus format is hdf5.
4. mountdir. It is directory to be used to mount the FUSE there. This directory should be empty. 

The application starts in read only mode, so one cannot write new files or folders, neither update existing. Otherwise it is fully accessible, therefore one can easily browse through it, open files with any tools, and copy files or folders in another place on local disk. To unmount the FUSE one should type the following command:

fusermount -u \<your_mountdir\>

Log file description

While application is running it writes the log file to help user understand what went wrong in application. Log file is located in /tmp/NXFS.log. Log file contains different types of errors. Errors caused by wrong or inappropriate values from XML file will have the description of problem, and the nxobject that cause the problem. There are also some messages that may be not an error message, but they will explain why was chosen the current way of representation.

[XML](XML)
