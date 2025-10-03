`bio-cwl-tools` catalog
=======================

This project aims to provide a searchable catalog of [`bio-cwl-tools`][bct].

Background
----------

`bio-cwl-tools` is a collection of essential bioinformatics tools with their
[Common Workflow Language (CWL)][cwl] bindings. CWL offers excellent support
for software [metadata][cwl-guide-metadata] based on the [Schema
Salad][schema-salad] standard. The structure of CWL files natively facilitates
record-keeping, cataloging, and information curation as part of the research
and software-development processes.

In this project, we aim to implement such a catalog based on the CWL files in
the `bio-cwl-tools` Git repository. This catalog will help any user --
newcomers to bioinformatics, software developers, and maintainers -- to locate,
reference, and share CWL bioinformatics resources.

Technical requirements (draft)
------------------------------

1. The catalog Web app should preferably be static and self-hosted, and the
   search/filter functionalities should leverage client-side Web APIs to enable
   use everywhere, even off-line if possible.
2. There should be scripts to process the `bio-cwl-tools` repo and produce the
   JSON data files powering the search/filter Web interface. The scripts can be
   run periodically or on-demand, producing versioned data.
3. The metadata gleaned from `bio-cwl-tools` should be cross-correlated with
   external ontologies such as [SWO][swo] and [EDAM][edam].
4. Consider a hosted 'reference' copy as the Web presence of citable records.

Your help is needed!
--------------------

This is an ongoing project and your help is wanted and appreciated. Please feel free to use the [issue tracker](https://github.com/PGPinformaticsLabs/bio-cwl-tools-catalog/issues) for any related discussions.

[bct]: https://github.com/common-workflow-library/bio-cwl-tools
[cwl]: https://www.commonwl.org/
[cwl-guide-metadata]: https://www.commonwl.org/user_guide/topics/metadata-and-authorship.html
[schema-salad]: https://www.commonwl.org/v1.2/SchemaSalad.html
[swo]: https://www.ebi.ac.uk/ols4/ontologies/swo "Software Ontology"
[edam]: https://edamontology.org/
