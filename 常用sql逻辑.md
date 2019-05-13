### 1.根据时间进行动态分区，解决时间格式不统一及跨月跨日问题
SELECT ,case when concat(substr(regexp_replace(t.update_time,"[\\D]+",""),9,2),'') = '00' 
			 and regexp_replace(t.update_time,"[\\D]+","") >= concat(substr(regexp_replace(t.update_time,"[\\D]+",""),1,10),'3000') 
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

