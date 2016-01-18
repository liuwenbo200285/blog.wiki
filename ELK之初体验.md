# ELK之初体验
   * 由于所在部门在线上跑的服务越来越多，每个服务的owner都需要知道服务线上的情况以及根据异常日志定位问题，所以需要一个好的日志平台来管理这些日志以及分析日志，之前用的是大数据部门的ELK，体验不太好，但是经过初步分析感觉ELK的大部分功能都能解决我们的问题，而且还能快速上手，所以决定自己搭一个新的ELK。
 * **ELK=Elasticsearch(日志存储层)+Logstash(日志收集层)+Kibana(日志展现层)**
  
### Elasticsearch：   
 * 1、下载安装Elasticsearch，从https://www.elastic.co/downloads/elasticsearch下载Elasticsearch的RPM包，直接安装。
 * 2、修改配置。
   * 修改集群名称：cluster.name: es_yg
   * 修改节点名称：node.name: "client_32"
   * 修改节点用途配置：node.master: false  node.data: false
   * 数据存放目录：path.data: /data/esdata
   * 日志存放目录：path.logs: /data/logs/es
   * 主从节点广播方式：
        discovery.zen.ping.multicast.enabled: false
   * 主节点候选节点：
        discovery.zen.ping.unicast.hosts: ["10.100.4.128:9300", "10.100.4.129:9300"]
 * 3、修改JVM最大内存，由于Elasticsearch会对所有字段进行索引，而且数据量比较大，而且还要对文档进行查询，所以为了增加吞吐量，需要尽量增大内存，官方推荐为物理内存的一半，而且不要超过30G。
 * 4、启动Elasticsearch，在浏览器中打开http://127.0.0.1:9200/，查看Elasticsearch服务状态是否为200，如果为200说明启动成功。
 
### Logstash：
* 1、下载安装Logstash：(https://www.elastic.co/downloads/logstash)
* 2、配置Logstash：
    * Logstash配置主要分三个部分，input、filter、output。
    * 例如我要将打到rsyslog的日志通过json格式化后输入到Elasticsearch
 ```java
 input {
      udp {
          port => "5140"   #syslog端口号
          queue_size => "5000"
          buffer_size => "20000"
          type => "syslog"
       }
   }
   filter {
        if [type] == "syslog" {
           grok {
              match => { "message" => "%{SYSLOGCUSTOM}" }
           }
          date {
             locale => "en_US"
             timezone => "Asia/Shanghai"
             match => [ "apptime", "YYYYMMddHHmmss" ]
          }
          json {
             source => "appmsg"
          }
      }
  }
  output {
      elasticsearch {
        hosts =>  ["127.0.0.1:9200","127.0.0.1:9201"]#ES可写入数据地址
        document_type => "%{appname}"
        index => "indexname-%{+YYYY.MM.dd}"
        flush_size => 50000
        workers => 2
      }
  }
```
  
 * 从kafka拉取数据到ES
  ```java
  input{
     kafka {
      zk_connect => "127.0.0.1:2181,127.0.0.1:2181"
      group_id => "groupid"
      topic_id => "topic_name"
      consumer_threads => 4
      consumer_restart_on_error => true
      consumer_restart_sleep_ms => 100
      decorate_events => true
      type => "kafka"
      codec => "plain"
    }
  }
```
  
 
### Kibana:
  ##之前旧的kibana是一个纯html+js包，所以要自己配置web服务器，新的kibana4已经打包好了一套web环境，配置好Elasticsearch的地址后，直接启动就可以使用了。
 * 修改配置：
     
```java
     elasticsearch.url: "http://localhost:9200"    //ES服务器地址
     kibana.index: ".kibana"   //kibana保存数据到ES时索引的名称
```
  启动后直接到settings里面设置好索引，就可以开始看数据，做图表了。
  ![](https://github.com/liuwenbo200285/blog/blob/master/src/main/resources/img/elk-init.jpg?raw=true)