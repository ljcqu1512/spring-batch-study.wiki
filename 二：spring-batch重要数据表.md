&emsp;&emsp;类似于quartz等框架，Spring-batch也自带数据表；比较重要的表有：batch_job_instance、batch_job_execution、batch_job_execution_params、batch_job_execution_context、batch_step_execution、batch_step_execution_context
  &emsp;&emsp;batch_job_instance：对应于job的instance实例；<br />
  &emsp;&emsp;batch_job_execution：对应于job的execution；<br />
  &emsp;&emsp;batch_job_execution_params：对应于job的Parameters；<br />
  &emsp;&emsp;batch_job_execution_context:对应于job的executionContext；<br />
  &emsp;&emsp;batch_step_execution：对应于step的execution；<br />
  &emsp;&emsp;batch_step_execution_context：对应于step的executionContext<br />

# 一：jobInstance表示例图
  &emsp;&emsp;假定有个job。jobName:"testJob"，执行时传入日期参数2023-04-03,那对应的数据表数据如下：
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
