Flinkspector uses the `Matcher` interface from [hamcrest](http://hamcrest.org/). All Matchers provided by the framework implement `Matcher<Iterable<OUT>>` where `OUT` is the type of output records the data flow under test is producing. You can plugin any hamcrest matcher working with `Iterable<OUT>`: 
```java
import static org.hamcrest.Matchers.*;
//...
assertDataSet(dataSet, hasItem(Tuple2.of("value","key")));
```
You can apply matchers in your tests in two ways. The first is to create a `TestOutputFormat` or `TestSink`:
```java
TestOutputFormat<Tuple2<String,String> outputFormat = 
				createTestOutputFormat(hasItem(Tuple2.of("value","key")));
dataSet.output(outputFormat);
//for data stream:
TestSink<Tuple2<String,String>> sink =
				createTestSink(hasItem(Tuple2.of("value","key")))  
dataStream.addSink(outputFormat);
```
The output format or sink will feed the matcher with the output of the data flow.
  
The second way to use a matcher on a `DataSet` or `DataStream` is:
```java
assertDataSet(dataSet, hasItem(Tuple2.of("value","key")));
assertDataStream(dataStream, hasItem(Tuple2.of("value","key")));
```
In the background the framework also creates a `TestOutputFormat` or `TestSink` and adds it to the data flow,
but tests become easier to read using the assert statements.

##Matching the output records directly.

##Applying matchers

##Combining matcher 