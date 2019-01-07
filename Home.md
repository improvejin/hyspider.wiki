hy的主要功能是电影票多渠道比价，比价时需定位到同一影院同一电影，因此需要将所有渠道电影、影院爬取并匹配起来，爬取时优先选择便于爬取的终端平台，一般信息h5/web平台相对于app更易获取。

hyspider源码地址：[https://github.com/improvejin/hyspider](https://github.com/improvejin/hyspider)

# movie

电影有豆瓣、猫眼、淘票票、糯米四个渠道，电影变化较慢，数量少，全国各地电影信息也一样，并且各个终端电影信息一致，每天从各个渠道抓取一次，匹配时也比较容易，直接根据影片名匹配即可。

## 抓取

hymp中电影分为正在热映和即将上映，各渠道方获取这两类电影的接口一般也不同，db中以ongonging字段标识电影是否在上映中。

#### 豆瓣

豆瓣直接基于API获取结构化数据解析存入DB即可。

movie_db源码：[https://github.com/improvejin/hyspider/tree/master/hyspider/spiders/movie/db.py](https://github.com/improvejin/hyspider/blob/master/hyspider/spiders/movie/db.py)
    
    #正在热映
    in_theaters = 'https://api.douban.com/v2/movie/in_theaters?count=100'
    #即将上映
    coming_soon = 'https://api.douban.com/v2/movie/coming_soon?count=200'
    
    #movie_db表结构
    CREATE TABLE `movie_db` (
      `id` int(11) unsigned NOT NULL,
      `name` varchar(20) NOT NULL DEFAULT '',
      `actors` varchar(255) NOT NULL DEFAULT '',
      `type` varchar(20) NOT NULL DEFAULT '',
      `score` float NOT NULL DEFAULT '0',
      `duration` varchar(20) NOT NULL DEFAULT '',
      `poster` varchar(255) NOT NULL DEFAULT '',
      `release_date` varchar(20) NOT NULL DEFAULT '',
      `ongoing` bit(1) NOT NULL DEFAULT b'0',
      `create_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
      `update_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
      PRIMARY KEY (`id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;

#### 猫眼

猫眼基于h5接口获取获取电影结构化信息，在Chrome访问m.maoyan.com通过开发者工具可查看详细请求接口及返回结果结构。

先通过列表页返回正在上映和即将上映电影列表，然后通过详情页接口获取详情信息解析入库。

movie_mt源码：[https://github.com/improvejin/hyspider/tree/master/hyspider/spiders/movie/mt.py](https://github.com/improvejin/hyspider/blob/master/hyspider/spiders/movie/mt.py)


    #返回所有正在上映电影列表
    http://m.maoyan.com/ajax/movieOnInfoList?token=

    #分页获取即将上映电影列表
    http://m.maoyan.com/ajax/comingList?ci=10&token=&limit=10

    #获取电影详情信息
    http://m.maoyan.com/ajax/moreComingList?token=&movieIds=
    
    #movie_mt表结构
    CREATE TABLE `movie_mt` (
      `id` int(11) unsigned NOT NULL,
      `name` varchar(20) NOT NULL DEFAULT '',
      `score` float NOT NULL DEFAULT '0',
      `poster` varchar(255) NOT NULL DEFAULT '',
      `version` varchar(10) NOT NULL DEFAULT '',
      `actors` varchar(255) NOT NULL DEFAULT '',
      `release_date` varchar(20) NOT NULL DEFAULT '',
      `ongoing` bit(1) NOT NULL DEFAULT b'0',
      `create_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
      `update_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
      PRIMARY KEY (`id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;
    

#### 淘票票

淘宝防抓意识很强，h5接口基本都有token过期时间限制，可通过web平台抓取然后解析html从中提取出电影信息。

movie_tb源码：[https://github.com/improvejin/hyspider/tree/master/hyspider/spiders/movie/tb.py](https://github.com/improvejin/hyspider/blob/master/hyspider/spiders/movie/tb.py)

    #上海正在上映的电影
    https://dianying.taobao.com/showList.htm?city=310100
    
    #movie_tb表结构
    CREATE TABLE `movie_tb` (
      `id` int(11) NOT NULL,
      `name` varchar(20) NOT NULL DEFAULT '',
      `score` float NOT NULL DEFAULT '0',
      `poster` varchar(255) NOT NULL DEFAULT '',
      `actors` varchar(255) NOT NULL DEFAULT '',
      `ongoing` bit(1) NOT NULL DEFAULT b'0',
      `create_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
      `update_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
      PRIMARY KEY (`id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;

#### 糯米

糯米通过h5接口也可直接获取电影信息，正在热映通过接口一次即可获取完成，即将上映需要分页获取。

movie_lm源码：[https://github.com/improvejin/hyspider/tree/master/hyspider/spiders/movie/lm.py](https://github.com/improvejin/hyspider/blob/master/hyspider/spiders/movie/lm.py)

    #正在热映接口
    https://mdianying.baidu.com/movie/movie?sfrom=wise_shoubai&c=289MOVIETOKEN=944244989d386f8ffbf98db708353f28&device=2_404
    
    #即将上映，根据接口是否返回hasNextPage增加pageNum
    https://mdianying.baidu.com/api/movie/upcoming?c=289MOVIETOKEN=944244989d386f8ffbf98db708353f28&device=2_404_&page=movie&pageNum=0
    
    
    CREATE TABLE `movie_lm` (
      `id` int(11) unsigned NOT NULL,
      `name` varchar(20) NOT NULL DEFAULT '',
      `actors` varchar(255) NOT NULL DEFAULT '',
      `score` float NOT NULL DEFAULT '0',
      `poster` varchar(255) NOT NULL DEFAULT '',
      `release_date` varchar(20) NOT NULL DEFAULT '',
      `ongoing` bit(1) NOT NULL DEFAULT b'0',
      `create_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
      `update_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
      PRIMARY KEY (`id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;


## 匹配

由于惠电影小程序影片列表页都是从豆瓣api获取的，因此匹配时以豆瓣电影为标准，将各个渠道电影表与豆瓣电影表用name进行Join, 结果存放到渠道匹配中间表，便于问题追溯。最后，将各渠道匹配中间表结果汇总起来存放到movie表，hyserver查询电影信息直接基于movie表。

movie匹配源码：[https://github.com/improvejin/hyspider/tree/master/hyspider/matchers/movie.py](https://github.com/improvejin/hyspider/tree/master/hyspider/matchers/movie.py)


    #猫眼与豆瓣电影进行匹配,其他渠道更改表名，原理一致
    select t1.id as id_db, t2.id as id_matched, 4 as match_type, 1 as match_score, 1 as match_step, 0 as is_delete
    from movie_db t1 join movie_mt t2
    on (t1.name = t2.name)

    #存放猫眼与豆瓣电影匹配结果的中间表
    CREATE TABLE `match_movie_mt2db` (
      `id_db` int(11) NOT NULL COMMENT '豆瓣movie_id',
      `id_matched` int(11) NOT NULL COMMENT '渠道方movie_id',
      `match_type` tinyint(1) DEFAULT NULL COMMENT '匹配类型',
      `match_score` float DEFAULT NULL COMMENT '匹配分数',
      `match_step` tinyint(1) DEFAULT NULL COMMENT '匹配步骤',
      `is_delete` tinyint(1) DEFAULT NULL,
      `create_time` timestamp NULL DEFAULT CURRENT_TIMESTAMP,
      `update_time` timestamp NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
      PRIMARY KEY (`id_db`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;
    
    #淘票票与豆瓣匹配结果
    CREATE TABLE `match_movie_tb2db` (
      `id_db` int(11) NOT NULL,
      `id_matched` int(11) NOT NULL,
      `match_type` tinyint(1) DEFAULT NULL,
      `match_score` float DEFAULT NULL,
      `match_step` tinyint(1) DEFAULT NULL,
      `is_delete` tinyint(1) DEFAULT NULL,
      `create_time` timestamp NULL DEFAULT CURRENT_TIMESTAMP,
      `update_time` timestamp NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
      PRIMARY KEY (`id_db`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;
    
    #糯米与豆瓣匹配结果
    CREATE TABLE `match_movie_lm2db` (
      `id_db` int(11) NOT NULL,
      `id_matched` int(11) NOT NULL,
      `match_type` tinyint(1) DEFAULT NULL,
      `match_score` float DEFAULT NULL,
      `match_step` tinyint(1) DEFAULT NULL,
      `is_delete` tinyint(1) DEFAULT NULL,
      `create_time` timestamp NULL DEFAULT CURRENT_TIMESTAMP,
      `update_time` timestamp NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
      PRIMARY KEY (`id_db`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;
    
    #汇总了所有渠道电影信息,hyserver查询movie表数据返回给hymp
    CREATE TABLE `movie` (
      `id_db` int(11) NOT NULL,
      `id_mt` int(11) NOT NULL DEFAULT '0',
      `id_tb` int(11) NOT NULL DEFAULT '0',
      `id_lm` int(11) NOT NULL DEFAULT '0',
      `name` varchar(20) NOT NULL DEFAULT '',
      `type` varchar(20) NOT NULL DEFAULT '',
      `actors` varchar(255) NOT NULL DEFAULT '',
      `score` float NOT NULL DEFAULT '0',
      `duration` varchar(20) NOT NULL DEFAULT '',
      `poster` varchar(255) NOT NULL DEFAULT '',
      `release_date` varchar(10) NOT NULL DEFAULT '',
      `ongoing` bit(1) NOT NULL DEFAULT b'0',
      `create_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
      `update_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
      PRIMARY KEY (`id_db`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;
    
    #电影匹配算法,豆瓣的电影可能没有与所有的渠道都匹配上,所以用left join
    replace into movie(id_db,id_mt,id_tb,id_lm,name,actors,type,score,duration,poster,release_date,ongoing)
    select t1.id as id_db,  COALESCE(t2.id_matched, 0) as id_mt, COALESCE(t3.id_matched, 0) as id_tb, 
    COALESCE(t4.id_matched, 0) as id_lm,  
    t1.name,t1.actors, t1.type, t1.score, t1.duration, t1.poster, t1.release_date, t1.ongoing
    from movie_db t1 
    left join match_movie_mt2db t2 on (t1.id=t2.id_db)
    left join match_movie_tb2db t3 on (t1.id=t3.id_db)
    left join match_movie_lm2db t4 on (t1.id=t4.id_db);    


至此，所有电影信息抓取匹配后存放到movie表，匹配过程中间结果表都可以别hyserver admin管理，hyserver基于movie表提供电影相关的API。




# cinema



# price



# 监控
