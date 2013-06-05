In this case we talk about a multi-to-multi relation. Each record of the table in question is related with zero to n records of another table (called _related table_ here). The relation is realised via a third table (called _relation table_ here) which normally contains only values of the priimary keys of the table in question and the related table.

## Simple Case
The related table contains a primary field and one additional field (normally varchar), the relation table contains only two fields. The records of the related table are sorted alphabetically, any already chosen records are moved to the top when opening the mask.

![widget for a simple n-2-m relation](images/n2m_simple.png)
widget for a simple n-2-m relation

## Advanced Case
The related table contains more than two fields, the relation table contains only two fields. All fields of the related table are shown in a tree structure, the first field identifying the dataset. The records of the related table are sorted alphabetically, any already chosen records are moved to the top when opening the mask.

![widget for an advanced n-2-m relation](images/n2m_complex.png)
widget for an advanced n-2-m relation

## Relation Table with more than two Fields
A table widget is used for the relation table, the related table's record is identifyied by the first field. The user can _Add_ and _Remove_ entries, a double click opens the data-driven input mask for the relation table.

![widget for a multi-field n-2-m relation](images/n2m_multi.png)
widget for a multi-field n-2-m relation
