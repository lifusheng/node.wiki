CREATE TABLE IF NOT EXISTS `t_user` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(30) DEFAULT NULL,
  `pwd` varchar(132) DEFAULT NULL,
  `userid` varchar(15) NOT NULL COMMENT '学员id',
  `subname` varchar(30) NOT NULL COMMENT '学员昵称',
  `pic` varchar(50) NOT NULL DEFAULT 'default.jpg' COMMENT '学员头像',
  `regtime` bigint(20) DEFAULT NULL,
  `lasttime` bigint(20) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `name` (`name`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 AUTO_INCREMENT=100032 ;