```sql
DROP VIEW IF EXISTS geo_lines CASCADE;


DROP VIEW IF EXISTS geo_points CASCADE;


DROP VIEW IF EXISTS geo_polygons CASCADE;


DROP VIEW IF EXISTS all_geo CASCADE;


DROP VIEW IF EXISTS project_data CASCADE;


DROP VIEW IF EXISTS all_geo_with_projects CASCADE;


CREATE VIEW geo_lines AS
SELECT id AS feature_id,
       geometrystore_id,
       identifier AS collection_identifier,
       geometrystore_label,
       attributes,
       geom,
       label AS geom_label,
       GeometryType(geom) AS geom_type
FROM locations_linestringgeometry AS t1
LEFT OUTER JOIN
    (SELECT geometrystore_id,
            linestringgeometry_id,
            identifier,
            label AS geometrystore_label
     FROM locations_geometrystore_lines AS i1
     LEFT OUTER JOIN locations_geometrystore AS i2 ON i1.geometrystore_id = i2.id) AS t2 ON t1.id = t2.linestringgeometry_id;


CREATE VIEW geo_points AS
SELECT id AS feature_id,
       geometrystore_id,
       identifier AS collection_identifier,
       geometrystore_label,
       attributes,
       geom,
       label AS geom_label,
       GeometryType(geom) AS geom_type
FROM locations_pointgeometry AS t1
LEFT OUTER JOIN
    (SELECT geometrystore_id,
            pointgeometry_id,
            identifier,
            label AS geometrystore_label
     FROM locations_geometrystore_points AS i1
     LEFT OUTER JOIN locations_geometrystore AS i2 ON i1.geometrystore_id = i2.id) AS t2 ON t1.id = t2.pointgeometry_id;


CREATE VIEW geo_polygons AS
SELECT id AS feature_id,
       geometrystore_id,
       identifier AS collection_identifier,
       geometrystore_label,
       attributes,
       geom,
       label AS geom_label,
       GeometryType(geom) AS geom_type
FROM locations_polygongeometry AS t1
LEFT OUTER JOIN
    (SELECT geometrystore_id,
            polygongeometry_id,
            identifier,
            label AS geometrystore_label
     FROM locations_geometrystore_polygons AS i1
     LEFT OUTER JOIN locations_geometrystore AS i2 ON i1.geometrystore_id = i2.id) AS t2 ON t1.id = t2.polygongeometry_id;


CREATE VIEW all_geo AS
SELECT *
FROM
    (SELECT *
     FROM geo_lines
     UNION ALL SELECT *
     FROM geo_points
     UNION ALL SELECT *
     FROM geo_polygons) AS united;


CREATE VIEW project_data AS
SELECT t1.name AS project_name,
       identifier AS project_identifier,
       verified_path,
       t2.name AS infrastructure_type,
       geo_id AS geometrystore_id
FROM infrastructure_project AS t1
LEFT OUTER JOIN infrastructure_infrastructuretype AS t2 ON t1.infrastructure_type_id = t2.id;


CREATE VIEW all_geo_with_projects AS
SELECT t.feature_id,
       t.geometrystore_label AS gstore_lbl,
       t.collection_identifier AS gstore_id,
       t.geom_label,
       t.geom,
       t.geom_type,
       string_agg(DISTINCT p.project_identifier::text, '|') AS project_identifiers,
       string_agg(DISTINCT p.infrastructure_type::text, '|') AS infrastructure_type,
       bool_or(p.verified_path) AS verified_path
FROM all_geo AS t
LEFT OUTER JOIN project_data AS p ON t.geometrystore_id = p.geometrystore_id
GROUP BY t.feature_id,
         t.geometrystore_id,
         t.geometrystore_label,
         t.collection_identifier,
         t.attributes,
         t.geom,
         t.geom_label,
         t.geom_type;


CREATE VIEW all_geo_lines_with_projects AS
SELECT feature_id,
       gstore_lbl,
       gstore_id,
       geom_label,
       geom,
       project_identifiers,
       infrastructure_type,
       verified_path
FROM all_geo_with_projects
WHERE geom_type = 'LINESTRING';


CREATE VIEW all_geo_points_with_projects AS
SELECT feature_id,
       gstore_lbl,
       gstore_id,
       geom_label,
       geom,
       project_identifiers,
       infrastructure_type,
       verified_path
FROM all_geo_with_projects
WHERE geom_type = 'POINT';


CREATE VIEW all_geo_polygons_with_projects AS
SELECT feature_id,
       gstore_lbl,
       gstore_id,
       geom_label,
       geom,
       project_identifiers,
       infrastructure_type,
       verified_path
FROM all_geo_with_projects
WHERE geom_type = 'POLYGON';
```