````sql
##创建存储过程##
DROP PROCEDURE IF EXISTS p_modify_card;
DELIMITER //
CREATE PROCEDURE p_modify_card(OUT $cards LONGTEXT)
	#子句中存在修改语句
	MODIFIES SQL DATA
	BEGIN
		#定义变量

		#定义卡号
		DECLARE $cardCode VARCHAR(32);
		#定义申请日期
		DECLARE $applyDate DATETIME;
		#定义发卡日期
		DECLARE $handoutDate DATETIME;
		#定义激活日期
		DECLARE $activeDate DATETIME;
		#定义到期日期
		DECLARE $dueDate DATETIME;
		#定义服务到期日期
		DECLARE $endDate DATETIME;
		#定义停用日期
		DECLARE $stopDate DATETIME;
		#定义当前日期
		DECLARE $nowDate DATETIME;
		#定义卡状态值
		DECLARE $status INT;
		
		#定义返回修改结果
		DECLARE $cardCodes LONGTEXT;
		
		#这个用于处理游标到达最后一行的情况
		DECLARE flag INT DEFAULT 0;
		
		#标记是否出错
		DECLARE t_error int default 0;

		#声明游标cursor_name(cursor_name是个多行结果集) 
		DECLARE cursor_name CURSOR FOR SELECT cardCode,applyDate,handoutDate,activeDate,dueDate,stopDate,feeFlag FROM core_bd_card_info WHERE feeFlag IN(2,3);
		
		#设置一个终止标记
		DECLARE CONTINUE HANDLER FOR SQLSTATE '02000' SET flag =1;
		
		#如果出现sql异常，则将t_error设置为1后继续执行后面的操作 
		DECLARE CONTINUE HANDLER FOR SQLEXCEPTION SET t_error=1; 
		
		#打开游标 
		OPEN cursor_name;
		
		#获取游标当前指针的记录，读取一行数据并传给变量
		FETCH cursor_name INTO $cardCode,$applyDate,$handoutDate,$activeDate,$dueDate,$stopDate,$status;
		
		SET $cardCodes='@@@';
		
		START TRANSACTION;
		set autocommit = 0; 
		#开始循环，判断是否游标已经到达了最后作为循环条件
		WHILE flag <> 1 DO
			#格式化日期
			SET $endDate = DATE_FORMAT(DATE_ADD($dueDate, INTERVAL 30 DAY),'%Y-%m-%d');
			SET $dueDate = DATE_FORMAT($dueDate,'%Y-%m-%d');
			SET $nowDate = DATE_FORMAT(curdate(),'%Y-%m-%d');
			#卡状态为2
			IF $status=2
			THEN
				#如果当前日期大于到期日期且小于服务停止日期
				IF $nowDate>$dueDate AND $nowDate<=$endDate
				THEN
					#更新feeFlag为3
					UPDATE core_bd_card_info SET feeFlag=3 WHERE cardCode=$cardCode;
					SET $cardCodes=concat($cardCodes,',_',$cardCode);
				#如果当前日期大于服务停止日期
				ELSEIF $nowDate>$endDate
				THEN
					#更新feeFlag为4
					UPDATE core_bd_card_info SET feeFlag=4 WHERE cardCode=$cardCode;
					UPDATE core_qryaccount_card_relation SET feeFlag = 1 WHERE cardCode=$cardCode;
					UPDATE core_pushclient_card_relation SET feeFlag = 1 WHERE cardCode=$cardCode;
					SET $cardCodes=concat($cardCodes,',$',$cardCode);
				END IF;
			#卡状态为2
			ELSEIF $status=3
			THEN
				#如果当前日期大于服务停止日期
				IF $nowDate>$endDate
				THEN
					#更新feeFlag为4
					UPDATE core_bd_card_info SET feeFlag=4 WHERE cardCode=$cardCode;
					UPDATE core_qryaccount_card_relation SET feeFlag = 1 WHERE cardCode=$cardCode;
					UPDATE core_pushclient_card_relation SET feeFlag = 1 WHERE cardCode=$cardCode;
					SET $cardCodes=concat($cardCodes,',$',$cardCode);
				END IF;
			END IF; #结束判断
			#读取下一行游标数据
			FETCH  cursor_name INTO $cardCode,$applyDate,$handoutDate,$activeDate,$dueDate,$stopDate,$status;
		END WHILE; #结束循环
		
		#关闭游标
		CLOSE cursor_name;
		
		#标记被改变,表示事务应该回滚
		IF t_error=1
		THEN
			#事务回滚
			ROLLBACK;
			SELECT 'ERROR';
			SELECT 'ERROR' INTO $cards;
		ELSE
			#事务提交
			COMMIT;
			#_cardCode -->即将到期；$cardCode -->已经到期
			SELECT $cardCodes;
			SELECT $cardCodes INTO $cards;
		END IF;
		
	END //
DELIMITER ;
````