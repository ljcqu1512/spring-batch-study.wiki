&emsp;&emsp;类似于quartz等框架，Spring-batch也自带数据表；比较重要的表有：batch_job_instance、batch_job_execution、batch_job_execution_params、batch_job_execution_context、batch_step_execution、batch_step_execution_context
  &emsp;&emsp;batch_job_instance：对应于job的instance实例；<br />
  &emsp;&emsp;batch_job_execution：对应于job的execution；<br />
  &emsp;&emsp;batch_job_execution_params：对应于job的Parameters；<br />
  &emsp;&emsp;batch_job_execution_context:对应于job的executionContext；<br />
  &emsp;&emsp;batch_step_execution：对应于step的execution；<br />
  &emsp;&emsp;batch_step_execution_context：对应于step的executionContext<br />

# 一：jobInstance表示例图
  &emsp;&emsp;假定有个job。jobName:"testJob"，执行时传入日期参数2023-04-03，执行状态失败,那对应的数据表数据如下：
<html>
<body>
<!--StartFragment-->

JOB_INST_ID | JOB_NAME
-- | --
1 | testJob

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

JOB_EXECUTION_ID | TYPE_CD | KEY_NAME | DATE_VAL | IDENTIFYING
-- | -- | -- | -- | --
1 | DATE | schedule.Date | 2023-04-03 | TRUE

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

JOB_EXEC_ID | JOB_INST_ID | START_TIME | END_TIME | STATUS
-- | -- | -- | -- | --
1 | 1 | 2023-04-03 21:00 | 2023-04-03 21:30 | FAILED

<!--EndFragment-->
</body>
</html>

&emsp;&emsp;对上面testJob在2023-04-04重新执行，此时按照正常的执行调度，2023-04-04会有一次正常执行（入参为2023-04-04）,还会有一次补数据（入参为2023-04-04），此时对应的数据表数据如下：
<html>
<body>
<!--StartFragment-->

JOB_INST_ID | JOB_NAME
-- | --
1 | testJob
2 | testJob
<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

JOB_EXECUTION_ID | TYPE_CD | KEY_NAME | DATE_VAL | IDENTIFYING
-- | -- | -- | -- | --
1 | DATE | schedule.Date | 2023-04-03 00:00:00 | TRUE
2 | DATE | schedule.Date | 2023-04-03 00:00:00 | TRUE
3 | DATE | schedule.Date | 2023-04-04 00:00:00 | TRUE

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

JOB_EXEC_ID | JOB_INST_ID | START_TIME | END_TIME | STATUS
-- | -- | -- | -- | --
1 | 1 | 2023-04-03 21:00 | 2023-04-03 21:30 | FAILED
2 | 1 | 2023-04-04 21:00 | 2023-04-04 21:30 | COMPLETED
3 | 2 | 2023-04-04 21:31 | 2023-04-04 22:29 | COMPLETED

<!--EndFragment-->
</body>
</html>
&emsp;&emsp;不同的jobInstance并不会串行执行，通常取决于调度程序自身，比如上述testjob在2023-04-04两个jobInstance不一定是串行启动，除非任务有锁表操作或者其他锁。但是如果同一个jobInstance在执行中，则不能同时运行。

# 二：step表示例图
&emsp;&emsp;假定还是上面那个testJob，包含一个step testStep；
<html>
<body>
<!--StartFragment-->

JOB_INST_ID | JOB_NAME
-- | --
1 | testJob

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

JOB_INST_ID | TYPE_CD | KEY_NAME | DATE_VAL
-- | -- | -- | --
1 | DATE | schedule.Date | 2023-04-03

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

JOB_EXEC_ID | JOB_INST_ID | START_TIME | END_TIME | STATUS
-- | -- | -- | -- | --
1 | 1 | 2023-04-03 21:00 | 2023-04-03 21:30 | FAILED

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

STEP_EXEC_ID | JOB_EXEC_ID | STEP_NAME | START_TIME | END_TIME | STATUS
-- | -- | -- | -- | -- | --
1 | 1 | testStep| 2023-04-03 21:00 | 2023-04-03 21:30 | FAILED

<!--EndFragment-->
</body>
</html>