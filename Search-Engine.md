This project implements a simple search engine.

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
You should download "chars.dic", "units.dic" and "words.dic".  
Additionally, you need to append two lines "%" and "/" at the end of "units.dic".  
(Note that you should convert these files to Chinese Traditional yourself.)  
- [Wordnet database] (https://wordnet.princeton.edu/)

Then you can set the dictionary path in the config file.

<br/>

#### Database Schema

<table>
  <tr align="center"> 
    <th colspan=2> document </th> 
    <th colspan=2> word </th> 
    <th colspan=3> term_frequency </th> 
  </tr>
  
  <tr align="center"> 
    <td> id </td> <td> name </td>
    <td> id </td> <td> name </td>
    <td> word_id </td> <td> doc_id </td> <td> value </td>
  </tr>
  
  <tr align="center"> 
    <td> int </td> <td> char(45) </td>
    <td> int </td> <td> varchar(50) </td>
    <td> int </td> <td> int </td> <td> double </td>
  </tr>
</table>

<br/>

#### Recommended SQL Environment Settings

In "my.ini":  <pre>
max_allowed_packet = <b>500M</b>  <i># It's unrealistic. We set this value only for experimental use.</i>
query_cache_type = <b>1</b>
query_cache_size = <b>100M</b>
</pre>
  
Remember to create indexes of all columns.  
You can optionally create a compound index [word_id, doc_id] of term_frequency table for faster searches.

**HINT**  
[MySQL Workbench] (https://www.mysql.com/products/workbench/) is a great tool for managin database.  
When indexing, it’s normally that the disk usage rate will grow. If you found it isn’t and MySQL Workbench hangs (no response), check whether there are any other processes/programs occupying your database, i.e, the database is locked.

<br/>

#### JSP Server Settings

Modify the "conf/server.xml" file to enable UTF-8 encoding for http GET method.
<pre>
&lt;Connector port="8080" protocol="HTTP/1.1"
    <b>URIEncoding="UTF-8"</b>
    connectionTimeout="20000"
    redirectPort="8443" /&gt;
</pre>

It would be better if your runtime JVM use UTF-8 encoding. For example, if you use Tomcat in Windows, create a file "setenv.bat" in the Tomcat/bin directory with the following contents:  
`set "JAVA_OPTS=%JAVA_OPTS% -Dfile.encoding=UTF8"`  
  
Also note that all the files indexed to the database are in UTF-8 encoding.


#### Future works
- The negative sign is trimmed by MMSEG. So -10 will be 10, and some date format like 2016-01-01 is not supported.