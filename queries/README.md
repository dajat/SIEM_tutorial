# Sentinel KQL query

Run failed-logons.kql in the Log Analytics workspace connected to Microsoft Sentinel.

The query uses the SecurityEvent table and filters Windows Security Event ID 4625 over a 24-hour lookback. It projects the event timestamp, computer, account, source IP address, and event ID.

## Requirements and limitations

- Configure Azure Monitor Agent and a Data Collection Rule that collects the Windows Security events required by the lab.
- Confirm that SecurityEvent records are arriving before running the query.
- The query does not perform IP geolocation and does not create the historical map shown in the original screenshots.
- The original PowerShell enrichment script and MMA-based custom-table definition were not present in the repository.
- If a projected column is not available in your workspace schema, inspect the table schema and adjust the query before using it.
