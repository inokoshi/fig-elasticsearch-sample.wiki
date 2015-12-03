Ref.

- https://www.elastic.co/guide/en/elasticsearch/guide/current/reindex.html
- https://github.com/codelibs/elasticsearch-reindexing

Operation

```sh
# install reindexing plugin
## add following lines to https://github.com/inokoshi/fig-elasticsearch-sample/blob/feature/docker-compose/Dockerfile#L13
RUN \
  /elasticsearch/bin/plugin -install org.codelibs/elasticsearch-reindexing/1.7.0 --timeout 0

# start elasticsearch and kibana containers
$ docker-compose up -d

# create template
$ curl -XPUT 'http://<DOCKER_HOST>:9200/_template/sample_service-default' -d '
{
    "template": "sample_service-*",
    "settings" : {
      "analysis" : {
            "char_filter" : {
                "my_mapping" : {
                    "type":"pattern_replace",
                    "pattern":"cn",
                    "replacement":"testbefore"
                }
            },
            "analyzer" : {
                "custom_with_char_filter" : {
                    "tokenizer" : "keyword",
                    "char_filter" : ["my_mapping"]
                }
            }
        }
    },
    "mappings" : {
        "_default_" : {
            "_all" : { "enabled" : false },
            "properties": {
              "@service": {
                "type": "string"
              },
              "@timestamp": {
                "type": "date",
                "format": "dateOptionalTime"
              },
              "location": {
                "type": "double"
              },
              "message": {
                "type": "string"
              },
              "user_age": {
                "type": "long"
              },
              "user_country": {
                "analyzer": "custom_with_char_filter",
                "type": "string"
              },
              "user_name": {
                "type": "string"
              },
              "user_sex": {
                "type": "string"
              }
            }
        }
    }
}'

# input data and create index
$ make bulk

# visualize index "sample_service-*" on kibana
## you can see that "cn" replaced "testbefore" in user_contry field.

# modify template
$ curl -XPUT 'http://<DOCKER_HOST>:9200/_template/sample_service-default' -d '
{
    "template": "sample_service-*",
    "settings" : {
      "analysis" : {
            "char_filter" : {
                "my_mapping" : {
                    "type":"pattern_replace",
                    "pattern":"us",
                    "replacement":"testafter"
                }
            },
            "analyzer" : {
                "custom_with_char_filter" : {
                    "tokenizer" : "keyword",
                    "char_filter" : ["my_mapping"]
                }
            }
        }
    },
    "mappings" : {
        "_default_" : {
            "_all" : { "enabled" : false },
            "properties": {
              "@service": {
                "type": "string"
              },
              "@timestamp": {
                "type": "date",
                "format": "dateOptionalTime"
              },
              "location": {
                "type": "double"
              },
              "message": {
                "type": "string"
              },
              "user_age": {
                "type": "long"
              },
              "user_country": {
                "analyzer": "custom_with_char_filter",
                "type": "string"
              },
              "user_name": {
                "type": "string"
              },
              "user_sex": {
                "type": "string"
              }
            }
        }
    }
}'

##### reindex start #####
# copy to tmp
$ curl -XPOST 'http://<DOCKER_HOST>:9200/sample_service-2014.04.27/_reindex/tmp-sample_service-2014.04.27/?wait_for_completion=true'
$ curl -XPOST 'http://<DOCKER_HOST>:9200/sample_service-2014.04.28/_reindex/tmp-sample_service-2014.04.28/?wait_for_completion=true'
$ curl -XGET 'http://<DOCKER_HOST>:9200/_cat/indices?v'
health status index                         pri rep docs.count docs.deleted store.size pri.store.size
green  open   sample_service-2014.04.27       5   1      28452            0     20.2mb         10.1mb
green  open   .kibana                         1   1          3            0     22.5kb         11.2kb
green  open   tmp-sample_service-2014.04.28   5   1      26405            0       21mb         10.5mb
green  open   sample_service-2014.04.28       5   1      26405            0     16.9mb          8.6mb
green  open   tmp-sample_service-2014.04.27   5   1      28452            0     22.7mb         11.3mb

# delete old index
$ curl -XDELETE 'http://<DOCKER_HOST>:9200/sample_service-2014.04.27'
$ curl -XDELETE 'http://<DOCKER_HOST>:9200/sample_service-2014.04.28'
$ curl -XGET 'http://<DOCKER_HOST>:9200/_cat/indices?v'
health status index                         pri rep docs.count docs.deleted store.size pri.store.size
green  open   .kibana                         1   1          3            0     22.5kb         11.2kb
green  open   tmp-sample_service-2014.04.28   5   1      26405            0       21mb         10.5mb
green  open   tmp-sample_service-2014.04.27   5   1      28452            0     22.7mb         11.3mb

# copy to new index
$ curl -XPOST 'http://<DOCKER_HOST>:9200/tmp-sample_service-2014.04.27/_reindex/sample_service-2014.04.27/?wait_for_completion=true'
$ curl -XPOST 'http://<DOCKER_HOST>:9200/tmp-sample_service-2014.04.28/_reindex/sample_service-2014.04.28/?wait_for_completion=true'
##### reindex end #####

# visualize index "sample_service-*" on kibana again
## you can see that "us" replaced "testafter" in user_contry field.
```