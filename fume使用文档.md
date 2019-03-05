# <center> Flume使用经验文档 </center> 
----
## <center> 一.flume的安装部署 </center>
### 1.开源版flume安装部署	
	上传安装包到数据源所在节点上
	然后解压 tar -zxvf apache-flume-1.6.0-bin.tar.gz
	然后进入 flume 的目录，修改 conf 下的 flume-env.sh，在里面配置 JAVA_HOME 
&#160; &#160; &#160; &#160;根据数据采集需求配置采集方案，描述在配置文件中 (文件名可任意自定义) 指定采集方案配置文件，在相应的节点上启动 flume agent</br>

&#160; &#160; &#160; &#160;先用一个最简单的例子来测试一下程序环境是否正常</br> 

&#160; &#160; &#160; &#160;1.先在 flume 的 conf 目录下新建一个文件vi netcat-logger.conf</br>
	
	# 定义这个 agent 中各组件的名字 
	a1.sources = r1
	a1.sinks = k1
	a1.channels = c1

	# 描述和配置 source 组件:r1 
	a1.sources.r1.type = netcat 
	a1.sources.r1.bind = localhost 
	a1.sources.r1.port = 44444

	# 描述和配置 sink 组件:k1 
	a1.sinks.k1.type = logger

	# 描述和配置 channel 组件，此处使用是内存缓存的方式 
	a1.channels.c1.type = memory
	a1.channels.c1.capacity = 1000 
	a1.channels.c1.transactionCapacity = 100

	# 描述和配置 source channel sink 之间的连接关系 
	a1.sources.r1.channels = c1
	a1.sinks.k1.channel = c1


&#160; &#160; &#160; &#160;2.启动 agent 去采集数据
	
	进入到安装的flume中
	执行：bin/flume-ng agent -c conf -f conf/netcat-logger.conf -n a1 -Dflume.root.logger=INFO,console

	flume-ng常用命令 
	commands:  
  		help                  display this help text  
  		agent                 run a Flume agent  
  		avro-client           run an avro Flume client  
  
	global options:  
  		--conf,-c <conf>      use configs in <conf> directory  
 		--classpath,-C <cp>   append to the classpath  
  		--dryrun,-d           do not actually start Flume, just print the command  
  		-Dproperty=value      sets a JDK system property value  
  
	agent options:  
  		--conf-file,-f        specify a config file (required)  
  		--name,-n             the name of this agent (required)  
 		--help,-h             display help text  
  
	avro-client options:  
  		--host,-H <host>      hostname to which events will be sent (required)  
  		--port,-p <port>      port of the avro source (required)  
 	 	--filename,-F <file>  text file to stream to avro source [default: std input]  
  		--headerFile,-R <file> headerFile containing headers as key/value pairs on each new line  
  		--help,-h             display help text  

&#160; &#160; &#160; &#160;3、测试</br>
&#160; &#160; &#160; &#160;先要往 agent 采集监听的端口上发送数据，让 agent 有数据可采。 随便在一个能跟 agent 节点联网的机器上:
telnet anget-hostname port (telnet localhost 44444)</br>
&#160; &#160; &#160; &#160;如果没有telnet自行安装: yum install -y telnet</br>

### 2.cdh集成flume安装部署</br>
1．在cloundera manager中添加flume服务.</br>

2．在/opt/cloudera/parcels/CDH-5.14.4-1.cdh5.14.4.p0.3/etc/flume-ng/conf.empty(也可以自己指定位置)下新建flume-conf.properties(注意：如果文件中有flume.conf,可以直接删除，新建的文件名字可以随意取，但是后缀必须是.properties)</br>

&#160; &#160; &#160;在flume-conf.properties文件中添加需要的配置(下面为一段测试的配置，用于监控文件的变化，并下沉到本地):</br>
	
	## Name the components on this agent
	a1.sources = r1
	a1.sinks = k1
	a1.channels = c1

	## Describe/configure the source
	a1.sources.r1.type = exec
	a1.sources.r1.command = tail -F /data/testdata/test.log
	a1.sources.r1.channels = c1

	## Describe the sink
	a1.sinks.k1.type = file_roll
	a1.sinks.k1.sink.directory=/data/testdata
	a1.sinks.k1.channel=c1
	a1.sinks.k1.sink.rollInterval=300

	## Use a channel which buffers events in memory
	a1.channels.c1.type = memory
	a1.channels.c1.capacity = 1000
	a1.channels.c1.transactionCapacity = 100

	## Bind the source and sink to the channel
	a1.sources.r1.channels = c1
	a1.sinks.k1.channel = c1

