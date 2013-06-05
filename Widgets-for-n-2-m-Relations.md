In this case we talk about a multi-to-multi relation. Each record of the table in question is related with zero to n records of another table (called _related table_ here). The relation is realised via a third table (called _relation table_ here) which normally contains only values of the priimary keys of the table in question and the related table.

## simple case
related table contains a primary field and one additional field (normally varchar)

relation table contains only two fields

![widget for a simple n-2-m relation](images/n2m_simple.png)

widget for a simple n-2-m relation
