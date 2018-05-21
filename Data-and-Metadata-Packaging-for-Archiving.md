### Introduction:
QDR is planning to submit copies of published datasets, in packaged archival form, to the Digital Preservation Network.

After some initial review of Dataverse's existing metadata export formats, relevant standards and recommendations, the internal structure of archival packages in DPN, the ability to add new metadata terms to Dataverse and the plans for additional provenance...

Our discussion at QDR led us to look at the combination of an OAI-ORE metadata format (serialized in json-ld) and a zipped BagIT bag as a potential format that would allow transfer of a single file per dataset to an archiving service (with the potential for multi-file or holey Bags as a means to support larger datasets). In order to ground our thinking and provide something concrete for discussion with the larger Dataverse community, we are exploring, on the feature/QDR-953 branch, a proof-of-concept implementation of an OAI-ORE map metadata export and the generation of a zipped BagIT bag data/metadata export.

To focus on these implementations rather than create a new mechanism to invoke their creation, I've temporarily added both to the Metadata Export menu as additional 'metadata' exporters (not so valid for the Bag as it contains data as well). (In doing so, I ended up implementing streaming output for exporters (as recommended in the comments) to be able to support the binary export of a zipped bag). Which will probably become a separate PR to Dataverse.)

### Overall Plan:
QDR is interested in storing an archival copy of published datasets with [DPN](http://dpn.org/) using their DuraCloud service. The intent is for this to be an automatic part of the publication process (versus a separate/optional step after publication or applicable to data in draft/review/other state). The archival copy would be for QDR's administrative use, i.e. community access to the dataset would continue to be through Dataverse and the archived copy would only be accessible to QDR staff and used as a means of validating and, if necessary, restoring the copy in Dataverse. To support this use, the archival copy must include fixity information and be metadata-complete (including all the information needed to recreate a dataset). QDR's incremental development plan involves:
* Creating archival copies that can be manually submitted to DPN
* Automating the submission of archival copies as part of the publication process
* Providing status on the archival copy within Dataverse
* Enabling validation of data and metadata between the published and archival copies (fixity-related validation for files and either fixity of the export format or content-based validation of metadata)

### OAI-ORE and BagIT:
BagIT (specifically a complete, zipped Bag) and OAI-ORE (specifically the json-ld serialization) seem like a natural choice for use in creating an archival copy of a dataset. BagIT defines a folder structure for organizing data and metadata and requires a few files to provide some minimal descriptive and fixity information. BagIt does not limit the format of data files and allows for additional metadata - within required files or as separate files.
OAI-ORE is, analogously, an extensible schema that addresses the basics of identifying an aggregation (e.g. a DV Dataset) and its aggregated resources (e.g. DV Datafiles) and separating concepts of metadata about an aggregation from the aggregation itself. As a semantic format, ORE has the advantage that terms from other schema can be added anywhere (versus an XML structure like METS where extensions are limited to specific points in the hierarchical structure.) Using json-ld for ORE helps improve readability and makes it easy to leverage json libraries already included in DV for generating it.

### Mapping a Dataset to OAI-ORE


