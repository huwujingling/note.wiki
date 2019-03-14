1.按时间范围查找增量文件,并统计数量 <br/>
find /data/*/*/*/dir -type f -newermt "2019-03-13 07:30:00" ! -newermt "2019-03-13 07:35:00" | wc -l