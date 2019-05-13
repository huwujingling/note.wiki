# Flume 压力测试<br/>
flume集群資源使用情況 ( 一天的數據量 , 20023個文本 , 約1g , 约50min分钟采集结束 )<br/>
pid user PR NI  VIRT RES SHR S  %CPU  %MEM TIME+  COMMAD <br/>

峰值():<br/>
Taildir  source:<br/>
191871  root   20   0  8366m  1.0g  28m  S  763.4  0.4  170:48.25 java <br/>

spooldir  source：<br/>
125641  root   20   0 	8237m  584m  31m  S  150.1  0.2   4:23.07  java<br/>


結束後:<br/>
taildir  source:<br/>
191871  root   20   0  8366m  876m  28m  S  416.2  0.4  247:31.12  java<br/>

spooldir  source:
125641  root  20   0  8237m  988m  31m  S  0.3  0.4  66:24.82  java<br/>


依测试结果看来，以前采用的taildir source在目前的环境下存在缺陷，大量占用cpu，采集完毕后依然占用大量cpu.已修改为 spooldir source.<br/>

具体原因:<br/>
1.利用JAVA进程占用cpu很高的方法 https://www.cnblogs.com/paul8339/p/7464206.html
定位到代码，输出jstack信息发现是这段代码对cpu占用最高<br/>
java.lang.Thread.State: RUNNABLE at java.io.UnixFileSystem.getLastModifiedTime(Native Method) <br/>
at java.io.File.lastModified(File.java:937) <br/>
at org.apache.flume.source.taildir.ReliableTaildirEventReader.updateTaililes(ReliableTaildirEventReader.java:342<br/>

2.查看源码逻辑发现，TailDirSource为了做到实时采集文件的变化，每隔3秒钟就回去遍历所有要采集的文件的最后修改时间，和内存中保存文件信息的最后修改时间作对比，如果有变化，则采集内存中保存offset后的数据，写json文件类似内存中信息的一个快照。<br/>
3.查看出异常的机器，发现该文件达到了2M,文件数差不多2万个.每3秒就对2万个文件都去获取getLastModifiedTime,所以会占用大量cpu资源.<br/>

