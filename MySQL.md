## Dumping a remote MySQL table to CSV

```
query="select * from table where id > 0 and id <= 10000000 "
mysql -N -B -hsample-db.us-east-1.rds.amazonaws.com -ureadonly -pREDACTED dbname -e "$query" > records-0.tsv

query="select * from engagements where id > 10000000 and id <= 20000000 "
echo $query
mysql -N -B -hsample-db.us-east-1.rds.amazonaws.com -ureadonly -pREDACTED dbname -e "$query" > records-1.tsv

query="select * from engagements where id > 20000000"
echo $query
mysql -N -B -hsample-db.us-east-1.rds.amazonaws.com -ureadonly -pREDACTED dbname -e "$query" > records-2.tsv

for i in 0 1 2; do
  echo Transforming records-$i
  cat records-$i.tsv | tr '"' "'" | sed 's/\t/"|"/g;s/^/"/;s/$/"/;s/\n//g;s/"NULL"/NULL/g' > records-$i.csv
done
```