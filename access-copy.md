# Access Copies (DIPs)

## Definition

Access copies or DIPs are the version of an information package that should be provided to researchers.

DIPs are made when the preservation version (AIPs) cannot be provided to researchers.
It is most often to redact sensitive information,
but may also be to reformat or reorganize in a way that improves access but is insufficient for preservation.

## DIP ID

When there is a 1:1 relationship between an AIP in ARCHive and the DIP,
the DIP ID is AIPID_access. Example: harg-ms3953er0006_access

When there is not a 1:1 relationship, the DIP ID is dept-coll-access-######.
Example: rbrl-190-access-000013

All DIP IDs must contain "access" to disambiguate them from AIPs retrieved from ARCHive.

## Creating DIPs

1. Make a folder named collid_Access_Copies in the born-digital access copies folder for this department on Hub.
2. Within the collection folder, make one folder per DIP with the finalized access copies.
   * Naming convention is DIPID_Title
   * Use [dip-numbering.py](https://github.com/uga-libraries/processing-scripts) to add the DIP ID automatically.
   * If the title is long, use the first few words. 
     The goal is to provide additional information to make sure we give researchers the correct DIP.
3. Use [dip-packaging.py](https://github.com/uga-libraries/processing-scripts) to tar and zip the DIPs 
   and make an MD5 manifest of the zips for future validation.
4. Assign a Special Access Policy rights statement in ARCHive to give us a warning that access copies exist.

DIPs are tarred and zipped to save space, 
to protect from accidental deletion or editing of individual files while staff navigate these folders, 
and to support more efficient operation of Hub for DIPs that contain millions of files.