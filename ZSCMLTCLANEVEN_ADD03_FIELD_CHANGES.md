# ADD03 Field — ZSCMLTCLANEVEN

**Table:** `ZSCMLTCLANEVEN`  
**System:** RD2 (verified via SAP MCP)  
**Date:** 15-Jun-2026

## Summary

Add new field **ADD03** to table `ZSCMLTCLANEVEN` using data element `VTTK_ADD03`.

## RD2 verification (MCP)

| Check | Result |
|-------|--------|
| RD2 connection | Active (`DEVECCRD2.ril.com:8000`) |
| Table `ZSCMLTCLANEVEN` | Exists — *Belt wise carrier rate rectification* |
| Field `ADD03` | **Not present** (confirmed via `DD03L` and table source) |
| Data element `VTTK_ADD03` | **Exists** — CHAR(10), Decimals 0 |

### Current table fields (RD2)

| Field | Data Element |
|-------|--------------|
| MANDT, BELT, MFRGR, CARRIER, COUNTER | Keys |
| DATE_FROM, DATE_TO | Date validity |
| APPLEVEL, STATUS | Approval / status |
| CREATED_BY, CREATED_ON, CREATED_TM | Audit |
| CHANGED_BY, CHANGED_ON, CHANGED_TM | Audit |

---

## Field to add

| Attribute | Value |
|-----------|-------|
| **Table** | `ZSCMLTCLANEVEN` |
| **Field** | `ADD03` |
| **Data Element** | `VTTK_ADD03` |
| **Data Type** | CHAR |
| **Length** | 10 |
| **Decimals** | 0 |

---

## CH-ADD01 — `ZSCMLTCLANEVEN` (SE11)

### Current structure (RD2)

```abap
@AbapCatalog.table type: #TRANSPARENT
define table zscmltclaneven {
  key mandt     : MANDT;
  key belt      : ZBELT_DE;
  key mfrgr     : MFRGR;
  key carrier   : ZSCM_CARRIER;
  key counter   : ZCOUNTER;
      date_from : ZDATE_FROM;
      date_to   : ZDATE_TO;
      applevel  : ZSCM_LEVEL;
      status    : ZSCM_STATUS;
      created_by: ERNAM;
      created_on: ERDAT;
      created_tm: ERZET;
      changed_by: AS4USER;
      changed_on: AS4DATE;
      changed_tm: AS4TIME;
}
```

### Proposed structure after change

```abap
@AbapCatalog.table type: #TRANSPARENT
define table zscmltclaneven {
  key mandt     : MANDT;
  key belt      : ZBELT_DE;
  key mfrgr     : MFRGR;
  key carrier   : ZSCM_CARRIER;
  key counter   : ZCOUNTER;
      date_from : ZDATE_FROM;
      date_to   : ZDATE_TO;
      applevel  : ZSCM_LEVEL;
      status    : ZSCM_STATUS;
      created_by: ERNAM;
      created_on: ERDAT;
      created_tm: ERZET;
      changed_by: AS4USER;
      changed_on: AS4DATE;
      changed_tm: AS4TIME;
      add03     : VTTK_ADD03;
}
```

---

## SE11 steps (RD2)

1. **SE11** → enter `ZSCMLTCLANEVEN` → **Display** → **Change**
2. **Fields** tab → **New Entries**
3. Enter:
   - **Field:** `ADD03`
   - **Data element:** `VTTK_ADD03`
4. **Save** → **Check** → **Activate**
5. Assign to transport and release as per your process

---

## MCP limitation

The RD2 MCP connection is **read-only** for dictionary changes (`execute_sql_query` allows SELECT only; write FMs are blocked). The field must be activated manually in **SE11**.

---

## Test plan

1. Confirm `ADD03` is active on `ZSCMLTCLANEVEN` in SE11.
2. SE11 → Display `ZSCMLTCLANEVEN` → verify field `ADD03` with data element `VTTK_ADD03` (CHAR 10).
3. SE16 → `ZSCMLTCLANEVEN` → confirm new column is available in the database table.
