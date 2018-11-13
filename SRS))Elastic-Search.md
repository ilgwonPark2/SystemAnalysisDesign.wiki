# Elastic Search
about Elastic Search setting
# Environment Setting
1. Install Elastic Search
2. Connect with hadoop
3. Connect with Kibana

## 1. Install Elastic Search
### previous required
>install java (version "1.8.0_45"/ JDK 8 (or above) )
> java -version
### link
>https://www.elastic.co/kr/downloads/elasticsearch

>https://github.com/elasticsearch/elasticsearch (Github)
### process
>1) install elasticsearch

``wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.4.3.tar.gz``

``wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.4.3.tar.gz.sha512``

``shasum -a 512 -c elasticsearch-6.4.3.tar.gz.sha512 ``

``tar xvf elasticsearch-6.4.3.tar.gz``

``cd elasticsearch-6.4.3/ ``
>2) run elasticsearch
1. start service

``sudo -i service elasticsearch start``

``sudo -i service elasticsearch stop``

2. run/access elasticsearch

``bin/elasticsearch``

``curl -XGET http://localhost:9200/``
### issue
>Download Linux ver for Cent OS

## 2. Connect with hadoop
### link
>https://www.elastic.co/kr/downloads/hadoop
### reference
>http://jason-heo.github.io/elasticsearch/2016/06/28/elasticsearch-with-spark.html

>http://modoleesi.blogspot.com/2017/10/hadoop-elastic-search.html
## 3. Connect with Kibana
default