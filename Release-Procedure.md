Describes how to make a new release of the NeXus definitions repository.

*    Make the changes to file(s) in the definitions repository
*    Change the version in the NXDL file (such as `v3.3`)
*    Commit the changes into the repository and note the GitHub commit code (SHA)
*    Create a tag from that commit using the same version string (such as `v3.3`)
*    Create a release from that tag using the same version string (such as `v3.3`)
*    Build a PDF version of the manual
     - follow the naming pattern in use
     - `nexus-` + release name + yyyy-mm-dd + GitHub commit code + `.pdf`
     - example: `nexus-v3.2-2016-11-22-32b130a.pdf`
*    Commit the PDF manual as-built into https://github.com/nexusformat/definitions/legacy_docs

--------------

## background

* https://github.com/nexusformat/NIAC/issues/1#issuecomment-308834940
* https://github.com/nexusformat/NIAC/issues/1#issuecomment-308838075