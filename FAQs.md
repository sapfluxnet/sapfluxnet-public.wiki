### Frequently asked questions and answers

> How do I contribute datasets that include sap flow data for treatment and control individuals **within a site**?

* If _treatments_ refer to different plant-level characteristics, **without affecting either the environmental drivers or the stand-level attributes** (e.g. co-occurring defoliated and non-defoliated trees) this can be simply **coded for each plant** in the `pl_treatment` variable, see (Plant Metadata Variables) [[Metadata Variables Dictionary#plant-metadata-variables]]. The field `pl_remarks` can be used to give further details of the treatment.


* If _treatments_ involve **experimental manipulations of atmospheric or edaphic drivers** (e.g. warming, irrigation, throughfall exclusion), we recommend creating **separate datasets for each level of the treatment** (e.g. one dataset for _irrigated_ and another for _control_), with the corresponding plants and associated environmental drivers. This can be coded in the field `st_treatment`, see (Stand Metadata Variables) [[Metadata Variables Dictionary#stand-metadata-variables]]). This also means that some metadata and data will remain the same between these datasets if they are unaffected by the treatments (e.g. meteorological data in an irrigation experiment). The field `st_remarks` can be used to give further details of the treatments.

* In any case, if _treatments_ involve modifications at the stand level (e.g. thinning), **separate datasets for each level of the treatment** should be used.

> How do I contribute datasets that include replicated treatments **within a site**?

* If treatments are replicated, we also suggest creating separate datasets as explained above. The **site_md** sheet will need to be replicated for each different dataset. The type of treatment can be coded in `st_treatment` and the replicate or block number can be coded in `st_code`. Some variables in the **environmental_md** sheet, if unique for the site or within each replicate/block, will also need to be replicated accordingly. 