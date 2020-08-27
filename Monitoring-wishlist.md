- RUM (real user monitoring)

- Repository versies op productie (Amsterdam/signals-frontend, Amsterdam/signalen)

Docker servers
- Disk space
- Netwerk connectie (dropped packets, link status, DNS resolving, etc.
- Disk IO

In de Docker container:
- Disk space
- Disk IO?
- Ping naar buiten
- Netwerk connectie (dropped packets, link status, DNS resolving, etc.
- Systeem load
- Versie van applicatie?
- Nieuwe Sentry errors?
- Load

Database niveau:
- PostGresQl, slow queries, actieve processen, query count, lock threshold, replicatie, etc. (in andere woorden alles wat een goede DB check te bieden heeft)

Extern
- Is de applicatie bereikbaar van buitenaf
- Laadtijd van specifieke pagina
- SSL certificaten
- Grip login check

Frontend
- Backend check

Backend
- Externe API's bereikbaarheid
- Duur van een call naar een externe API