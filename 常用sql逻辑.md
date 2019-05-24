### 1.根据时间进行动态分区，解决时间格式不统一及跨月跨日问题
SELECT ,case when concat(substr(regexp_replace(t.update_time,"[\\D]+",""),9,2),'') = '00' 
			 and regexp_replace(t.update_time,"[\\D]+","") < concat(substr(regexp_replace(t.update_time,"[\\D]+",""),1,10),'3000') 
			 then concat(substr(concat(regexp_replace(date_sub(concat(substr(regexp_replace(t.update_time,"[\\D]+",""),1,4),'-',substr(regexp_replace(t.update_time,"[\\D]+",""),5,2),'-',substr(regexp_replace(t.update_time,"[\\D]+",""),7,2)," ",substr(regexp_replace(t.update_time,"[\\D]+",""),9,2),':',substr(regexp_replace(t.update_time,"[\\D]+",""),11,2),':',substr(regexp_replace(t.update_time,"[\\D]+",""),13,2)),1),"[\\D]+",""),""),1,6),'00')
			else concat(substr(regexp_replace(t.update_time,"[\\D]+",""),1,6),'00')
			end as txmonth
			,case when regexp_replace(t.update_time,"[\\D]+","") >= concat(substr(regexp_replace(t.update_time,"[\\D]+",""),1,10),'3000') 
			 then concat(substr(regexp_replace(t.update_time,"[\\D]+",""),1,10),'3000')
			when concat(substr(regexp_replace(t.update_time,"[\\D]+",""),9,2),'') = '00' 
			 then concat(substr(regexp_replace(date_sub(concat(substr(regexp_replace(t.update_time,"[\\D]+",""),1,4),'-',substr(regexp_replace(t.update_time,"[\\D]+",""),5,2),'-',substr(regexp_replace(t.update_time,"[\\D]+",""),7,2)," ",substr(regexp_replace(t.update_time,"[\\D]+",""),9,2),':',substr(regexp_replace(t.update_time,"[\\D]+",""),11,2),':',substr(regexp_replace(t.update_time,"[\\D]+",""),13,2)),1),"[\\D]+",""),1,8),'233000')
			else  concat(substr(concat(cast(regexp_replace(t.update_time,"[\\D]+","") as BIGINT)-10000,""),1,10),'3000')
			end txdate 
FROM ( SELECT '2019-01-02 01:21:36' as update_time from default.test_table WHERE txmonth='20190500' and txdate='20190510133000' limit 1) t

2.hive中巧用正则表达式的贪婪匹配
贪婪匹配和非贪婪匹配的区别 .* 和 .*?
举例如下：

  从字符串"888|666|544"中提取最后一个竖线|后面的内容，但是在这个字符串中，竖线的个数不是固定的 。

使用hive中的regexp_extract函数实现如下：

hive> select regexp_extract('888|666|544','.*\\|(.*)',1);
OK
544
由于使用了正则表达式的贪婪匹配 .*，一直会匹配到最后一个竖线。

非贪婪模式  .*? 结果如下：

hive> select regexp_extract('888|666|544','.*?\\|(.*)',1);
OK
666|544

如果要取第一个竖线前面的内容，实现如下：
hive> select regexp_extract('888|666|544','(.*?)\\|.*',1);
OK
888
如果可以确定取以竖线分割的第N字段，用split即可，比如，取第二个字段666:

sql代码

hive> select split('888|666|544','\\|')[1];
OK
666
--------------------- 
作者：captJacklee 
来源：CSDN 
原文：https://blog.csdn.net/jianke0503/article/details/79354402 