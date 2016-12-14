# Documentation

## Automatic metadata import in deposit workflow
``The extension requires the following entries in dspac.cfg:`
`Address parameter `

`doi.url=http://www.crossref.org/openurl/?pid=<your crossref pid>&format=unixref&noredirect=true&id=doi:`
`pubmed.url=http://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&retmode=xml&id=`
`gbv.url=http://sru.gbv.de/gvk?version=1.1&operation=searchRetrieve&maximumRecords=10&recordSchema=picaxml&query=pica.ppn=`

`XSLT submission`

`#Configure XSLT-driven submission crosswalk for PMID`
`crosswalk.submission.PMID.stylesheet = crosswalks/pmid_dim.xsl`

`#Configure XSLT-driven submission crosswalk for DOI via CrossRef`
`crosswalk.submission.DOI.stylesheet = crosswalks/crossref_dim.xsl`

`#Configure XSLT-driven submission crosswalk for PPN via CrossRef`
`crosswalk.submission.FSID.stylesheet = crosswalks/ppn_dim.xsl`

`
