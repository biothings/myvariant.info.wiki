Welcome to the myvariant.info wiki!

Roadmap
=======
* Setup public server
* Add "data plugins" (importers) for available variant annotation resources
* Setup staging server for external "data plugin" contributors to test their code
* Complete REST API implementation
* Create Python and R native clients
* Investigate the possibility of using myvariant.info data as the backend for popupar variant annotation tools, like ANNOVAR, SNPEFF.


Variant resources
==================
* [dbSNP](http://www.ncbi.nlm.nih.gov/SNP/) _loaded_
* [COSMIC](http://cancer.sanger.ac.uk/cancergenome/projects/cosmic/)  _loaded_
* [MutDB](http://mutdb.org/) loaded
* [dbNSFP](https://sites.google.com/site/jpopgen/dbNSFP)  _loaded_
* [SNPedia](http://www.snpedia.com) _loaded_
* gwassnps _loaded_ (from ucsc)
* docm _loaded_ (variant collections from Obi Griffith's group)
* [EVS](http://evs.gs.washington.edu) _loaded_
* [1000Genomes](http://www.1000genomes.org/) 
* [GRASP](http://apps.nhlbi.nih.gov/Grasp/overview.aspx)
* [CADD](http://cadd.gs.washington.edu) _loaded_
* [ClinVar](http://www.ncbi.nlm.nih.gov/clinvar/) _loaded_
* [EMVclass](http://genetics.emory.edu/egl/emvclass/emvclass.php) _loaded_
* [EVA](http://www.ebi.ac.uk/eva/)
* [ExAC](http://exac.broadinstitute.org/)

Guideline: JSON documents for variants
================================

    {
        "_id": <variant_id>,
        "attr1": <value_1>,
        "attr2": <value_2>
        ...
     }

* \<variant_id\> should follow [HGVS](http://www.hgvs.org/mutnomen/recs-DNA.html) standard.

* a real example:

        {
          '_id': u'chr1:g.35366C>T',
          'allele1': u'C',
          'allele2': u'T',
          'chrom': u'chr1',
          'chromEnd': 35367,
          'chromStart': 35366,
          'func': u'unknown',
          'rsid': u'rs71409357',
          'snpclass': u'single',
          'strand': u'-'
        }


Resources:
==========

* MyGene.info
    * http://mygene.info
    * MyGene.info repos

       * https://bitbucket.org/sulab/mygene.hub/src   (backend)
       * https://bitbucket.org/sulab/mygene.info/src (frontend)

* mutdb (Mooney lab)
    * missense mutations from COSMIC, UniProt, dbSNP
    * (Sean will send dumps, maybe expose an API)