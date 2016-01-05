#### Library Dependencies

- [Apache Commons Lang] (http://commons.apache.org/proper/commons-lang/)
- [Apache Commons IO] (http://commons.apache.org/proper/commons-io/)
- [Apache Commons Collections] (http://commons.apache.org/proper/commons-collections/)
- [MySQL Connector/J] (https://dev.mysql.com/downloads/connector/j/)
- [JSON] (https://github.com/douglascrockford/JSON-java)
- [MMSeg] (https://github.com/chenlb/mmseg4j-core)
- [JAWS] (http://lyle.smu.edu/~tspell/jaws/)

You need to prepare the following files to use **MMSeg** and **JAWS** libraries:  
- [Chinese words database] (https://github.com/chenlb/mmseg4j-core)    
You should download "chars.dic", "units.dic" and "words.dic". Additionally, you need to append two lines "%" and "/" at the end of "units.dic". (Note that you should convert these files to Chinese Traditional yourself.)  
- [Wordnet database] (https://wordnet.princeton.edu/)

Then you can set the dictionary path in the config file.


#### Recommendation for SQL Environment Settings

In "my.ini":  <pre>
max_allowed_packet = <b>500M</b>  <i># It's unrealistic. We set this value only for experimental use.</i>
query_cache_type = <b>1</b>
query_cache_size = <b>100M</b>
</pre>
  
Remember to create indexes of all columns.

