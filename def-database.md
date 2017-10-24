Welcome to the web_suite wiki!
# 数据库字段定义
### t_user表
| 字段| 类型 | 长度 |备注|
| :-: |:---:| :--:|:---:|
|user_id|int|11|ID|
|username|varchar|20|用户名|
|uname|varchar|20|昵称|
|ip|varchar|128|IP|
|device|varchar|40|设备名|
|sex|tinint|1|性别|
|star|tinint|2|星座|
|constellation|tinint|2|血型|
|address|varchar|100|联系方式|
|score|int|10|成绩|
|gold|int|10|金币|
|group|varchar|20|组别|
|star_a|tinint|4|六芒星A|
|star_b|tinint|4|六芒星B|
|star_c|tinint|4|六芒星C|
|star_d|tinint|4|六芒星D|
|star_e|tinint|4|六芒星E|
|star_f|tinint|4|六芒星F|
|create_time|datetime|4|申请时间|
|approve_time|datetime|4|审批时间|
|status|tinint|4|权限状态|
|approver|int|11|审批人|
### sql
<pre>
CREATE TABLE `t_user` (
  `user_id` int(11) NOT NULL AUTO_INCREMENT COMMENT 'id',
  `username` varchar(20) COLLATE utf8mb4_bin DEFAULT '' COMMENT '用户名',
  `uname` varchar(20) COLLATE utf8mb4_bin DEFAULT '' COMMENT '用户名',
  `ip` varchar(128) COLLATE utf8mb4_bin DEFAULT '' COMMENT 'ip地址',
  `device` varchar(40) COLLATE utf8mb4_bin DEFAULT '' COMMENT '设备名',
  `sex` tinyint(1) DEFAULT '0' COMMENT '性别：0男，1女',
  `constellation` tinyint(2) DEFAULT '0' COMMENT '星座',
  `blood` tinyint(2) DEFAULT '0' COMMENT '血型',
  `address` varchar(100) COLLATE utf8mb4_bin DEFAULT NULL COMMENT '联系方式',
  `score` int(10) DEFAULT '0' COMMENT '分数',
  `gold` int(10) DEFAULT '0' COMMENT '金币',
  `group` varchar(20) COLLATE utf8mb4_bin DEFAULT '' COMMENT '组别',
  `star_a` tinyint(4) DEFAULT '0',
  `star_b` tinyint(4) DEFAULT '0',
  `star_c` tinyint(4) DEFAULT '0',
  `star_d` tinyint(4) DEFAULT '0',
  `star_e` tinyint(4) DEFAULT '0',
  `star_f` tinyint(4) DEFAULT '0',
  `create_time` datetime DEFAULT NULL COMMENT '创建时间',
  `approve_time` datetime DEFAULT NULL COMMENT '审批时间',
  `status` tinyint(4) DEFAULT NULL COMMENT '权限状态',
  `approver` int(11) DEFAULT NULL COMMENT '审批人',
  PRIMARY KEY (`user_id`),
  UNIQUE KEY `gold_idx` (`gold`) USING BTREE,
  UNIQUE KEY `score_idx` (`score`) USING BTREE,
  FULLTEXT KEY `group_idx` (`group`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;
</pre>

### t_res

### sql
<pre>
CREATE TABLE `t_res` (
	`res_id` INT (11) NOT NULL AUTO_INCREMENT,
	`user_id` INT (11) NULL,
	`coordinate` text NULL COMMENT '坐标点集',
	`ip` VARCHAR (128) COLLATE utf8mb4_bin DEFAULT '' COMMENT 'ip地址',
	`device` VARCHAR (40) COLLATE utf8mb4_bin DEFAULT '' COMMENT '设备名',
	`sex` TINYINT (1) DEFAULT '0' COMMENT '性别：0男，1女',
	`constellation` TINYINT (2) DEFAULT '0' COMMENT '星座',
	`blood` TINYINT (2) DEFAULT '0' COMMENT '血型',
	`address` VARCHAR (100) COLLATE utf8mb4_bin DEFAULT NULL COMMENT '联系方式',
	`score` INT (10) DEFAULT '0' COMMENT '分数',
	`gold` INT (10) DEFAULT '0' COMMENT '金币',
	`group` VARCHAR (20) COLLATE utf8mb4_bin DEFAULT '' COMMENT '组别',
	PRIMARY KEY (`res_id`)
) ENGINE = INNODB AUTO_INCREMENT = 2 DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_bin;
</pre>