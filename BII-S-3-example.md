*Recreate the BII-S-3 study example using ISA model class objects*

This example documents how to create a full ISA set of objects that can then be serialized to ISA tab or ISA JSON. While this code if quite verbose, you can of course generalise it in your own code.

First, create the investigation object and populate with content that would correspond with the `INVESTIGATION` section of an ISA tab file.

    from isatools.model.v1 import *

    # Create the root investigation object with an identifier
    i = Investigation(identifier="BII-S-3")  

    # Create some ontology source references
    term_source_chebi = OntologySourceReference(
        name='CHEBI',
        file='http://data.bioontology.org/ontologies/CHEBI',
        version='78',
        description="Chemical Entities of Biological Interest Ontology")
    term_source_efo = OntologySourceReference(
        name='EFO',
        file='http://data.bioontology.org/ontologies/EFO',
        version='111',
        description="Experimental Factor Ontology")
    term_source_obi = OntologySourceReference(
        name='OBI',
        file='http://data.bioontology.org/ontologies/OBI',
        version='21',
        description="Ontology for Biomedical Investigations")
    term_source_ncbitaxon = OntologySourceReference(
        name='NCBITAXON',
        file='http://data.bioontology.org/ontologies/NCBITAXON',
        version='2',
        description="National Center for Biotechnology Information (NCBI) Organismal Classification")
    term_source_pato = OntologySourceReference(
        name='PATO',
        file='http://data.bioontology.org/ontologies/PATO',
        version='160',
        description="Phenotypic Quality Ontology")
    # Attach ontology sources to the investigation ontology_source_references list
    i.ontology_source_references.append(term_source_chebi)
    i.ontology_source_references.append(term_source_efo)
    i.ontology_source_references.append(term_source_obi)
    i.ontology_source_references.append(term_source_ncbitaxon)
    i.ontology_source_references.append(term_source_pato)

    # Create two comments. The first contains an empty string, the second as some value set
    comment_created_with_config = Comment(name='Created With Configuration')
    comment_last_opened_with_config = Comment(name='Last Opened With Configuration')
    comment_last_opened_with_config.value = "GSC MIxS human gut"
    # Attach comments to the investigation comments list
    i.comments.append(comment_created_with_config)
    i.comments.append(comment_last_opened_with_config)

Next, let's create the study content that would typically correspond to an ISA tab file's `STUDY` section.

    # Create study object and associated metadata
    s = Study(
        identifier='BII-S-3',
        title="Metagenomes and Metatranscriptomes of phytoplankton blooms from an ocean acidification mesocosm experiment",
        description="Sequencing the metatranscriptome can provide information about the response of organisms to varying environmental conditions. We present a methodology for obtaining random whole-community mRNA from a complex microbial assemblage using Pyrosequencing. The metatranscriptome had, with minimum contamination by ribosomal RNA, significant coverage of abundant transcripts, and included significantly more potentially novel proteins than in the metagenome. This experiment is part of a much larger experiment. We have produced 4 454 metatranscriptomic datasets and 6 454 metagenomic datasets. These were derived from 4 samples.",
        submission_date='15/08/2008',
        public_release_date='15/08/2008',
        filename='s_BII-S-3.txt'
    )
    # Add some comments that are specific for SRA format submissions to ENA
    comment_sra_broker_name = Comment(name='SRA Broker Name', value='OXFORD')
    comment_sra_center_name = Comment(name='SRA Center Name', value='OXFORD')
    comment_sra_center_project_name = Comment(name='SRA Center Project Name', value='OXFORD')
    comment_sra_lab_name = Comment(name='SRA Lab Name', value='Oxford e-Research Centre')
    comment_sra_submission_action = Comment(name='SRA Submission Action', value='ADD')
    s.comments.append(comment_sra_broker_name)
    s.comments.append(comment_sra_center_name)
    s.comments.append(comment_sra_center_project_name)
    s.comments.append(comment_sra_lab_name)
    s.comments.append(comment_sra_submission_action)
    s.comments.append(Comment(name='Study Funding Agency'))
    s.comments.append(Comment(name='Study Grant Number'))

    # A design descriptor is an ontology annotation. Make sure you point term_source to an ontology_term_source
    dd = OntologyAnnotation(
        name='time series design',
        term_source=term_source_obi,
        term_accession='http://purl.obolibrary.org/obo/OBI_0500020'
    )
    s.design_descriptors.append(dd)  # Add your design descriptors to the design_descriptors list

    # Publications can be associated with a Study, but also to an Investigation (but not in this example)
    pub_1 = Publication(
        pubmed_id='18725995',
        doi='10.1371/journal.pone.0003042',
        author_list="Gilbert JA, Field D, Huang Y, Edwards R, Li W, Gilna P, Joint I.",
        title="Detection of large numbers of novel sequences in the metatranscriptomes of complex marine microbial communities.")
    pub_1.status = OntologyAnnotation(
        name='indexed in PubMed'
    )
    pub_2 = Publication(
        pubmed_id='18783384',
        doi='10.1111/j.1462-2920.2008.01745.x',
        author_list="Gilbert JA, Thomas S, Cooley NA, Kulakova A, Field D, Booth T, McGrath JW, Quinn JP, Joint I.",
        title="Potential for phosphonoacetate utilization by marine bacteria in temperate coastal waters.")
    pub_2.status = OntologyAnnotation(
        name='indexed in PubMed'
    )
    s.publications.append(pub_1)
    s.publications.append(pub_2)

    # Study factors need to be declared before using Factor Values in the study or assay graphs
    factor_dose = StudyFactor(name='dose',  # factor_types are ontology annotations
                              factor_type=OntologyAnnotation(name='dose',
                                                             term_source=term_source_efo,
                                                             term_accession='http://www.ebi.ac.uk/efo/EFO_0000428'))
    factor_compound = StudyFactor(name='compound',
                                  factor_type=OntologyAnnotation(name='chemical substance',
                                                                 term_source=term_source_chebi,
                                                                 term_accession='http://purl.obolibrary.org/obo/CHEBI_59999'))
    factor_collection_time = StudyFactor(name='collection time',
                                         factor_type=OntologyAnnotation(name='time',
                                                                        term_source=term_source_pato,
                                                                        term_accession='http://purl.obolibrary.org/obo/PATO_0000165'))
    s.factors.append(factor_dose)
    s.factors.append(factor_compound)
    s.factors.append(factor_collection_time)