Run FLINK on Ali cloud

Create docker image
```sh
cd $FLINK_DIST 

#build flink
mvn install -DskipTests

#go to flink docker image folder
cd flink-contrib/docker-k8s-native

#build docker image
./build.sh --from-local-dist --image-name flink-k8s

#upload to alicloud
#docker login
docker login --username=isunjin registry.cn-hangzhou.aliyuncs.com

#tag the flink image
docker tag flink-k8s registry.cn-hangzhou.aliyuncs.com/maxflink/flink:latest

#push
docker push registry.cn-hangzhou.aliyuncs.com/maxflink/flink
```

start a session

```
#Start cluster
./bin/kubernetes-session.sh start -i registry-vpc.us-west-1.aliyuncs.com/maxflink/flink-us:latest
```

run a job
```

./bin/flink run -k8s /Users/jin.s/git/flink-examples-batch_2.11-1.8-SNAPSHOT-TpchQuery3.jar 
  --lineitem /data/tpch/lineitem.tbl --customer /data/tpch/customer.tbl 
  --orders /data/tpch/orders.tbl --output /data/output/o1.txt
​  
```

stop a session

​```
./bin/kubernetes-session.sh stop
​```

debug script

#test k8s-dev docker image

`docker run -it --entrypoint /bin/bash flink-k8-dev`

#run 

#attach to JM container log of JM

`kubectl log -f $(kubectl get pod -l app=flink | grep flink-session | awk '{print $1}') `

#get JM container shell

`kubectl exec -it $(kubectl get pod -l app=flink | grep flink-session | awk '{print $1}') -- /bin/bash`