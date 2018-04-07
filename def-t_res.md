# 数据库定义
### t_res表
| 字段| 类型 | 长度 |备注|
| :-: |:---:| :--:|:---:|
|res_id|int|11|ID|
|user_id|int|11|外键关联t_user|
|coordinate|text||坐标点集|
|ip|varchar|128|IP|
|device|varchar|40|设备名|
|sex|tinint|1|性别|
|constellation|tinint|2|星座|
|blood|tinint|2|血型|
|address|varchar|100|联系方式|
|score|int|11|成绩|
|gold|int|11|金币|
|group|varchar|20|组别|
|create_time|datetime||录入时间|
|referee|int|11|推荐人|
|deviation|varchar|3|偏离度|
|time_len|int|11|画圈所用时间|
### sql
<pre>
CREATE TABLE `t_res` (
  `res_id` int(11) NOT NULL AUTO_INCREMENT,
  `user_id` int(11) DEFAULT NULL,
  `coordinate` text COLLATE utf8mb4_bin COMMENT '坐标点集',
  `ip` varchar(128) COLLATE utf8mb4_bin DEFAULT '' COMMENT 'ip地址',
  `device` varchar(40) COLLATE utf8mb4_bin DEFAULT '' COMMENT '设备名',
  `sex` tinyint(1) DEFAULT '0' COMMENT '性别：0男，1女',
  `constellation` tinyint(2) DEFAULT '0' COMMENT '星座',
  `blood` tinyint(2) DEFAULT '0' COMMENT '血型',
  `address` varchar(100) COLLATE utf8mb4_bin DEFAULT NULL COMMENT '联系方式',
  `score` int(10) DEFAULT '0' COMMENT '分数',
  `gold` int(10) DEFAULT '0' COMMENT '金币',
  `group` varchar(20) COLLATE utf8mb4_bin DEFAULT '' COMMENT '组别',
  `create_time` datetime DEFAULT NULL COMMENT '录入时间',
  `referee` int(11) DEFAULT NULL COMMENT '推荐人',
  `deviation` varchar(3) COLLATE utf8mb4_bin DEFAULT NULL COMMENT '偏离度',
  `time_len` int(8) DEFAULT NULL COMMENT '画圈所用时间',
  PRIMARY KEY (`res_id`),
  UNIQUE KEY `idx_userid` (`user_id`) USING BTREE,
  FULLTEXT KEY `idx_group` (`group`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;
</pre>