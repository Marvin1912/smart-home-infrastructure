# Datenbank-Backup

`backup.sh` erstellt einen verschluesselten `pg_dump` der Datenbank `costs` (Hybrid RSA+AES, als Zip). Im Cluster laeuft das Script als CronJob `applications-db-backup` (Konfiguration: `k8s/charts/applications/values.yaml`, Abschnitt `cronjobs.dbBackup`). Wiederherstellung mit `restore.sh`.

## Ausgenommene Tabellendaten

Die **Daten** des Schemas `dictionary` (kaikki.org-Woerterbuch, ca. 0,2-1 GB) werden nicht gesichert. Die Tabellenstruktur bleibt im Dump, nur die Zeilen fehlen. Das Schema `vocabulary` (inkl. DeepL-Uebersetzungscache) wird weiterhin vollstaendig gesichert.

Konfiguration ueber die Umgebungsvariable `EXCLUDE_TABLE_DATA` (Helm: `cronjobs.dbBackup.env.excludeTableData`):

| Wert | Wirkung |
|------|---------|
| `dictionary.*` (Default) | Daten des Schemas `dictionary` ausnehmen |
| `dictionary.*,other.big_table` | Mehrere Muster, kommagetrennt (je ein `--exclude-table-data`) |
| leer (`""`) | Nichts ausnehmen, voller Dump |

**Nach einem Restore** sind die Tabellen in `dictionary` leer. Der kaikki-Import (Marvin1912/backend#292) muss erneut laufen.
