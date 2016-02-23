Welcome to the General_PHP_Operation_for_Mysql wiki!

# 1、获取配置文件：
    
    1、配置文件存在Conf/config_database.php文件中，运行实例前请先设置好本地的数据库参数

# 2、获取数据库静态对象

   1、GCDB存在静态的类对象，以实现单一数据库对象的一次获取多次使用，避免多次建立对象的时间
      获取方式：public static function getInstance($config=NULL)；返回静态数据库操作对象

# 3、执行sql语句：

    1、本类函数采用及其简单的一个函数运行所有可行的sql语句：

        query函数：public function query($sql)；直接返回运行结果：
        运行结果：
           1)、删除，更新语句，正确会返回受影响的行数（int，包含0行），错误返回false（千万别用==0判断语句是否正确执行）
           2)、查询语句：
               a) 执行错误返回false
               b) 执行正确，返回变量$sqldata，用while($row=$sqldata->fetch_assoc())获取结果的所有行
           3）、插入语句，返回值同1)，可以在插入成功后，通过public function getInsertID()函数获取插入行的自增id（仅限自增id）

# 4、事务处理：

     1、本操作类集成事务处理：
        //开始一个事务
		public function start_transaction()

        //事务提交
		public function commit_transaction()

        //事务回滚
		public function rollback_transaction()



               