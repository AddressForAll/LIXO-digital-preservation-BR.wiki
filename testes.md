<table>  <caption>Pack 12 version 1, BR-MG-BeloHorizonte</caption>
  <tr>
    <th>Layer type</th>
    <th>Pack information</th>
  </tr>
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
```