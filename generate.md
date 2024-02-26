[github](https://github.com/WENOKN/graphgeneration)


1. Log onto graphdb machine
2. `cd graphgenerate` (at /data/graphgenerate )
3. `screen -S generate`
3. `python3 tab2rdf.py --source s3://s3.amazonaws.com/backup.udp-data-urmi/STATEFP=39 --outputdir /data/files/parquet`
4. `ˆÂˆD`
5. screen -ls
6. screen -R generate


## Notes
* had to sudo apt install pip3 
* gather requirements..txt (s3fs and boto3)
