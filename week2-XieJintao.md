# RDF文档网址
## RDF总览
https://www.w3.org/RDF/
## W3C标准文档全集
https://www.w3.org/TR/

## 重点文档列举
## RDF入门
https://www.w3.org/TR/rdf11-concepts/
## RDF的XML语法
https://www.w3.org/TR/2014/REC-rdf-syntax-grammar-20140225/
## RDF的概念及抽象语法
https://www.w3.org/TR/2014/REC-rdf11-concepts-20140225/

# RDF工具
## RDF查询语言sparql文档
https://www.w3.org/TR/rdf-sparql-query/
## Jena
### Jena（RDF API）官方网站
https://jena.apache.org/
### Jena 文档
https://jena.apache.org/tutorials/rdf_api.html#ch-Writing-RDF
## rdflib
### rdflib文档
https://rdflib.readthedocs.io/en/stable/

## 工具对比
* python版本的rdflib包 更简洁，语法简单，更容易理解
* rdflib 的官方文档更加简洁，符合新手的认知能力，建议初学者使用python来进行最好！
* Jena 文档首先需要吐槽，很不友好。
* Jena的持久化做的比较好，在查询方式，序列化方式等方面做的更加专业。
* Jena 提供了持久化的事务能力。
* Jena提供了远程调用方案，可以解决数据共享问题。我们可以开放一个a SPARQL end-point 让其他人通过http连连接，就像DBpedia提供的查询接口一样。
* 总体来说，jena更专业一点，rdflib对新用户更友好，功能也够用。

https://blog.csdn.net/i_iphone/article/details/78230035
