Below are two manually generated mock ups of a print monograph cataloged with BF Lite (per the spreadsheet available at ----- ) and extended with other RDF vocabularies to comply with RDA rules and local NLM cataloging practice (e.g., recording the full name of the country of publication separately from the 008 fixed field code).  These mock ups are intended to provide an example of bibliographic data cataloged in a modular BIBFRAME model as supported by NLM.

The data was not converted from a MARC record, hence it does not include data that would normally be recorded in MARC but is not accounted for by RDA.  Also, local data normally recorded by NLM in a MARC record is excluded as we consider whether or not it is useful to continue recording this information in a linked data environment.  

The first mock up uses BF Lite extended mainly with Zepheira’s more specific BF vocabularies (e.g., +Library, Relation, etc.).  The second mock up uses BF Lite extended mainly with RDA RDF properties.  To facilitate human readability, we created namespaces that transparently reflect the vocabulary used as follows: 
 
bf = BF Lite (see http://bibfra.me/view/lite/ )  
bf+library = BF+Library (see http://bibfra.me/view/library/ )  
bf+relation = BF+Relation (see http://bibfra.me/view/links/ )  
rdae/rdam/rdaw/rdau = RDA RDF (see http://www.rdaregistry.info/ )  
modsrdf = MODS RDF (see http://www.loc.gov/standards/mods/modsrdf/ )  

## The contributions of Rudolph Virchow (1821-1902) to obstetrics and gynaecology  
**(NLM UI@035$9 101651411)**

### Mock up #1

’http://NLMCAMMS/Instance/I101’ a bf:Instance ;  
bf:instantiates ’http://NLMCAMMS/Works/W101’  ;  
bf:title ‘The contributions of Rudolph Virchow (1821-1902) to obstetrics and gynaecology’  ;     
bf+library:statementOfResponsibility ‘vorgelegt von Charles Abraham Greene’  ;  
bf+library:publication  ‘http://NLMCAMMS/Event/PE1’  ;  
bf:medium ‘http://NLMCAMMS/MediaTypes/002’   ;  
bf:format  ‘http://NLMCAMMS/Format/002’  ;  
rdae:contentType  ‘http://NLMCAMMS/ContentTypes/002’  ;  
bf:extent ‘32 pages’  ;  
bf:note ‘At head of title: From the Department of the History of Medicine of the University of Basel, Basel, Switzerland’ ;  
bf+library:bibliographyNote ‘Includes bibliographical references (pages 31-32)’ .  

‘http://NLMCAMMS/Event/PE1’ a bf:ProviderEvent  ;
	rdam:publicationStatement  ‘Basel : National-Zeitung, 1960.’  ;
bf:providerAgent ‘http://NLMCAMMS/NameAuth/A103’  ;
bf:providerPlace  ‘http://NLMCAMMS/GeogAuth/P101’  ;
bf:providerPlace  ‘http://NLMCAMMS/CountryCodes/C001’ ;
bf:providerDate  ‘1960’ .

**The following represents NLM local authority data and/or locally cached linked data relating to Instance http://NLMCAMMS/Instance/I101 and its events**  

‘http://NLMCAMMS/Works/W101’ a bf:Work ;
bf:authorityLink ‘http://worldcat.org/entity/work/id/8222191’  ;
bf:title ‘Contributions of Rudolph Virchow (1821-1902) to obstetrics and gynaecology’  ;  
bf:date ‘1960’ ;
bf:language ‘http://NLMCAMMS/Languages/001’ ;
bf+relation:author ‘http://NLMCAMMS/NameAuth/A101’  ; 
bf:subject  ‘http://NLMCAMMS/Concept/S101’  ;
bf:subject  ‘http://NLMCAMMS/Concept/S102’  ;
bf:subject  ‘http://NLMCAMMS/Concept/S103’  ;
bf:subject  ‘http://NLMCAMMS/Concept/S104’  ;
modsrdf:classification ‘(NLM) WQ 11.1’  ;
bf:genre ‘http://NLMCAMMS/form/F1’  ;  
bf+library:dissertationNote  ‘Doctoral. Universitat Basel, 1960. Inaugural-Dissertation’  .

‘http://NLMCAMMS/NameAuth/A101’ a bf:Person ;
bf:authorityLink  ‘http://id.loc.gov/authorities/names/n2015182796’ ;
bf:name ‘Greene, Charles Abraham, 1933-‘   .
 
‘http://NLMCAMMS/Concept/S101’ a bf:Concept ;
bf:authorityLink  ‘http://id.nlm.nih.gov/mesh/D009774Q000266’  ;
bf:focus  ‘http://NLMCAMMS/SubjectAuth/S301’  ;
bf:label  ‘Obstetrics -- history’  .

‘http://NLMCAMMS/SubjectAuth/S301’ a bf:Topic  ;
	bf:authorityLink  ‘http://id.nlm.nih.gov/mesh/D009774’  ;
bf:label  ‘Obstetrics’  .

’http://NLMCAMMS/Concept/S102’ a bf:Concept  ;
bf:authorityLink ‘http://id.nlm.nih.gov/mesh/D006176Q000266’ ; 
bf:focus ‘http://NLMCAMMS/SubjectAuth/S302’  ;
bf:label ‘Gynecology—history’  .  

’http://NLMCAMMS/SubjectAuth/S302’ a bf:Topic   ;
bf:authorityLink ‘http://id.nlm.nih.gov/mesh/D006176’ ; 
bf:label ‘Gynecology’  .  

’http://NLMCAMMS/Concept/S103’ a bf:Concept  ;
bf:authorityLink ‘http://id.nlm.nih.gov/mesh/D049672’ ; 
bf:focus ‘http://NLMCAMMS/SubjectAuth/S303’  ;
bf:label ‘History, 19th Century’  .

’http://NLMCAMMS/SubjectAuth/S303’ a bf:Topic ;
bf:authorityLink ‘http://id.nlm.nih.gov/mesh/D049672’ ; 
bf:label ‘History, 19th Century’  .

’http://NLMCAMMS/Concept/S104’ a bf:Concept  ; 
bf:authorityLink  ‘http://id.loc.gov/authorities/names/n79055263’ ;
bf:focus  ‘http://NLMCAMMS/NameAuth/A304’ ;
bf:label  ‘Virchow, Rudolph, 1821-1902’ .

’http://NLMCAMMS/NameAuth/A304’ a bf:Person  ; 
bf:authorityLink  ‘http://id.loc.gov/authorities/names/n79055263’ ;
bf:name  ‘Virchow, Rudolph, 1821-1902’ .

‘http://NLMCAMMS/Form/F1’ a bf:Form  ;
bf:authorityLink  http://id.nlm.nih.gov/mesh/D019478’  ;
bf:label  ‘Academic Dissertations’  .

‘http://NLMCAMMS/NameAuth/A103’ a bf:Organization  ;
bf:authorityLink  ‘http://viaf.org/viaf/160226261’  ;
bf:name ‘National-Zeitung’  .

‘http://NLMCAMMS/NameAuth/P101’ a bf:Place  ;
bf:authorityLink ‘http://id.loc.gov/authorities/names/n79062979’  ;
bf:label ‘Basel (Switzerland)’ .

‘http://NLMCAMMS/CountryCodes/C001’ a bf:Category  ;
bf:authorityLink   ‘http://id.loc.gov/vocabulary/countries/sz’ 
bf:label ‘Switzerland’  .
.
‘http://NLMCAMMS/Languages/001’ a bf:Category  
bf:authorityLink ‘http://id.loc.gov/vocabulary/iso639-1/en’  ;
bf:label  ‘English’  .

‘http://NLMCAMMS/MediaTypes/002’  a bf:Category ;
	bf:authorityLink  ‘http://id.loc.gov/vocabulary/mediaTypes/n’  ;
	bf:label  ‘unmediated’  .

‘http://NLMCAMMS/Format/002’ a bf:Category   ;
	bf:authorityLink ‘http://id.loc.gov/vocabulary/carriers/nc’   ;
	bf:label  ‘volume’  .

‘http://NLMCAMMS/ContentTypes/002’ a bf:Category   ;
	bf:authorityLink  ‘http://id.loc.gov/vocabulary/contentTypes/txt’  ;
	bf:label ‘text’  .


Mock up #2

’http://NLMCAMMS/Instance/I101’ a bf:Instance ;
bf:instantiates ’http://NLMCAMMS/Works/W101’  ;
bf:title ‘The contributions of Rudolph Virchow (1821-1902) to obstetrics and gynaecology’  ;  
rdam:statementOfResponsibilityRelatingToTheTitleProper ‘vorgelegt von Charles Abraham Greene’  ;
bf:provision ‘http://NLMCAMMS/Event/PE1’  ;
bf:medium ‘http://NLMCAMMS/MediaTypes/002’   ;
bf:format  ‘http://NLMCAMMS/Format/002’  ;
rdae:contentType  ‘http://NLMCAMMS/ContentTypes/002’  ;
bf:extent ‘32 pages’  ;
bf:note ‘At head of title: From the Department of the History of Medicine of the University of Basel, Basel, Switzerland’ ;
rdae:supplementaryContent ‘Includes bibliographical references (pages 31-32)’ ;

‘http://NLMCAMMS/Event/PE1’ a bf:ProviderEvent  ;
	rdam:publicationStatement  ‘Basel : National-Zeitung, 1960.’  ;
bf:providerAgent ‘http://NLMCAMMS/NameAuth/A103’  ;
bf:providerPlace  ‘http://NLMCAMMS/GeogAuth/P101’  ;
bf:providerPlace  ‘http://NLMCAMMS/CountryCodes/C001’ ;
bf:providerDate  ‘1960’ .

The following represents NLM local authority data and/or locally cached linked data relating to Instance http://NLMCAMMS/Instance/I101 and its events 

‘http://NLMCAMMS/Works/W101’ a bf:Work ;
bf:authorityLink ‘http://worldcat.org/entity/work/id/8222191’  ;
bf:title ‘Contributions of Rudolph Virchow (1821-1902) to obstetrics and gynaecology’  ;  
bf:date ‘1960’ ;
bf:language ‘http://NLMCAMMS/Languages/001’ ;
rdaw:author ‘http://NLMCAMMS/NameAuth/A101’  ; 
bf:subject  ‘http://NLMCAMMS/Concept/S101’  ;
bf:subject  ‘http://NLMCAMMS/Concept/S102’  ;
bf:subject  ‘http://NLMCAMMS/Concept/S103’  ;
bf:subject  ‘http://NLMCAMMS/Concept/S104’  ;
modsrdf:classification ‘(NLM) WQ 11.1’  ;
bf:genre ‘http://NLMCAMMS/form/F1’  ;  
rdaw:hasdissertationOrThesisInformation  ‘Doctoral. Universitat Basel, 1960. Inaugural-Dissertation’  .

‘http://NLMCAMMS/NameAuth/A101’ a bf:Person ;
bf:authorityLink  ‘http://id.loc.gov/authorities/names/n2015182796’ ;
bf:name ‘Greene, Charles Abraham, 1933-‘   .
 
‘http://NLMCAMMS/Concept/S101’ a bf:Concept ;
bf:authorityLink  ‘http://id.nlm.nih.gov/mesh/D009774Q000266’  ;
bf:focus  ‘http://NLMCAMMS/SubjectAuth/S301’  ;
bf:label  ‘Obstetrics -- history’  .

‘http://NLMCAMMS/SubjectAuth/S301’ a bf:Topic  ;
	bf:authorityLink  ‘http://id.nlm.nih.gov/mesh/D009774’  ;
bf:label  ‘Obstetrics’  .

’http://NLMCAMMS/Concept/S102’ a bf:Concept  ;
bf:authorityLink ‘http://id.nlm.nih.gov/mesh/D006176Q000266’ ; 
bf:focus ‘http://NLMCAMMS/SubjectAuth/S302’  ;
bf:label ‘Gynecology—history’  .  

’http://NLMCAMMS/SubjectAuth/S302’ a bf:Topic   ;
bf:authorityLink ‘http://id.nlm.nih.gov/mesh/D006176’ ; 
bf:label ‘Gynecology’  .  

’http://NLMCAMMS/Concept/S103’ a bf:Concept  ;
bf:authorityLink ‘http://id.nlm.nih.gov/mesh/D049672’ ; 
bf:focus ‘http://NLMCAMMS/SubjectAuth/S303’  ;
bf:label ‘History, 19th Century’  .

’http://NLMCAMMS/SubjectAuth/S303’ a bf:Topic ;
bf:authorityLink ‘http://id.nlm.nih.gov/mesh/D049672’ ; 
bf:label ‘History, 19th Century’  .

’http://NLMCAMMS/Concept/S104’ a bf:Concept  ; 
bf:authorityLink  ‘http://id.loc.gov/authorities/names/n79055263’ ;
bf:focus  ‘http://NLMCAMMS/NameAuth/A304’ ;
bf:label  ‘Virchow, Rudolph, 1821-1902’ .

’http://NLMCAMMS/NameAuth/A304’ a bf:Person  ; 
bf:authorityLink  ‘http://id.loc.gov/authorities/names/n79055263’ ;
bf:name  ‘Virchow, Rudolph, 1821-1902’ .

‘http://NLMCAMMS/Form/F1’ a bf:Form  ;
bf:authorityLink  http://id.nlm.nih.gov/mesh/D019478’  ;
bf:label  ‘Academic Dissertations’  .

‘http://NLMCAMMS/NameAuth/A103’ a bf:Organization  ;
bf:authorityLink  ‘http://viaf.org/viaf/160226261’  ;
bf:name ‘National-Zeitung’  .

‘http://NLMCAMMS/NameAuth/P101’ a bf:Place  ;
bf:authorityLink ‘http://id.loc.gov/authorities/names/n79062979’  ;
bf:label ‘Basel (Switzerland)’ .

‘http://NLMCAMMS/CountryCodes/C001’ a bf:Category  ;
bf:authorityLink   ‘http://id.loc.gov/vocabulary/countries/sz’ 
bf:label ‘Switzerland’  .
.
‘http://NLMCAMMS/Languages/001’ a bf:Category  
bf:authorityLink ‘http://id.loc.gov/vocabulary/iso639-1/en’  ;
bf:label  ‘English’  .

‘http://NLMCAMMS/MediaTypes/002’  a bf:Category ;
	bf:authorityLink  ‘http://id.loc.gov/vocabulary/mediaTypes/n’  ;
	bf:label  ‘unmediated’  .

‘http://NLMCAMMS/Format/002’ a bf:Category   ;
	bf:authorityLink ‘http://id.loc.gov/vocabulary/carriers/nc’   ;
	bf:label  ‘volume’  .

‘http://NLMCAMMS/ContentTypes/002’ a bf:Category   ;
	bf:authorityLink  ‘http://id.loc.gov/vocabulary/contentTypes/txt’  ;
	bf:label ‘text’  .


