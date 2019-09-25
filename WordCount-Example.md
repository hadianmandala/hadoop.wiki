Word Count

***
You now can test your hadoop map reduce, try it with Word Count. <br>
Create your directory first in hdfs and input your text example to do word counts<br>
* First make directory in your hadoop <br>
`hdfs dfs -mkdir -p /wordcount/input`<br>
* Input [file01_wordcount]([file01_wordcount.txt](https://github.com/hadianmandala/hadoop/files/3651237/file01_wordcount.txt)) your file into /wordcount folder<br>
`hdfs dfs -put [file path location] /[folder hdfs path target]`<br>
or<br>
`hdfs dfs -copyFromLocal [file path location] /[folder hdfs path target]`<br>
* Create your WordCount.java file<br>
`sudo nano WordCount.java`<br>
```java
import java.io.IOException;
import java.util.StringTokenizer;

import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.io.IntWritable;
import org.apache.hadoop.io.Text;
import org.apache.hadoop.mapreduce.Job;
import org.apache.hadoop.mapreduce.Mapper;
import org.apache.hadoop.mapreduce.Reducer;
import org.apache.hadoop.mapreduce.lib.input.FileInputFormat;
import org.apache.hadoop.mapreduce.lib.output.FileOutputFormat;

public class WordCount {

  public static class TokenizerMapper
       extends Mapper<Object, Text, Text, IntWritable>{

    private final static IntWritable one = new IntWritable(1);
    private Text word = new Text();

    public void map(Object key, Text value, Context context
                    ) throws IOException, InterruptedException {
      StringTokenizer itr = new StringTokenizer(value.toString());
      while (itr.hasMoreTokens()) {
        word.set(itr.nextToken());
        context.write(word, one);
      }
    }
  }

  public static class IntSumReducer
       extends Reducer<Text,IntWritable,Text,IntWritable> {
    private IntWritable result = new IntWritable();

    public void reduce(Text key, Iterable<IntWritable> values,
                       Context context
                       ) throws IOException, InterruptedException {
      int sum = 0;
      for (IntWritable val : values) {
        sum += val.get();
      }
      result.set(sum);
      context.write(key, result);
    }
  }

  public static void main(String[] args) throws Exception {
    Configuration conf = new Configuration();
    Job job = Job.getInstance(conf, "word count");
    job.setJarByClass(WordCount.class);
    job.setMapperClass(TokenizerMapper.class);
    job.setCombinerClass(IntSumReducer.class);
    job.setReducerClass(IntSumReducer.class);
    job.setOutputKeyClass(Text.class);
    job.setOutputValueClass(IntWritable.class);
    FileInputFormat.addInputPath(job, new Path(args[0]));
    FileOutputFormat.setOutputPath(job, new Path(args[1]));
    System.exit(job.waitForCompletion(true) ? 0 : 1);
  }
}
```
* Run `hadoop com.sun.tools.javac.Main WordCount.java`<br>
* Run `jar cf wc.jar WordCount*.class`<br>
* Run `hadoop wc.jar /[input file path location in hdfs] /[output folder path location in hdfs]`<br>
Make sure your `output folder path location` doesn't exist.
* Map Reduce Process result<br>
```
19/09/25 14:11:37 INFO client.RMProxy: Connecting to ResourceManager at localhost/127.0.0.1:8032
19/09/25 14:11:38 WARN mapreduce.JobResourceUploader: Hadoop command-line option parsing not performed. Implement the Tool interface and execute your application with ToolRunner to remedy this.
19/09/25 14:11:38 INFO input.FileInputFormat: Total input files to process : 1
19/09/25 14:11:38 INFO mapreduce.JobSubmitter: number of splits:1
19/09/25 14:11:38 INFO Configuration.deprecation: yarn.resourcemanager.system-metrics-publisher.enabled is deprecated. Instead, use yarn.system-metrics-publisher.enabled
19/09/25 14:11:39 INFO mapreduce.JobSubmitter: Submitting tokens for job: job_1569392230245_0001
19/09/25 14:11:39 INFO impl.YarnClientImpl: Submitted application application_1569392230245_0001
19/09/25 14:11:39 INFO mapreduce.Job: The url to track the job: http://hadoop01.org:8088/proxy/application_1569392230245_0001/
19/09/25 14:11:39 INFO mapreduce.Job: Running job: job_1569392230245_0001
19/09/25 14:12:08 INFO mapreduce.Job: Job job_1569392230245_0001 running in uber mode : false
19/09/25 14:12:08 INFO mapreduce.Job:  map 0% reduce 0%
19/09/25 14:12:14 INFO mapreduce.Job:  map 100% reduce 0%
19/09/25 14:12:21 INFO mapreduce.Job:  map 100% reduce 100%
19/09/25 14:12:21 INFO mapreduce.Job: Job job_1569392230245_0001 completed successfully
19/09/25 14:12:21 INFO mapreduce.Job: Counters: 49
	File System Counters
		FILE: Number of bytes read=2368
		FILE: Number of bytes written=401947
		FILE: Number of read operations=0
		FILE: Number of large read operations=0
		FILE: Number of write operations=0
		HDFS: Number of bytes read=2730
		HDFS: Number of bytes written=1603
		HDFS: Number of read operations=6
		HDFS: Number of large read operations=0
		HDFS: Number of write operations=2
	Job Counters 
		Launched map tasks=1
		Launched reduce tasks=1
		Data-local map tasks=1
		Total time spent by all maps in occupied slots (ms)=3876
		Total time spent by all reduces in occupied slots (ms)=3648
		Total time spent by all map tasks (ms)=3876
		Total time spent by all reduce tasks (ms)=3648
		Total vcore-milliseconds taken by all map tasks=3876
		Total vcore-milliseconds taken by all reduce tasks=3648
		Total megabyte-milliseconds taken by all map tasks=3969024
		Total megabyte-milliseconds taken by all reduce tasks=3735552
	Map-Reduce Framework
		Map input records=1
		Map output records=493
		Map output bytes=4589
		Map output materialized bytes=2368
		Input split bytes=113
		Combine input records=493
		Combine output records=191
		Reduce input groups=191
		Reduce shuffle bytes=2368
		Reduce input records=191
		Reduce output records=191
		Spilled Records=382
		Shuffled Maps =1
		Failed Shuffles=0
		Merged Map outputs=1
		GC time elapsed (ms)=52
		CPU time spent (ms)=1840
		Physical memory (bytes) snapshot=489480192
		Virtual memory (bytes) snapshot=4270940160
		Total committed heap usage (bytes)=341835776
	Shuffle Errors
		BAD_ID=0
		CONNECTION=0
		IO_ERROR=0
		WRONG_LENGTH=0
		WRONG_MAP=0
		WRONG_REDUCE=0
	File Input Format Counters 
		Bytes Read=2617
	File Output Format Counters 
		Bytes Written=1603
```
* Output for wordcount result, find it in output folder location in hdfs <br>
'hdfs dfs -cat /[output file]`<br>
* Wordcount Result 
```
--	2
A	2
Almighty,	1
God!	1
I	24
O	1
Oh,	1
When,	2
a	9
absorb	1
absorbed	2
all	1
alone,	2
am	4
among	4
an	1
and	18
and,	2
are	2
around	3
artist	2
as	4
at	2
be	3
bears	1
beloved	1
bliss	2
bliss;	1
breath	1
but	3
buzz	2
by	4
charm	2
close	2
conceptions,	1
could	2
countless	1
created	2
darkness	1
dear	2
describe	1
down	2
drawing	2
dwell	1
earth	1
earth,	2
enjoy	2
entire	2
eternity	1
existence	2
existence,	2
exquisite	2
eyes,	1
familiar	2
feel	5
few	2
flies,	1
floats	1
foliage	2
for	3
form	1
formed	1
forms	1
friend	1
friend,	3
full	1
gleams	2
grass	2
greater	2
grow	2
happy,	2
has	2
hear	2
heart.	2
heaven	1
his	1
image,	1
impenetrable	2
impress	1
in	7
incapable	2
indescribable	1
infinite	1
inner	2
insects	1
into	2
is	3
it	3
its	1
lie	2
like	5
little	2
living	1
longing,	1
love	1
lovely	2
me,	3
me:	2
mere	2
meridian	2
might	1
mine.	2
mirror	2
mistress,	1
moment;	2
mornings	2
much	1
my	17
myself	2
neglect	2
never	2
noticed	2
now.	2
of	27
often	1
overspreads	1
own	1
paper	1
plants	2
possession	2
power,	1
presence	1
present	2
sanctuary,	2
seem	1
sense	2
serenity	2
should	2
single	2
sink	1
so	5
soul	2
soul,	3
souls	2
splendour	1
spot,	2
spring	2
stalks,	2
steal	2
stray	2
stream;	2
strength	1
strikes	2
stroke	2
sun	2
surface	2
sustains	1
sweet	2
taken	2
talents.	2
tall	2
teems	2
than	2
that	7
the	42
then	2
then,	1
these	4
think	1
this	2
thousand	2
throw	2
to	3
too	1
tranquil	2
trees,	2
trickling	2
under	1
universal	1
unknown	2
upon	1
upper	2
us	2
us,	1
valley	2
vapour	2
visions!	1
warm	1
was	4
weight	1
when	3
which	5
while	2
who	1
whole	2
with	7
within	1
wonderful	2
world	2
would	1
yet	2
```
