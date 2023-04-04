SpringBatch是一个批处理框架；通常需要和任务调度框架一起完成一些企业级批处理任务；SpringBatch的基本组件如下图：
![image](https://user-images.githubusercontent.com/24220915/229544447-71b83446-e087-48d2-bc48-6d51626d67ec.png)

# 1：Job
  job是springbatch的基本单元，每个批处理任务可以抽象成一个job，而job是由一个或者多个stap构成。
# 2：Step
  step是构成job的基本单元，在springbatch中,step有两种实现方式，tasklet和chunk；其中chunk方式应用更为广泛。
# 3：JobLauncher
  JobLauncher是用来调度启动job的。
# 4.JobRepository
  JobRepository管理持久化；
# 5.ItemReader
  ItemReader是基于chunk方式提供的step中的读数据组件；一般常用的有从文件中读取、从xml中读取、从数据库读取；
# 6.ItemWriter
  ItemWriter是基于chunk方式提供的step中写数据组件；一般常用的有写入文件、写入xml、写入数据库；
# 7.ItemProcessor
  ItemProcessor是基于chunk方式提供的step中处理数据组件，一般介于ItemReader和ItemWriter之间。
# 8.JobInstance
  JobInstance是Job运行的实例，一般由job的名称和传入job的参数决定；同一个job可以有多个jobInstance，同一个jobInstance也可以有多次执行JobExecution。
# 9.JobParameters
  JobParameters是启动job的入参，也是用来区分jobInstance的；
# 10.JobExecution
  JonInstance执行时的对象，每一次执行都会生成一个JobExecution。
# 11.StepExecution
  Step执行时的对象，每一次step的执行都会生成一个StepExecution。
# 12.ExecutionContext
  Job和Step执行时的上下文，一般可以用来传递参数。


