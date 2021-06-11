<table>  <caption>Pack 12 version 1, BR-MG-BeloHorizonte</caption>
 <tr>
   <td><b>geoaddress_full</b><br/>(endereços)</td>
   <td><b>Quantity</b>: 735894 points &nbsp;&nbsp;&nbsp;   bbox_km2: 512 &nbsp;&nbsp;&nbsp;
<br/><b>Qt. Geohash distribution</b>: <code>7h</code>: 35%, <code>7h2</code>: 21%, <code>7h2w</code>: 17%, <code>7h2wq</code>: 4%, <code>7h2x</code>: 8%, <code>7h2y</code>: 9%, <code>7h2z</code>: 7%. 
      <br/><b>Pack</b> file: <code>1ce29a555565be5f540ab0c6f93ac55797c368293e0a6bfb479a645a5a23f542.zip</code>
      <br/>Sub-file: <b>csv</b> with MD5 <code>cb32c832d8cf9e25a759d75558e744b3</code> (167248640 bytes modifyed in 2020-03-17)
   </td>
</tr>
  <tr>
    <td><b>via_full</b><br/>(logradouros)</td>
    <td>
      Quantity: 16249 segments &nbsp;&nbsp;&nbsp;   bbox_km2: 563 &nbsp;&nbsp;&nbsp; size: 4907 km
      <br>Qt. Geohash distribution: <code>7h</code>: 30%, <code>7h2</code>: 25%, <code>7h2w</code>: 14%, <code>7h2wy</code>: 3%, <code>7h2x</code>: 8%, <code>7h2y</code>: 5%, <code>7h2yb</code>: 4%, <code>7h2z</code>: 10%.
      <br/>Pack file: <code>7d7d0661683a8eebd95d544c47dd0e254fc75e3d916fe9900a3bd9fb7b2cc378.zip</code>
      <br/>Sub-file: <b>shp</b> with MD5 <code>cb32c832d8cf9e25a759d75558e744b3</code> (3296072 bytes modifyed in 2021-01-04)
    </td>
  </tr>
</table>

<table>  <caption>Pack 58 version 1, BR-SP-RibeiraoPreto</caption>
<tr>                                                                                                                                                                  
<td><b>via_full</b><br/>(endereços)</td>                                                                                                                     
<td><b>Quantity</b>: 32119 segments &nbsp;&nbsp;&nbsp; bbox_km2: 765 &nbsp;&nbsp;&nbsp;                
<br/><b>Qt. Geohash distribution</b>: <code>6u</code>: 23%, <code>6uj</code>: 11%, <code>6ujz</code>: 19%, <code>6ujzp</code>: 3%, <code>6un</code>: 12%, <code>6
unp</code>: 25%, <code>6unp3</code>: 3%, <code>6unp9</code>: 3%.
<br/><b>Pack</b> file: <code>6cd0d4b475e61b8cbd078787ea8b38ebdd051a1def026ca476d4a83d40354738.zip</code>                                                                         
<br/>Sub-file: <b>shp</b> with MD5 <code>d841935620ec6575d89203e727c520c0</code> (6956252 bytes modifyed in 2020-09-10)
</td>
</tr>                                                                                                                                                                 
<tr>                                                                                                                                                                  
<td><b>parcel_ext</b><br/>(endereços)</td>
<td><b>Quantity</b>: 227146 polygons &nbsp;&nbsp;&nbsp; bbox_km2: 520 &nbsp;&nbsp;&nbsp;
<br/><b>Qt. Geohash distribution</b>: <code>6uj</code>: 7%, <code>6ujzr</code>: 12%, <code>6ujzx</code>: 18%, <code>6ujzz</code>: 10%, <code>6un</code>: 40%, <co
de>6unp8</code>: 13%, <code>6uq</code>: 0%.
<br/><b>Pack</b> file: <code>6cd0d4b475e61b8cbd078787ea8b38ebdd051a1def026ca476d4a83d40354738.zip</code>
<br/>Sub-file: <b>shp</b> with MD5 <code>b8b91da44d8b60eaf61e412c5bd19c56</code> (43519580 bytes modifyed in 2020-09-10)
</td>
</tr>                  
  <tr>                                                                                                                                                                  
    <td><b>block_full</b><br/>(endereços)</td>
    <td><b>Quantity</b>: 10921 polygons &nbsp;&nbsp;&nbsp; bbox_km2: 527 &nbsp;&nbsp;&nbsp;
     <br/><b>Qt. Geohash distribution</b>: <code>6uj</code>: 27%, <code>6ujzx</code>: 14%, <code>6un</code>: 21%, <code>6unp</code>: 12%, <code>6unp2</code>: 12%, <code>6unp8</code>: 13%, <code>6uq</code>: 0%.                  
       <br/><b>Pack</b> file: <code>6cd0d4b475e61b8cbd078787ea8b38ebdd051a1def026ca476d4a83d40354738.zip</code>                                                         
       <br/>Sub-file: <b>shp</b> with MD5 <code>265d55a2b44626d5ea4fbe98ee03ea88</code> (14911076 bytes modifyed in 2020-09-10)                                         
    </td>                                                                                                                                                               
  </tr>                                                                                                                                                                 
