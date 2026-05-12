### Background

The tables used to power OPH are stored in a PostgreSQL database on the server. Slightly different naming/formatting conventions are used for these tables when compared to their counterparts stored in BigQuery.

To facilitate testing of measure definitions within BigQuery I've roughly replicated the format of a number of the dmd tables used within OPH - these are stored within `scmd_dmd_views`.

### How to use

To use these you can copy the measure SQL into BigQuery then just add `scmd_dmd_views.` before all table names (remember to do this in for any joined tables too). So `viewer_vmp` becomes `scmd_dmd_views.viewer_vmp` in BigQuery etc.


### Example
As an example [this measure](https://github.com/bennettoxford/openprescribing-hospitals/blob/1f9ee82d779101c7d539db35d71a3134095ebc55/viewer/measures/dapagliflozin/vmps.sql) becomes:

```
SELECT DISTINCT
    vmp.id as vmp_id,
    CASE 
        WHEN vtm.vtm != '775447002' -- dapagliflozin
        THEN 'numerator'
        ELSE 'denominator'
    END as vmp_type
FROM scmd_dmd_views.viewer_vmp vmp
INNER JOIN scmd_dmd_views.viewer_vtm vtm ON vtm.id = vmp.vtm_id
WHERE 
    vtm.vtm IN (
        '775447002', -- dapagliflozin
        '775752008', -- empagliflozin
        '775025005', -- canagliflozin
        '775821002' -- ertugliflozin
    )
```

### Exploring other fields
Within BigQuery additional fields can be added into the SELECT DISTINCT part to help understand the returned results e.g. returning `vmp.nm`, `ofr.name` etc. will help clarify why certain results match the SQL statement as written.
