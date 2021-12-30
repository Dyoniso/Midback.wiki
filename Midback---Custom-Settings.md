The default configuration env file:
```
SERVER_PORT=5000
HOSTNAME=127.0.0.1
MAX_FILES=20000
PAGE_SIZE=30
ADS_KEY=1753969
DATABASE_URL=postgres://postgres:X-ADMIN_PASSWORD@localhost:5432/midback
FILES_ACCESS_URL=/files
ADMIN_PASSWORD=X_ADMIN_PASSWORD
HOLIDAYS_RANGE=8
HOLIDAYS_CYCLE=true
GOAL_CYCLE=true
VIP_CYCLE=true
SAME_FILES=false
PASSPORT=true
PUBLIC_POST=true
```
Some env settings are customized in Midback like:
1. ```PUBLIC_POST``` Defines whether posting files will be public or restricted to admin