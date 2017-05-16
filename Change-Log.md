
## Release 0.2

Knowledge bases:
  * harvest all genes
  * harvest evidence from cornell
  * remove bmeg harvester (for now)
  * cgi:
    * cleanup property naming
    * lookup variant location
 
UX:
  * updated dashboards
  * experimental tag cloud
  * cli utility to `tag` evidence

Downstream integration:
  * change default kafka topic
  * elastic: 
    * prevent field explosion, store source json as string
    * elastic utils

Project misc:
  * remove unnecessary files
