---
name: sage-x3-connector
description: Connect to a Sage X3 database (SQL Server) via ODBC and query it correctly. Use when the user mentions Sage X3, an X3 table (SINVOICE, GACCENTRYD, BPCUSTOMER, ITMMASTER, STOJOU...), ERP data extraction, or needs an ODBC connection to Sage X3 from Python, including from WSL.
---

# Sage X3 Connector

## When to use

- Opening a connection to a Sage X3 SQL Server database from Python
- Writing SQL against X3 tables (sales, accounting, customers, items, stock)
- Connecting from WSL2 to a SQL Server on the Windows network

## Quick start

Copy `sage_x3_connector.py` (repository root) into the project, then:

```python
from sage_x3_connector import get_sage_connection, get_connection_string

conn = get_sage_connection(readonly=True)
cur = conn.cursor()
cur.execute("SELECT COUNT(*) FROM <FOLDER>.SINVOICE")
print(cur.fetchone())
conn.close()

# Connection string only (pandas, ETL...)
cs = get_connection_string(readonly=True)
```

Always prefer `readonly=True` for reporting and analysis.

## Configuration

A `.env` file next to `sage_x3_connector.py`, or environment variables:

```env
# Required
SAGE_SERVER=<host>\<instance>
SAGE_DATABASE=<database>
SAGE_USER=<user>
SAGE_PASSWORD=<password>

# Optional
SAGE_PORT=<port>                 # explicit TCP port, skips SQL Browser (UDP 1434)
SAGE_GATEWAY=<windows_ip>        # WSL2 only, see below
SAGE_DRIVER={ODBC Driver 18 for SQL Server}   # default: ODBC Driver 17
```

| Scenario | Settings |
|----------|----------|
| Named instance | `SAGE_SERVER=<host>\<instance>` |
| Explicit port (recommended) | `SAGE_SERVER=<host>` + `SAGE_PORT=<port>` |
| WSL2 gateway | `SAGE_GATEWAY=<gateway_ip>` + `SAGE_PORT=<port>` |

### WSL2

WSL2 runs behind NAT. Forward the port on Windows (PowerShell as admin):

```powershell
netsh interface portproxy add v4tov4 listenport=<port> listenaddress=0.0.0.0 connectport=<port> connectaddress=<sage_server_ip>
```

Then set `SAGE_GATEWAY` to the Windows host IP seen from WSL (`ip route | grep default`).

## Sage X3 SQL conventions

- **Schema = X3 folder** (dossier): tables live in `<FOLDER>.<TABLE>`, e.g. `PROD.SINVOICE`. Ask the user for the folder name, never guess.
- **Column suffix `_0`, `_1`...**: every field is an array element. `_0` is the first (and usually only) value. Dimension-type fields use several indexes (e.g. `CCE_0`, `CCE_1`... for analytical sections).
- **Empty dates** are stored as `1753-01-01`, not `NULL`. Filter with `> '1753-01-01'`.
- **Empty strings** are stored as `''` (space-padded), not `NULL`.
- **Local menus** (status, type...) are stored as integers. The label lives in the X3 translation tables; map them in SQL with `CASE` when you know the values.
- **Accounting direction**: in `GACCENTRYD`, `SNS_0` = `1` debit, `-1` credit. Amounts (`AMTLED_0`, `AMTCUR_0`) are positive; signed amount = `SNS_0 * AMTLED_0`.
- Filter `GACCENTRYD` on one ledger (`LED_0`) to avoid counting the same entry once per ledger.

## Key tables

| Table | Content | Key columns |
|-------|---------|-------------|
| `SINVOICE` | Sales invoice headers | `NUM_0`, `SIVTYP_0` (invoice type), `STA_0`, `BPR_0`, `BPRNAM_0`, `ACCDAT_0`, `AMTNOT_0`, `AMTATI_0`, `CUR_0`, `FCY_0` |
| `SINVOICED` | Sales invoice lines | `NUM_0`, `ITMREF_0`, `QTYSTU_0`, `AMTNOTLIN_0`, `AMTTAXLIN_0`, `BASTAXLIN_0` |
| `SORDER` | Sales order headers | `SOHNUM_0`, `BPCORD_0`, `ORDDAT_0`, `SALFCY_0` |
| `SORDERQ` | Sales order lines (quantities) | `SOHNUM_0`, `SOPLIN_0`, `ITMREF_0`, `QTY_0` |
| `BPCUSTOMER` | Customers | `BPCNUM_0`, `BPCNAM_0` |
| `BPSUPPLIER` | Suppliers | `BPSNUM_0`, `BPSNAM_0` |
| `ITMMASTER` | Items | `ITMREF_0`, `ITMDES1_0`, `TCLCOD_0` (category) |
| `ITMMVT` | Stock per item and site | `ITMREF_0`, `STOFCY_0`, `PHYSTO_0` |
| `STOJOU` | Stock movements journal | `ITMREF_0`, `STOFCY_0`, `IPTDAT_0`, `QTYSTU_0`, `TRSTYP_0` |
| `GACCENTRY` | Journal entry headers | `TYP_0`, `NUM_0`, `ACCDAT_0`, `JOU_0`, `FCY_0` |
| `GACCENTRYD` | Journal entry lines | `TYP_0`, `NUM_0`, `LIN_0`, `LED_0`, `ACC_0`, `BPR_0`, `SNS_0`, `AMTLED_0`, `MTC_0` (matching code) |
| `GACCOUNT` | Chart of accounts | `COA_0` (chart code), `ACC_0`, `DES_0` — filter on `COA_0` when several charts exist, or joins duplicate rows |

Column names vary slightly between X3 versions and customizations: check with
`SELECT TOP 0 * FROM <FOLDER>.<TABLE>` before relying on a column.

## Example: balance by account

```sql
SELECT d.ACC_0,
       a.DES_0,
       SUM(CASE WHEN d.SNS_0 = 1  THEN d.AMTLED_0 ELSE 0 END) AS debit,
       SUM(CASE WHEN d.SNS_0 = -1 THEN d.AMTLED_0 ELSE 0 END) AS credit,
       SUM(d.SNS_0 * d.AMTLED_0)                              AS balance
FROM <FOLDER>.GACCENTRYD d
JOIN <FOLDER>.GACCENTRY  h ON h.TYP_0 = d.TYP_0 AND h.NUM_0 = d.NUM_0
LEFT JOIN <FOLDER>.GACCOUNT a ON a.ACC_0 = d.ACC_0
WHERE d.LED_0 = ?                -- one ledger only
  AND h.ACCDAT_0 BETWEEN ? AND ?
GROUP BY d.ACC_0, a.DES_0
ORDER BY d.ACC_0;
```

Always pass dates and codes as `?` parameters, never by string concatenation.

## Dependencies

```bash
pip install pyodbc python-dotenv
```

Plus the Microsoft ODBC Driver for SQL Server (17 or 18), see the repository README.
