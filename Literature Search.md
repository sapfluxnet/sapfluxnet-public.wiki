## Literature search

A first exploration of what search engines can find on sap flow-related research.  

  - **Google Scholar** (26/08/2015)
    `(FULL TEXT) "sap flow" OR "sapflow" OR "sap flux" OR "sapflux"`
    (excluding patents and citations), throwing more than 17000 hits.
    Searching in the title instead,
    `(TITLE) "sap flow" OR "sapflow" OR "sap flux" OR "sapflux"`,
    (excluding patents and citations), more than 3000 citations.

  - **Web of Science**
    Using topic (TS) `TS=("sap flow" OR "sapflow" OR "sap flux" OR "sapflux")`
    more than 6000 citations. With this engine, there is no way of saving more
    than 50 items at a time.  

  - **Scopus**
    `TITLE-ABS-KEY ("sap flow" OR "sapflow" OR "sap flux" OR "sapflux")`
    results in 2438 citations. Only 2000 can be directly exported to
    BibTex format.
    When using **Scopus** to save records from a literature search (maximum
    2000 entries), make sure to select *all available information* after
    specify the download format (`csv`, `bib`, etc.). This way, you will
    get the field `correspondence_address1`, where email is stored.

### Scopus

Initial search was performed on 26/08/2015, so to retrieve only new
references after that date, in **Scopus** you can perform the following
search:

`TITLE-ABS-KEY ("sap flow" OR "sapflow" OR "sap flux" OR "sapflux") AND ORIG-LOAD-DATE > 1440633600`

The last bit `ORIG-LOAD-DATE` tells **Scopus** to search only after a given
date, expressed in UNIX time (seconds after 01-01-1970). Use online conversion
tool such as [http://www.onlineconversion.com/unix_time.htm](http://www.onlineconversion.com/unix_time.htm)
and get the UNIX time value.

Email is retrieved in the `.bib` file, but the format is not correct. To fix this
open the `.bib` file in *gedit*, or your favorite text editor and find/replace
the following:

find: `; email:` replace: `},email={`  

To append the new results to an existing **jabref** database:

  1. Open in **jabref**

  2. Go to *Options* - *Preferences* - *Entry table columns*

  3. Use the *append database* option in **jabref** to add to the existing
     database.
