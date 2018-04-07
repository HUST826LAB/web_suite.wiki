# 数据库定义
### t_group表
| 字段| 类型 | 长度 |备注|
| :-: |:---:| :--:|:---:|
|group_id|char|40|主键ID|
|name|char|40|组名|
|numSum|int|11|总人数|
|score|int|11|组总分|
|create_time|datetime||创建时间|
|owner|int|11|所有人|
|creator|int|11|创建者|

<pre>
CREATE TABLE `t_group` (
  `group_id` char(40) COLLATE utf8mb4_bin NOT NULL COMMENT '主键ID',
  `name` varchar(40) COLLATE utf8mb4_bin DEFAULT NULL,
  `numSum` int(10) DEFAULT NULL,
  `score` int(10) DEFAULT NULL,
  `create_time` datetime DEFAULT NULL,
  `owner` int(10) DEFAULT NULL,
  `creator` int(10) DEFAULT NULL,
  PRIMARY KEY (`group_id`),
  UNIQUE KEY `idx_name` (`name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;
</pre>