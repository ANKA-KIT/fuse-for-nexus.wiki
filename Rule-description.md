# Rule description

A rule has a map of options, where a key is the name of a node as it appears in the xml file (e.g. fsobject_type) and the value is a value of the node as it appears in the xml file (e.g. FOLDER).

Since the rule is responsible for providing data to a user, the rule has a method to handle the data from nxobject in appliance with the xml file description. Thus each nxobject has rules that are responsible for representing data from this nxobject in FUSE. The rule can be applied to nxobject by declaring it in the xml file. However, even if the rule is declared in the xml file it can be omitted if there are any errors in the xml rule description. If a rule has been omitted the hardcoded rule applies to nxobject. Hardcoded rules are the following: display NXField as a file without extension containing raw data from NXField, and display NXGroup as a folder. Also each case of omitting a rule will be logged, so one can easily find the reason why the rule was omitted.

[Introduction] (Introduction)