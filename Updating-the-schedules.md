```bash
# Op otp.nl
# export_rid.sql is https://raw.github.com/StichtingOpenGeo/openebs2/master/kv1/scripts/export_rid.sql
psql -d ridprod < export_rid.sql
NOW=`date +"%Y%m%d"`
ssh joel@openebs.nl "cd /tmp && rm rid && mkdir rid-`$NOW`; ln -s rid rid-`$NOW`"
scp /tmp/openebs*.csv joel@openebs.nl:/tmp/rid-$NOW/

# Op openebs.nl
# Accept
sudo su - ebs2acc 
workon ebs2acc 
./manage.py import_rid /tmp/rid
psql ebs2acc -p 5433 < kv1/scripts/import_rid.sql 

# Productie
sudo su - openebs2
workon openebs2
psql -d openebs2 -p 5433 < kv1/scripts/import_rid.sql 
```