</table>

```sql
SELECT  format(
$$
pck_fileref_sha256: %s
feature type: %s
file_type: %s
hash_md5: %s
file: %s
  size: %s
  modification date: %s
Itens summary: 
  quantity: %s %s
  bbox_km2: %s
Geohash distribution: %s
$$,
pck_fileref_sha256,
(ingest.layer_file_geomtype(file_id))[2],
file_type, 
hash_md5,
file_meta->>'file',
file_meta->>'size',
substr(file_meta->>'modification',1,10),
feature_asis_summary->>'n',
feature_asis_summary->>'n_unit',
feature_asis_summary->>'bbox_km2',
geohash_distribution_format(feature_asis_summary->'distribution')
)
FROM ingest.layer_file where round(pck_id)=12
;

---
-- SELECT volat_file_write( '/tmp/pg_io/pk'||floor(pck_id)::text||'readme_table.txt', ingest.package_layers_summary(pck_id)::text ) FROM (select distinct pck_id from ingest.layer_file) t;

||floor(pck_id)::text||'readme_table.txt', ingest.package_layers_summary(pck_id)::text ) FROM (select distinct pck_id from ingest.layer_file) t;

WITH 
 prefixes AS ( SELECT * FROM unnest(ingest.layer_file_distribution_prefixes(4)) t1(ghs_prefix) )
 , finfo AS (
  SELECT (ingest.layer_file_geomtype(file_id))[2] as ftname, pck_fileref_sha256, file_type, hash_md5 
  FROM ingest.layer_file WHERE file_id=4
 )
SELECT ftname, ghs_prefix, volat_file_write( 
   '/tmp/pg_io/pk27out/'|| ftname ||'_'|| ghs_prefix ||'.geojson',
   jsonb_build_object(
     'type','FeatureCollection',
     'properties',to_jsonb(finfo),
     'features',geojson_asis
   )::text
 ) as file_write
FROM (
  SELECT ghs_prefix,
         jsonb_agg(  ST_AsGeoJSONb(geom, 6, 0, null, properties - 'setor' - 'datemodified')   ) AS geojson_asis
  FROM ingest.vw02simple_feature_asis, prefixes
  WHERE file_id=4 AND ST_GeoHash(geom,6) LIKE ghs_prefix||'%'
  GROUP BY ghs_prefix
) t, finfo
;

       4 |   58.1 | 6cd0d4b475e61b8cbd078787ea8b38ebdd051a1def026ca476d4a83d40354738.zip |   31 | shp       |         2 | d841935620ec6575d89203e727c520c0 | {"file": "/tmp/sandbox/_pk58_1/lograd.shp", "size": 6956252, "isdir": false, "access": "2021-06-08T04:07:56+00:00", "change": "2021-06-08T04:07:50+00:00", "creation": null, "modification": "2020-09-10T18:16:21+00:00"}   | {"n": 32119, "size": 3256, "n_unit": "segments", "bbox_km2": 765, "size_unit": "km", "distribution": {"6u": 7478, "6uj": 3582, "6un": 3889, "6ujz": 5963, "6unp": 7969, "6ujzp": 1104, "6unp3": 1112, "6unp9": 1022}}

```