注意：要确定/data/testdata/test.log存在，没有需要新建</br>

3．配置环境变量(可以省略)</br>

4．启动flume:</br>
	
	/opt/cloudera/parcels/CDH/bin/flume-ng agent -c conf -f /opt/cloudera/parcels/CDH/etc/flume-ng/conf.empty/flume-conf.properties -n a1 -Dflume.root.logger=INFO,console

5.用于上述测试代码的步骤，进入/data/testdata/下输入:</br>

	for i in {1..1000};do echo "exec test$i" >> test.log;echo $i;done</br>

&#160; &#160; &#160; &#160;在/data/testdata/(配置文件中指定的下沉位置)生成一个新的文件即成功，可查看文件内容。


## <center>二.flume实战：定时采集pump log数据下沉至hbase</center></br>
### 1.组件<br>
&#160; &#160;**source** : pump log以csv格式数据文件存储到本地</br>
&#160; &#160;**chanel** : memory-chanel</br>
&#160; &#160;**sink** : hbase-sink</br>

### 2.flume监听新增文件</br>
&#160; &#160;&#160; &#160;可以使用exec,spooldir,taildir(1.6新增)等source,目标文件可能层级分布在多个文件夹中,spooldir虽然支持递归监控子目录(1.7新特性),但它采用标记(文件后缀或删除)的方式,这是不被期许的，所以最终采用taildirsource,它具有exec和spooldir的部分特性并且支持以json格式存储文件位置的方式支持断点续传</br>

### 3.增量复制脚本</br>
&#160; &#160;&#160; &#160;talidir无法监控远程系统的目录，需要将源文件增量复制到flume集群中，使用shell脚本完成对文件的增量复制(/etldata/ETL_SCRIPT/project/file_sync/file_sync.sh)

	#!/bin/bash
	##/t6_log/Pump/KASHIYAMA/CF_Coater 20190126215500 20190126220000

	#检查第一个参数是否为一个存在的目录
	if [ ! -d $1 ]
	then echo "源文件目录不存在"
	exit 1
	fi

	#检查第二个参数是否为20190126215500格式
	param_lenth=`echo $2 | wc -L`
	if [ ${param_lenth} -ne 14 ]
	then echo "请输入正确参数，如：20190126083000"
	exit 1
	fi

	DATE_DIR=`echo $2|awk '{print substr($1,1,8)}'`
	START_TIME=`echo $2|awk '{print substr($1,1,4)"-"substr($1,5,2)"-"substr($1,7,2)" "substr($1,9,2)":"substr($1,11,2)":"substr($1,13,2)}'`
	END_TIME=`echo $3|awk '{print substr($1,1,4)"-"substr($1,5,2)"-"substr($1,7,2)" "substr($1,9,2)":"substr($1,11,2)":"substr($1,13,2)}'`

	sourcepath=$1
	targetpath="/home/hauser/flume_monitor/pump_log"
	starttime=`date "+%Y-%m-%d %H:%M:%S"`
	logfile="/etldata/ETL_SCRIPT/project/file_sync/log/syncfile_${DATE_DIR}.log"

	#if [ ! -d ${targetpath}/${DATE_DIR} ]
	#then mkdir ${targetpath}/${DATE_DIR}
	#fi

	find ${sourcepath}/*/*/${DATE_DIR} -type f -newermt "${START_TIME}" ! -newermt "${END_TIME}" -exec cp -p {} ${targetpath} \;

	count=`find ${targetpath} -type f -newermt "${START_TIME}" ! -newermt "${END_TIME}" |wc -l`

	endtime=`date "+%Y-%m-%d %H:%M:%S"`
	processtime=`expr $(date +%s -d "${endtime}") - $(date +%s -d "${starttime}")`
	echo -e "${starttime} Copy File Start:\nfile mtime range ${START_TIME} to ${END_TIME} copy success ${count} files cost time

