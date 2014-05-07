Welcome to the myvariant.info wiki!

Roadmap
=======
* Setup public server
* Add "data plugins" (importers) for available variant annotation resources
* Setup staging server for external "data plugin" contributors to test their code
* Complete REST API implementation
* Create Python and R native clients
* Investigate the possibility of using myvariant.info data as the backend for popupar variant annotation tools, like ANNOVAR, SNPEFF.


Demo
=====

* Get a variant from a ID:

   http://localhost:8000/api/variant/1:g.35367C>T

* Making queries ([query syntax](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html#query-string-syntax)):
    
    * query for anything

       http://localhost:8000/api/query?q=rs71409357

    * query for a genomic range

        http://localhost:8000/api/query?q=chr1:35366-35800

    * query for one or more fields

        http://localhost:8000/api/query?q=dbsnp.snpClass:single

    * support wild char
    
    * support regex

    * boolean query (AND, OR, NOT)

      http://localhost:8000/api/query?q=(NOT func:unknown)

    * faceting

      http://localhost:8000/api/query?q=(NOT func:unknown)&facets=func&size=0


Stats
======

   * dbsnp (13392111)
   * mutdb (420246)
   * gwassnps(15030)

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