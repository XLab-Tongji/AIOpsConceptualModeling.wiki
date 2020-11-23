# EFK简介：
EFK是一套分布式FK是一套分布式日志服务解决方案,由各个组件构成。EFK分别是指:elasticsearch、filebeat、kibana。不过在真实的生产环境中,搭建日志服务可能还需要logstash来进行规制解析,使用kafka进行削峰填谷作为缓冲。
# 整体框架及各组件介绍：
## 整体框架图：
https://image-static.segmentfault.com/991/877/991877838-5c626f2e496bc_articlex
## 各组件简介：
### Elasticsearch
Elasticsearch是一个实时的、分布式的可扩展的搜索引擎，允许进行全文、结构化搜索，它通常用于索引和搜索大量日志数据，也可用于搜索许多不同类型的文档。
### Beats 
Beats是数据采集的得力工具。将 Beats 和您的容器一起置于服务器上，或者将 Beats 作为函数加以部署，然后便可在 Elastisearch 中集中处理数据。
如果需要更加强大的处理性能，Beats 还能将数据输送到 Logstash 进行转换和解析。
### logstash
logstash接收来自filebeat的日志流,进行规则解析,写入到es;
### Kibana 
Kibana 核心产品搭载了一批经典功能：柱状图、线状图、饼图、旭日图，等等。不仅如此，您还可以使用 Vega 语法来设计独属于您自己的可视化图形。所有这些都利用 Elasticsearch 的完整聚合功能。
***

> Elasticsearch 通常与 Kibana 一起部署，Kibana 是 Elasticsearch 的一个功能强大的数据可视化 Dashboard，Kibana 允许你通过 web 界面来浏览 Elasticsearch 日志数据。

# 日志收集&传输
## 使用logstash作为agent
在最初的elk方案中，使用logstash作为agent部署在各个client上进行日志的收集、解析直接写到es中。但是在要接入的服务非常多，日志量不断增大的场景中，这种方式会造成以下影响：
1. logstash非常占用内存，会对本机器上部署的线上服务产生影响
2. 直接写es会对es造成非常大的压力

filebeat使用go开发的，其轻量级特性非常适合作为agent部署在client上，可以起到日志收集的作用。
## 使用filebeat作为agent
# 日志规则解析
## logstash
logstash是一款强大的数据处理工具，它可以实现数据传输、数据处理、格式化输出，还有强大的插件功能，常用于日志的处理。在本文中，logstash的作用主要是接收从filebeats上收集的日志，进行相应的规则匹配，写入到相应的es索引中。
# 日志存储查询
## elasticsearch
elasticsearch是一个全文检索引擎，主要用于日志的结构化存储和查询。
## kibana
kibana用于进行日志的查询、报表显示，可以理解为es的一个可视化操作界面。