### 4.编辑flume配置文件</br>

	a1.sources=r1
	a1.channels=c1
	a1.sinks=k1

	# Configure source
	a1.sources.r1.type = org.apache.flume.source.taildir.TaildirSource
	a1.sources.r1.channels = c1

	# define interceptors 
	a1.sources.r1.interceptors = i1 i2 
	a1.sources.r1.interceptors.i1.type = com.csot.flume.interceptor.FlumeStatusWatchInterceptor$Builder
	a1.sources.r1.interceptors.i1.confName = pump_log_01
	a1.sources.r1.interceptors.i2.type = com.csot.flume.interceptor.DefineRegexHbaseRowkey$Builder
	#指定某几列拼接成主键,首位为拼接符
	a1.sources.r1.interceptors.i2.habseRowkey = _,1,2,3

	#source
	a1.sources.r1.logStdErr = true
	a1.sources.r1.positionFile = /etldata/ETL_SCRIPT/FLUME_SCRIPT/checkpoint/behavior/taildir_position.json
	a1.sources.r1.filegroups = f1
	a1.sources.r1.filegroups.f1 = /home/hauser/flume_monitor/pump_log/^.*.csv$
	a1.sources.r1.batchSize = 1000
	a1.sources.r1.backoffSleepIncrement  = 1000
	a1.sources.r1.maxBackoffSleep  = 5000
	a1.sources.r1.recursiveDirectorySearch = true
	a1.sources.r1.yarnApplicationHeader = true
	a1.sources.r1.yarnContainerHeader = true

	#chanel
	a1.channels.c1.type=file
	a1.channels.c1.checkpointDir=/etldata/ETL_SCRIPT/FLUME_SCRIPT/checkpointDir
	a1.channels.c1.dataDirs=/etldata/ETL_SCRIPT/FLUME_SCRIPT/checkpointDir/behavior
	a1.channels.c1.capacity=500000

	# Describe the sink
	a1.sinks.k1.type = hbase
	a1.sinks.k1.channel=c1
	a1.sinks.k1.table = iot:pump_data_log
	a1.sinks.k1.columnFamily = info

	a1.sinks.k1.serializer= org.apache.flume.sink.hbase.RegexHbaseEventSerializer
	# 指定某一列来当主键，而不是用随机生成的key
	a1.sinks.k1.serializer.rowKeyIndex = 0
	# 指定正则表达式,这里用的正则是匹配逗号分隔的字符串
	a1.sinks.k1.serializer.regex=^([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+),([^,]+)$
	# 指定在列族中对应的的colName
	a1.sinks.k1.serializer.colNames=ROW_KEY,line_id,eqp_id,pume_location,pump_id,event_time,pume_status,running_time,data_type,warning_level,warning code,alarm_level,alarm code,pump_power,pump_current,pump_temp,pump_pressure,pump_speed,booster_power,booster_current,booster_temp,booster_speed,cooling_water,tc1_temp,tc2_temp,analog_input_voltage,analog_data,pump_exhaust_pressure,purge_gas_flow
	# 指定hbase所用的zk集合
	agent.sinks.hbaseSink.zookeeperQuorum = 10.108.240.103:2181,10.108.240.105:2181,10.108.240.107:2181
	
	--confName和habseRowkey均为自定义拦截器需要获取的属性
	
&#160; &#160; &#160; &#160;详细配置详解请跳转至<http://flume.apache.org/FlumeUserGuide.html#flume-1-7-0-user-guide></br>

### 5.配置自定义拦截器</br>
&#160;拦截器1：</br>

	import org.I0Itec.zkclient.ZkClient;
	import org.apache.flume.Context;
	import org.apache.flume.Event;
	import org.apache.flume.interceptor.Interceptor;
	import org.apache.zookeeper.CreateMode;
	import java.net.InetAddress;
	import java.net.UnknownHostException;
	import java.util.List;
	import java.util.Map;
	/*
	*此拦截器用于监控启动的flume进程状态	
	*/
	public class FlumeStatusWatchInterceptor implements Interceptor {
    	static Map<String,String> map;//配置文件中拦截器的参数集合
    	static String confName;//配置文件中拦截器的参数
    	static String parentNode = "/flume";//zk中的节点

    	public void initialize() {
			//向zk中的flume节点注册子节点
       		ZkClient zkClient = new ZkClient("10.108.240.103:2181,10.108.240.105:2181,10.108.240.107:2181");
        	confName = map == null?"a1.sources.r1.interceptors.i1.confName命名出错":map.get("confName");
        	try {
            	String create = zkClient.create(parentNode + "/"+confName,
                        InetAddress.getLocalHost().getHostAddress().toString()+":"+confName
                             ,CreateMode.EPHEMERAL_SEQUENTIAL);
      	 	} catch (UnknownHostException e) {
           		e.printStackTrace();
        	}
   		}


	    public Event intercept(Event event) {
	        return event;
	    }


	    public List<Event> intercept(List<Event> events) {
	        return events;
	    }
	
	
	    public void close() {}
	
	    public static class Builder implements Interceptor.Builder{
	        public Interceptor build() {
	            return new FlumeStatusWatchInterceptor();
	        }
	        public void configure(Context context) {
	            map = context.getParameters();
	        }
	    }
	}

	--所需依赖
	<dependencies>
       <dependency>
           <groupId>com.github.sgroschupf</groupId>
           <artifactId>zkclient</artifactId>
           <version>0.1</version>
       </dependency>

       <dependency>
           <groupId>org.apache.flume</groupId>
           <artifactId>flume-ng-core</artifactId>
           <version>1.6.0</version>
       </dependency>
   </dependencies>

	
&#160;拦截器2:

	import org.apache.commons.lang.ArrayUtils;
	import org.apache.flume.Context;
	import org.apache.flume.Event;
	import org.apache.flume.interceptor.Interceptor;
	import java.util.ArrayList;
	import java.util.List;
	import java.util.Map;
	/*
	* 此类用于在flume拦截器添加habse中基于flume event中指定索引的字段拼接而成的rowkey
	*/
	public class DefineRegexHbaseRowkey implements Interceptor {
	    static Map<String,String> map;//配置文件中拦截器配置映射
	    static String habseRowkey;//配置文件中的拦截器配置
	    static String[] habseRowkeyRules;//rowkey连接规则
	    static String[] context;//event body
	    static String symbol;//配置内容切割符
	    static int index[] ;//拼接索引
	
	
	    public void initialize() {
	        habseRowkey = map.get("habseRowkey");
	
	        if (habseRowkey == null)
	            throw new RuntimeException("*.sources.*.interceptors.*.habseRowkey error");
	
	        habseRowkeyRules = habseRowkey.split(",");
	
	        index = new int[habseRowkeyRules.length-1];
	
	        symbol = habseRowkeyRules[0];
	
	        for (int i = 1;i < habseRowkeyRules.length;i++){

	           if (habseRowkeyRules[i] != null){

	               index[i-1] = Integer.valueOf(habseRowkeyRules[i]);
	
	           } else {

	               throw new RuntimeException("*.sources.*.interceptors.*.habseRowkey error");
	           }

	        }
	    }
	
	    public Event intercept(Event event) {
	        return event;
	    }
		
		//默认调用该方法
	    public List<Event> intercept(List<Event> events) {
	        List<Event> results = new ArrayList<Event>();
	        String eventBody = "";
	
	        for (Event event : events) {
	            String rowkey = "";
	            eventBody=new String(event.getBody());
	            context = eventBody.split(",");
	
	            //将时间转换格式
	            context[4] = context[4].replaceAll("[\\/]","-");
				
				//过滤空值
	            for (int i = 0; i < context.length; i++) {
	                if(context[i] == null || "".equals(context[i]))
	                    context[i] = "N/A";
	            }
	
	            for (int i = 0;i < index.length;i++){
	                if (i == index.length-1) {
	                    rowkey += context[index[i]]+ symbol+context[4];
	                    break;
	                }
	                rowkey += context[index[i]] + symbol;
	            }

	            event.setBody((rowkey+","+ ArrayUtils.toString(context).replaceAll("[\\{\\}]","")).getBytes());

	            System.out.println("====================================");
	            System.out.println(new String(event.getBody()).toString());

	            results.add(event);
	        }
	
	        return results;
	    }
	
	    public void close() {
	
	    }
	
	    public static class Builder implements Interceptor.Builder{
	        public Interceptor build() {
	            return new DefineRegexHbaseRowkey();
	        }
	        public void configure(Context context) {
	            map = context.getParameters();
	        }
	    }
	}


	--所需依赖：
	<dependencies>
        <dependency>
            <groupId>com.github.sgroschupf</groupId>
            <artifactId>zkclient</artifactId>
            <version>0.1</version>
        </dependency>

        <dependency>
            <groupId>org.apache.flume</groupId>
            <artifactId>flume-ng-core</artifactId>
            <version>1.6.0</version>
        </dependency>
    </dependencies>

&#160;&#160;&#160;&#160;在idea中packing成jar包上传到指定位置即可</br>


### 6.启动flume进程</br>
&#160;&#160;&#160;&#160;在启动前,要保证zk、hbase已启动,且zk中已存在拦截器中所需要的父节点、habse中已存在sink配置中的表,没有需要手动去新增</br>.

	/opt/cloudera/parcels/CDH/bin/flume-ng agent -c conf -f /etldata/ETL_SCRIPT/FLUME_SCRIPT/config/pump_log_01.properties --classpath "/etldata/ETL_SCRIPT/JAR/flume-watch-interceptor.jar:/etldata/ETL_SCRIPT/JAR/flume_define_habse_rowkey_interceptor.jar:" -n a1 -Dflume.root.logger=INFO,console

&#160;&#160;&#160;&#160;**注意:不要以root权限启动.**



## 三.flume节点状态的监控</br>
### 1.flume的监控方式</br>
**JMX监控:**</br>
&#160;&#160;&#160;&#160;可以在flume-env.sh文件修改JAVA_OPTS环境变量,如下：</br>

	export JAVA_OPTS=”-Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=5445 -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false”

&#160;&#160;&#160;&#160;主要是监控进程的状态,所消耗的资源等</br>

**Http监控:**</br>
&#160;&#160;&#160;&#160;使用这种监控方式,只需要在启动flume的时候在启动参数上面加上监控配置,例如这样：</br>

	bin/flume-ng agent --conf conf --conf-file conf/flume_conf.properties --name collect -Dflume.monitoring.type=http -Dflume.monitoring.port=1234  

&#160;&#160;&#160;&#160;其中-Dflume.monitoring.type=http表示使用http方式来监控,后面的-Dflume.monitoring.port=1234表示我们需要启动的监控服务的端口号为1234,这个端口号可以自己随意配置.然后启动flume之后,通过http://ip:1234/metrics就可以得到flume的一个json格式的监控数据.</br>

**ganglia监控:**</br>
&#160;&#160;&#160;&#160;这种监控方式需要先安装ganglia然后启动ganglia,然后再启动flume的时候加上监控配置,例如：</br>

	bin/flume-ng agent --conf conf --conf-file conf/producer.properties --name collect -Dflume.monitoring.type=ganglia -Dflume.monitoring.hosts=ip:port
  
&#160;&#160;&#160;&#160;其中-Dflume.monitoring.type=ganglia表示使用ganglia的方式来监控,而-Dflume.monitoring.hosts=ip:port表示ganglia安装的ip和启动的端口号.</br>

&#160;&#160;&#160;&#160;flume监控还可以使用zabbix,但是这种方式需要在flume源码中添加监控模块,相对比较麻烦,由于不是flume自带的监控方式,这里不讨论这种方式.</br>

&#160;&#160;&#160;&#160;因此,flume自带的监控方式其实就是http、ganglia两种，http监控只能通过一个http地址访问得到一个json格式的监控数据,而ganglia监控是拿到这个数据后用界面的方式展示出来了,相对比较直观.</br>

&#160;&#160;&#160;&#160;当前flume进程较少，数据量也不大，暂时还不需要引入上述监控</br>

### 2.flume的进程重启预警</br>
&#160;&#160;&#160;&#160;flume进程在运行时遭遇一些突发状况时，人为去实时维护不可行，所以使用linux自带的一个程序supervisor去监控flume的状态，遇到进程中断时自动重启flume agent避免采集数据丢失.但错误日志还是需要分析，supervisor并不具备邮件发送功能，所以关于flume的监控还需要一个能实时通知异常发生的组件。</br>

&#160;&#160;&#160;&#160;在此有两种方案，一种是通过shell脚本定时去扫描当前所有flume进程并与上次扫描结果比对，比对有误则触发邮件功能，但这种方案需要在每个启动flume进程的机器去启动脚本，维护较困难。第二种方案，利用zookeeper的动态上下感知，编写一个zk节点监控的服务，自定义flume拦截器，向zk注册一个临时节点变可以利用zk的特性，一旦flume进程挂掉，向zk注册的临时节点便会被删除,监听服务程序便能感知到节点的变化并触发邮件功能.</br>

**supervisor:**</br>
&#160;&#160;&#160;&#160;Supervisor是一个 Client/Server模式的系统，允许用户在类unix操作系统上监视和控制多个进程，或者可以说是多个程序。</br>

&#160;&#160;&#160;&#160;它与launchd，daemontools，runit等程序有着相同的功能，与其中某些程序不同的是，它并不作为“id 为 1的进程”而替代init.相反，它用于控制应用程序，像启动其它程序一样，通俗理解就是，把Supervisor服务管理的进程程序，它们作为supervisor的子进程来运行，而supervisor是父进程。supervisor来监控管理子进程的启动关闭和异常退出后的自动启动。关于其安装与使用在此不做详细介绍.</br>

**flume进程监听与邮件服务：**</br>
&#160;&#160;&#160;&#160;简单来说就是分别启动两个zk的客户端，flume在启动时加载自定义拦截器去向zk注册临时节点，另外需要编写java程序去监听zk节点下的子节点状态的变化.</br>

&#160;&#160;&#160;&#160;**自定义拦截器:**</br>
maven配置:</br>

	<dependencies>
       <dependency>
           <groupId>com.github.sgroschupf</groupId>
           <artifactId>zkclient</artifactId>
           <version>0.1</version>
       </dependency>
       <dependency>
           <groupId>org.apache.flume</groupId>
           <artifactId>flume-ng-core</artifactId>
           <version>1.6.0</version>
       </dependency>
  	</dependencies>

拦截器代码:</br>

	package com.csot.flume.interceptor;
	import org.I0Itec.zkclient.ZkClient;
	import org.apache.flume.Context;
	import org.apache.flume.Event;
	import org.apache.flume.interceptor.Interceptor;
	import org.apache.zookeeper.CreateMode;
	import java.net.InetAddress;
	import java.net.UnknownHostException;
	import java.util.List;
	import java.util.Map;

	public class FlumeStatusWatchInterceptor implements Interceptor {
	    static Map<String,String> map;
	    static String confName;
	    static String parentNode = "/flume";
	
	    public void initialize() {
	        ZkClient zkClient = new ZkClient("10.108.240.103:2181,10.108.240.105:2181,10.108.240.107:2181");
	        confName = map == null?"a1.sources.r1.interceptors.i1.confName命名出错":map.get("confName");
	        try {
	            String create = zkClient.create(parentNode + "/"+confName,
	                        InetAddress.getLocalHost().getHostAddress().toString()+":"+confName
	                             ,CreateMode.EPHEMERAL_SEQUENTIAL);
	        } catch (UnknownHostException e) {
	            e.printStackTrace();
	        }
	    }
	
	
	    public Event intercept(Event event) {
	        return event;
	    }
	
	
	    public List<Event> intercept(List<Event> events) {
	        return events;
	    }
	
	
	    public void close() {}
	
	    public static class Builder implements Interceptor.Builder{
	        public Interceptor build() {
	            return new FlumeStatusWatchInterceptor();
	        }
	        public void configure(Context context) {
	            map = context.getParameters();
	        }
	    }
	}

&#160;&#160;&#160;&#160;将该拦截器达成jar包flume-watch-interceptor.jar，上传至/etldata/ETL_SCRIPT/JAR/，关于使用详见上文中flume的配置文件.</br>

&#160;&#160;&#160;&#160;**zk监听服务代码：**</br>
maven配置：</br>

	<packaging>jar</packaging>
	
    <dependencies>
        <dependency>
            <groupId>com.github.sgroschupf</groupId>
            <artifactId>zkclient</artifactId>
            <version>0.1</version>
        </dependency>
        <dependency>
            <groupId>javax.mail</groupId>
            <artifactId>mail</artifactId>
            <version>1.4</version>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-assembly-plugin</artifactId>
                <version>2.2-beta-5</version>
                <configuration>
                    <appendAssemblyId>false</appendAssemblyId>
                    <descriptorRefs>
                        <descriptorRef>jar-with-dependencies</descriptorRef>
                    </descriptorRefs>
                    <archive>
                        <manifest>
                            <addClasspath>true</addClasspath>
                            <classpathPrefix>lib/</classpathPrefix>
                            <mainClass>com.csot.flume.watchservice.ServiceNodeUpAndDown</mainClass>
                        </manifest>
                    </archive>
                </configuration>
                <executions>
                    <execution>
                        <id>make-assembly</id>
                        <phase>package</phase>
                        <goals>
                            <goal>assembly</goal>
                        </goals>

                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <configuration>
                    <source>7</source>
                    <target>7</target>
                </configuration>
            </plugin>
        </plugins>
    </build>

代码:</br>

	package com.csot.flume.watchservice;
	
	import org.I0Itec.zkclient.IZkChildListener;
	import org.I0Itec.zkclient.ZkClient;
	import javax.mail.*;
	import javax.mail.internet.InternetAddress;
	import javax.mail.internet.MimeBodyPart;
	import javax.mail.internet.MimeMessage;
	import javax.mail.internet.MimeMultipart;
	import java.io.UnsupportedEncodingException;
	import java.text.SimpleDateFormat;
	import java.util.*;
	
	public class ServiceNodeUpAndDown {
	    static ZkClient zk = new ZkClient("10.108.240.103:2181,10.108.240.105:2181,10.108.240.107:2181");
	    static String parentNode = "/flume";
	    static int first = 1;
	    static HashMap<String, String> nodes = new HashMap<>(); //存放注册的节点名称
	    static MailManager mailManager = new MailManager();
	    static SimpleDateFormat formatter = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
	
	    /**
	     * * 监听服务器的 动态上下线通知，并且通过邮件告知信息   
	     */
	    public void listenerForServerNodes() throws UnsupportedEncodingException, MessagingException {
	        List<String> children = zk.getChildren(parentNode); //返回子节点的名称
	
	        if (children == null || children.size() == 0) { //如果子parentNode 下面没有 服务器节点注册，则发送邮件通知没有
	            isDown(children);
	            //System.out.println("邮件已经发送，当前没有任何服务器注册");
	            mailManager.SendMail("[INFO][FLUME][BIG_DATA]","<b>event</b>:当前没有flume服务启动<br>"+"<b>time</b>:"+formatter.format(new Date()));
	            //在parentNode的节点写没有接的情况，应该清空节点名称历史。防止新加入的节点
	
	        } else {
	            //判断新加入的服务器，并发送邮件通知
	            for (String node : children) {
	                String nodePath = parentNode + "/" + node; //拿到node在zookeeper中的路径
	                String nodeName = nodes.get(node);
	                //获取zk中存储的数据
	                String[] conf = zk.readData(nodePath).toString().split(":");
	                if (nodeName == null) {
	                    //发送邮件 通知新加入的节点为 nodeName
	                    if (first == 1) {
	                        //System.out.println("发送邮件 通知已存在的节点为: " + node);
	                        mailManager.SendMail("[INFO][FLUME][BIG_DATA]"
	                                ,"<b>event</b>: 已存在flume节点"+"<br>"+
	                                        "<b>process</b>:"+conf[1] + "<br>" +
	                                        "<b>time</b>:"+formatter.format(new Date())+"<br>"+
	                                        "<b>server</b>:" +conf[0]+ "<br>"
	                                       );
	                        nodes.put(node, zk.readData(nodePath).toString());
	                    } else {
	                        //System.out.println("发送邮件 通知新加入的节点为: " + node);
	                        mailManager.SendMail("[INFO][FLUME][BIG_DATA]",
	                                "<b>event</b>:加入flume节点"+"<br>"+
	                                        "<b>process</b>:"+conf[1] + "<br>"+
	                                        "<b>time</b>:"+formatter.format(new Date())+ "<br>"+
	                                        "<b>server</b>:" +conf[0]+ "<br>");
	                        nodes.put(node, zk.readData(nodePath).toString());
	                    }
	                } else {//重新刷新 nodes 中的几点，保证nodes 中存放的都是当前正在运行并且稳定的节点
	                    nodes.put(node, zk.readData(nodePath).toString());
	                }
	            }
	            first += 1;
	            isDown(children);
	        }
	    }
	
	    /**
	     * * 判断宕机的节点
	     * * @param children     
	     * */
	    private void isDown(List<String> children) throws UnsupportedEncodingException, MessagingException {
	        //判断哪些节点宕机
	        if (nodes.size() != 0) {
	            Set<Map.Entry<String, String>> entrySet = nodes.entrySet();
	            HashMap<String, String> downNodes = new HashMap<String, String>(); //存放宕机的节点
	            // 历史节点与当前存在的节点相比较，判断出哪个节点宕机了，
	            for (Map.Entry<String, String> entry : entrySet) {
	                String key = entry.getKey();
	                boolean is_exists = false; //表示key 是否存在默认不存在，如果存在则为true
	                for (String nodeName : children) {
	                    if (nodeName.equalsIgnoreCase(key)) {
	                        is_exists = true;
	                    }
	                }
	
	                if (!is_exists) {
	                    downNodes.put(key, entry.getValue());
	                }
	            }
	
	            //准备发送邮件通知宕机的节点
	            System.out.println("downNodesSize:"+downNodes.size() + "===========================");
	            if (downNodes.size() != 0) {
	                for (Map.Entry<String, String> node : downNodes.entrySet()) {
	                    //获取zk中存储的数据
	                    String[] conf = node.getValue().split(":");
	                    //System.out.println("发送邮件通知宕机节点为 : " + node.getKey());
	                    mailManager.SendMail("[ERORR][FLUME][BIG_DATA]",
	                            "<b>event</b>:flume进程异常退出<br>"+
	                                    "<b>process</b>:"+conf[1] + "<br>"+
	                                    "<b>time</b>:"+formatter.format(new Date())+"<br>"+
	                                     "<b>server</b>:" +conf[0]+ "<br>");
	                    nodes.remove(node.getKey()); //移除宕机的节点
	                }
	                downNodes.clear();
	            }
	        }
	    }
	
	    private void serverNodeListener() throws UnsupportedEncodingException, MessagingException{
	        zk.subscribeChildChanges(parentNode, new IZkChildListener() {
	            @Override
	            public void handleChildChange(String s, List<String> list) throws Exception {
	                listenerForServerNodes();
	            }
	        });
	        listenerForServerNodes();
	    }
	
	    public static void main(String[] args) throws Exception {
	        ServiceNodeUpAndDown sud = new ServiceNodeUpAndDown();
	        sud.serverNodeListener();
	
	        synchronized (sud) {
	            sud.wait(); //wait 等待 让出竞争锁    
	        }
	    }
	
	    /**
	     * 该类为邮件封装类
	     * 设置邮件收发人，内容，日期，以及发送功能
	     * @author Yangy
	     *
	     */
	    static class MailManager{
	
	        private String host ="10.108.248.26";
	
	        private String auth ="true";
	
	        private String username ="cim_alarm_info@tcl.com";
	
	        private String domainUser = "csot";
	
	        private String password = "cim$123";
	
	        //获取接收人 "csot_50043671@tcl.com","dangxueting@tcl.com"
	        private String [] toAry = new String[] {"hujun8@tcl.com","denganzhi01@tcl.com"};
	
	        /**
	         * 发送邮件
	         * @param subject	     标题
	         * @param msgtext	     内容
	         * @return
	         * @throws MessagingException
	         * @throws UnsupportedEncodingException
	         */
	        public boolean SendMail(String subject,String msgtext) throws MessagingException, UnsupportedEncodingException {
	            boolean flag = false;
	
	            Properties properties = new Properties();
	            //设置smtp协议
	            properties.put("mail.transport.protocol", "SMTP");
	            //设置服务器连接地址
	            properties.put("mail.smtp.host", host);
	            //设置TLS保护连接，默认为false
	            properties.put("mail.smtp.starttls.enable", "false");
	            //设置身份校验
	            properties.put("mail.smtp.auth", "true");
	            //设置默认端口号
	            properties.put("mail.smtp.port", 25);
	
	            //使用环境属性和授权信息，创建邮件会话
	            Session session = Session.getDefaultInstance(properties);
	            //控制台打印日志
	            session.setDebug(true);
	            //创建邮件消息
	            Message msg = new MimeMessage(session);
	
	            //设置发件人
	            InternetAddress from = new InternetAddress(username);
	            msg.setFrom(from);
	
	            if (toAry.length > 0) {
	                InternetAddress[] toAddr = new InternetAddress[toAry.length];
	                for (int i = 0; i < toAry.length; i++) {
	                    toAddr[i] = new InternetAddress(toAry[i]);
	                }
	
	
	                //设置收件人的邮箱
	                msg.setRecipients(Message.RecipientType.TO, toAddr);
	                //设置邮件标题
	                msg.setSubject(subject);
	                //设置发送时间
	                msg.setSentDate(new Date());
	                //设置邮件的内容体
	                BodyPart mbp = new MimeBodyPart();
	                mbp.setContent(msgtext, "text/html;charset=utf-8");
	                Multipart multipart = new MimeMultipart();
	                multipart.addBodyPart(mbp);
	                msg.setContent(multipart);
	
	                msg.saveChanges();
	                //建立邮件传输对象
	                Transport transport = session.getTransport("smtp");
	                //与服务端建立连接
	                transport.connect(host, from.toString().split("@")[0], password);
	                //发送邮件
	                transport.sendMessage(msg, msg.getAllRecipients());
	                //关闭
	                transport.close();
	
	                flag = true;
	            } else {
	                System.out.println("接收用户为空");
	            }
	
	            return flag;
	        }
	    }
	}

&#160;&#160;&#160;&#160;将程序打包上传至/etldata/flume/flume_watch/下，程序启动脚本也在同级目录下start_flume_watch_service.sh</br>

	#!/bin/bash
	nohup java -jar /etldata/flume/flume_watch/flume_Watch_Service.jar >> /etldata/flume/flume_watch/flume_watch_service.log 2>&1 &

&#160;&#160;&#160;&#160;关于flume的其他高级特性，在此不做详细介绍，详细参考flume开发文档.</br>
	













	
	










	


  
	



