# generating rdf for upload
[github](https://github.com/WENOKN/graphgeneration)

## env varibales to configure

## steps
1. Log onto graphdb machine
2. `cd graphgenerate` (at /data/graphgenerate )
3. `screen -S generate`
3. `python3 tab2rdf.py --source s3://s3.amazonaws.com/backup.udp-data-urmi/STATEFP=39 --outputdir /data/files/parquet`
4. `ˆÂˆD`
5. screen -ls
6. screen -R generate
7. when done, push to s3
8. push to frink

## Notes
* had to sudo apt install pip3 
* gather requirements..txt (s3fs and boto3)
