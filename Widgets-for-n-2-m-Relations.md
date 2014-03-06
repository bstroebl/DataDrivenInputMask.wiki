In this case we talk about a multi-to-multi relation. Each record of the table in question is related with zero to n records of another table (called _related table_ here). The relation is realised via a third table (called _relation table_ here) which normally contains only values of the primary keys of the table in question and the related table.

This is the definition of a simple geometry table, loadable as layer into QGIS:
```sql
CREATE TABLE point
(
  gid integer NOT NULL,
  the_geom geometry,
  CONSTRAINT point_pkey PRIMARY KEY (gid ),
  CONSTRAINT enforce_dims_the_geom CHECK (st_ndims(the_geom) = 2),
  CONSTRAINT enforce_geotype_the_geom CHECK (geometrytype(the_geom) = 'POINT'::text OR the_geom IS NULL),
  CONSTRAINT enforce_srid_the_geom CHECK (st_srid(the_geom) = my_srid);
```

## Simple Case
The related table contains a primary field and one additional field (normally varchar), the relation table contains only two fields. 

```sql
-- definition of related table
CREATE TABLE "lookupTable"`
(
  id integer NOT NULL,
  value character varying(45) NOT NULL,
  CONSTRAINT "lookupTable_pkey" PRIMARY KEY (id )
);

-- definition of relation table
CREATE TABLE "point_has_multiLookup"
(
  point_gid integer NOT NULL,
  "multiLookup_id" integer NOT NULL,
  CONSTRAINT "point_has_multiLookup_pkey" PRIMARY KEY (point_gid , "multiLookup_id" ),
  CONSTRAINT "fk_point_has_multiLookup1" FOREIGN KEY (point_gid)
      REFERENCES point (gid) MATCH SIMPLE
      ON UPDATE CASCADE ON DELETE CASCADE,
  CONSTRAINT "fk_point_has_multiLookup2" FOREIGN KEY ("multiLookup_id")
      REFERENCES "multiLookup" (id) MATCH SIMPLE
      ON UPDATE CASCADE ON DELETE NO ACTION
);
```

This relation is presented as a Ddn2mListWidget. The records of the related table are sorted alphabetically, any already chosen records are moved to the top when opening the mask.

![widget for a simple n-2-m relation](images/n2m_simple.png)
widget for a simple n-2-m relation

## Advanced Case
The related table contains more than two fields, the relation table contains only two fields. 

```sql
-- definition of related table
CREATE TABLE "complexLookup"
(
  id integer NOT NULL,
  value1 character varying(45) NOT NULL,
  value2 character varying(45),
  value3 character varying(45),
  CONSTRAINT "complexLookup_pkey" PRIMARY KEY (id )
);

-- definition of relation table
CREATE TABLE "point_has_complexLookup"
(
  point_gid integer NOT NULL,
  "complexLookup_id" integer NOT NULL,
  CONSTRAINT "point_has_complexLookup_pkey" PRIMARY KEY (point_gid , "complexLookup_id" ),
  CONSTRAINT "fk_point_has_complexLookup1" FOREIGN KEY (point_gid)
      REFERENCES point (gid) MATCH SIMPLE
      ON UPDATE CASCADE ON DELETE CASCADE,
  CONSTRAINT "fk_point_has_complexLookup2" FOREIGN KEY ("complexLookup_id")
      REFERENCES "complexLookup" (id) MATCH SIMPLE
      ON UPDATE CASCADE ON DELETE NO ACTION
);
```

All fields of the related table are shown in a tree structure, the first field identifying the dataset. The records of the related table are sorted alphabetically, any already chosen records are moved to the top when opening the mask.

![widget for an advanced n-2-m relation](images/n2m_complex.png)
widget for an advanced n-2-m relation

## Relation Table with more than two Fields
Now, lets assume the relation table has not only the two primary key fields but additional fields. 

```sql
-- definition of the relation table
CREATE TABLE "point_has_multiLookup_with_additional_field"
(
  point_gid integer NOT NULL,
  "multiLookup_id" integer NOT NULL,
  "dateField" date NOT NULL,
  CONSTRAINT "point_has_multiLookup_with_additional_field_pkey" PRIMARY KEY (point_gid , "multiLookup_id" ),
  CONSTRAINT "fk_point_has_multiLookup_waf1" FOREIGN KEY (point_gid)
      REFERENCES point (gid) MATCH SIMPLE
      ON UPDATE CASCADE ON DELETE CASCADE,
  CONSTRAINT "fk_point_has_multiLookup_waf2" FOREIGN KEY ("multiLookup_id")
      REFERENCES "multiLookup" (id) MATCH SIMPLE
      ON UPDATE CASCADE ON DELETE NO ACTION
);
-- related table is multiLookup
```

In this case the relation table is displayed in a table widget in which the related table's record is identifyied by the first field. The user can _Add_ and _Remove_ entries, a double click opens the data-driven input mask for the relation table.

![widget for a multi-field n-2-m relation](images/n2m_multi.png)
widget for a multi-field n-2-m relation
