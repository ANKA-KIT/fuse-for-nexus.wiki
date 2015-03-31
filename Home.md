This project allows to mount a NeXus file as a "normal" filesystem based on information stored in an xml file.
As such the information stored inside a NeXus file can be easily browsed.

This code has been originally developped at the Karlsruher Institute of Technology for the ANKA Synchrotron Radiation Facility.

==General description==
The content of a NeXus file is represented in a user-friendly way by filter rules based on a xml file. So the main part of the application is a rule. It gets the options from the xml file and gets the data from the NeXus object (nxobject). Thus the rule is responsible for providing data to user in a representation that described in a xml file. Up to now there are two ways of data representation available: ImageData, TableData. 

[RuleDescription](Rule description)