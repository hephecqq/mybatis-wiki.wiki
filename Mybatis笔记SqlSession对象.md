package com.mybatis.source;

//得到SQLSession对象
public SqlSession openSession(){return openSessionFromDataSource(configuration.getDefaultExecutorType(),null,false);}

public class Source1 {

	/**
	 * 创建SQLSession经过了几个主要步骤： 1.从配置中获取Environment; 2.从Environment中取得DataSource;
	 * 3.从Environment中取得TransactionFactory; 4.从DataSource里获取数据库连接对象Connection;
	 * 5.在取得的数据库连接上创建事务对象Transaction;
	 * 6.创建Executor对象(该对象非常重要,事实上SqlSession的所有操作都是通过它完成的.) 7.创建SQLSession对象;
	 * 
	 */
}

public SqlSession openSessionFromDataSource(ExecutorType execType, TransactionIsolationLevellevel, boolean autoCommit){
	Connection connection = null;
	try {
		final Environment environment = configuration.getEnviroment();
		final DataSource dataSource=getDataSourceFromEnviriment(environment);
		TransactionFactory transactionFactory=getTransactionFromEnvironment();
		connection =dataSource.getConnection();
		if(level!=null){
			connection.setTransactionIsolation(level.getLevel());
		}
		connection=wrapConnection(connection);
		Transaction tx=transactionFactory.newTransaction(connection,autoCommit);
		Executor executor =configuratuion.newExecutor(tx,execType);
		return new DefaultSqlSession(configuratuon,executor,autoCommit);
		
	} catch (Exception e) {
		closeConnection(connection);
		throw ExeceptionFactory.wrapException("Error opening session cause"+e);
	}
	finally{
		ErrorContext.instance().reset();
	}
	
}
