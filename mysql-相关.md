1.mysql如何解决重复数据的插入:<a>https://www.cnblogs.com/prayer21/p/6018864.html</a></br>
一、insert ignore</br>
insert ignore会忽略数据库中已经存在的数据(根据主键或者唯一索引判断)，如果数据库没有数据，就插入新的数据，如果有数据的话就跳过这条数据</br>

二、replace into</br>
replace into 首先尝试插入数据到表中。 如果发现表中已经有此行数据(根据主键或者唯一索引判断)则先删除此行数据，然后插入新的数据，否则，直接插入新数据。</br>
使用replace into，你必须具有delete和insert权限</br>

三、insert on duplicate key update</br>
如果在insert into 语句末尾指定了on duplicate key update，并且插入行后会导致在一个UNIQUE索引或PRIMARY KEY中出现重复值，则在出现重复值的行执行UPDATE；如果不会导致重复的问题，则插入新行，跟普通的insert into一样。</br>
使用insert into，你必须具有insert和update权限</br>
如果有新记录被插入，则受影响行的值显示1；如果原有的记录被更新，则受影响行的值显示2；如果记录被更新前后值是一样的，则受影响行数的值显示0</br>