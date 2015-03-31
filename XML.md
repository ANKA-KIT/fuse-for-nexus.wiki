# XML File description
# Introduction

The application could work with a default xml file that is stored in {install_prefix}/share/rules.xml or with a xml file passed as a parameter. If the xml file is passed as a parameter the default xml file won't be used. In the xml file there are two types of rules may be declared: default rules, and specific rules.

Default rules may be defined in the xml file within the tag default_rules. For each xml rule there is a standard way how it should be written in the xml file, specification for them see below. All other parameters (elements) in the default rules that are not in this specification will be omitted. Also the parameters fsobject_type and extension (if fsobject_type is “FILE”) are always mandatory. Up to now there are two default rules available: image, and table_csv. They will be described in details below.

The specific rules for certain nxobject may be defined in the tag specific_rules. The rule for certain nxobject should be defined in the element object. This rule must contain a xml elements path and fsobject_type. If there is no one of these elements rule cannot be applied and would be omitted. Each specific rule should contain an element mode to declare what type of rule should be applied (image or table_csv). This mode should have value like one of the default rules named, e.g. image. So the options that is defined in the default rule xml element will be passed to a specific rule and will be replaced if the specific rule has the same options with another values. For example, if specific_rules /object/mode is “table_csv”, so there should be element specific_rules/object/table_csv which contains some representation parameters, e.g. column order (column_order) or some characteristics for each column, such as: column title, column value format, or path for nxobject which contains values. Each mode has a standard parameter set, that would be described below.

All node names should be written in lower case only. If there is any misprint in a element name or value the default or hardcoded value will be applied and the error message will be logged. If there are errors in xml structure, the xml file won't be opened and application will abort.

Description of rule modes (they are similar for default and specific rules): 

## image. The list of elements in xml file

1.     colorscheme. Defines the color metric, such as RGB, grayscale, etc. The value should be one of the following: RGB, MINISBLACK, MINISWHITE, 0, 1, 2 (TIFF 6.0 specification may be found here: [http://partners.adobe.com/public/developer/en/tiff/TIFF6.pdf] ). This parameter is optional.
2.     bit. Defines number of bits per pixel, must be multiple of 8. This parameter is optional. 

## table_csv. The list of parameters

1.  separator. Defines the separator character, default is comma. This parameter is optional.
2.  columns_count. Defines the numbers of columns in table. Mandatory.
3.  column_order. Defines the order of columns. To define it this node should have the list of nodes item containing values “columnX” where X is the number of the column from 1. If there is no such column it will omit it. For instance if there is no column4 in data array, this column will be omitted and the next column will take this place. This parameter is optional.
4.  columnX, where X is the number of the column from 1. Optional. Defines the following column parameters: 

* title. Defines the header of column. This parameter is optional.
* path. Defines the path to nxobject where the values are located, must be a relative path and should start with “./”. Helpful if NXGroup should be represented as a file. This parameter is optional.
* precision. Defines the decimal precision to be used to format floating-point values. This parameter is optional. 

Also there are two mandatory parameters for all kind of rule modes, they are the following:

1. fsobject_type. Defines the type of filesystem object, such as FOLDER or FILE. This parameter is mandatory.
2. extension. Defines the extension of file if the fsobject is FILE, or defines the extension of all files within this folder if the fsobject is FOLDER. This parameter is mandatory. 
