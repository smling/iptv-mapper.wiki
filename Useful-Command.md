This session list useful command for developing and troubleshooting application.

Reset schema
```bash
# DANGER: Recreate schemas with default settings.
flyway -url=jdbc:postgresql://localhost:5432/iptv-mapper \
  -user=iptv-mapper \ 
  -password=change-me \ 
  -schemas=public \ 
  -cleanDisabled=false \
  -locations=filesystem:scripts/sql/initial \
  clean migrate
```