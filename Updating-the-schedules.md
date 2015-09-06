```bash
# Op otp.nl
# export_rid.sql is https://raw.github.com/StichtingOpenGeo/openebs2/master/kv1/scripts/export_rid.sql
psql -d ridprod < export_rid.sql
scp opentripplanner.nl:/tmp/openebs*.csv joel@openebs.nl:/tmp/rid/

# Op openebs.nl
# Productie
sudo su - openebs2
workon openebs2
./manage.py import_rid /tmp/rid
psql openebs2 < kv1/scripts/import_rid.sql 
```