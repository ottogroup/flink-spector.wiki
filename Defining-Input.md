#Defining Input

The shortest way of getting a `DataSet` or `DataStream` is to pass a `Collection` of your input records:
```java
import static java.util.Arrays.asList;
...
DataSet<String> dataSet = createTestDataSet(asList("fritz",
                                                   "peter",
                                                   "hans"));
DataStream<String> dataStream =
			createTestDataStream(asList("fritz",
                                                    "peter",
                                                    "hans"));
```
##Input Builder
To create `Input` for your tests you can use the [`InputBuilder`](/ottogroup/flink-spector/blob/master/flinkspector-core/src/main/java/org/flinkspector/core/input/InputBuilder.java):

```java
Input<Tuple2<String,Integer>> input = InputBuilder
			.startWith(Tuple2.of("one",1))
			.emit(Tuple2.of("two",2))
			.emit(Tuple2.of("three",3))
			.repeatAll(times(2))
			.emit(Tuple2.of("four",3),times(3));
```
* `.startWith(record)` provides you with an instance of `InputBuilder` that has the generic type of the passed *record*.  
* `.emit(record)` adds a record to the list of input.  
* `.repeatAll(int times)` repeats all records, added to the input up to this point, a number of times.  
* `.emit(record, int times)` adds the record a number of times to the end of the input.  

The `Input` object can then be used to produce a `DataSet` or `DataStream`:
```java
DataSet<Tuple2<String,Integer>> dataSet = createTestDataSet(input);
DataStream<Tuple2<String,Integer>> dataStream = createTestDataStream(input);
```   

If you're using a Base for JUnit, you can create a `DataSet` \ `DataStream` in one step with a more fluent way by using `.createTestDataSetWith(record)` or `.createTestDataStreamWith(record)`:

```java
DataSet<Tuple2<String,Integer>> dataStream = 
			createTestDataSetWith(Tuple2.of("one",1))
				.emit(Tuple2.of("two",2))
				.emit(Tuple2.of("three",3))
				.repeatAll(times(2))
				.emit(Tuple2.of("four", 3), times(3))
				.close();

```  
Note: that you have to call `.close();` at the end to convert the `InputBuilder` into a `DataSet`.

##Event Time Input Builder

To provide the possibility to test streaming data flows that use windowing the framework sets the `TimeCharacteristic` to `EventTime`. The `ParallelFromStreamRecordsFunction` used in the background emits a `DataStream` with timestamps and watermarks in order to test long running windows in the matter of a few seconds. 

To use this feature create `EventTimeInput` using the [`EventTimeInputBuilder`](/ottogroup/flink-spector/blob/master/flinkspector-datastream/src/main/java/org/flinkspector/datastream/input/EventTimeInputBuilder.java):
```java
EventTimeInput<Tuple2<Integer, String>> etInput =
		EventTimeInputBuilder.startWith(Tuple2.of(1, "fritz"))
				.emit(Tuple2.of(1, "hans"), after(15, seconds))
				.emit(Tuple2.of(1, "heidi"), before(5, seconds))
				.emit(Tuple2.of(3, "peter"), after(20, seconds), times(10))
				.repeatAll(after(10, seconds), times(1))
				.close();

```
* `.startWith(record)` provides you with an instance of `EventTimeInputBuilder` that has the generic type of the passed record.

* `.emit(record, TimeSpan span)` adds a record to the list of input with a time gap between the previous record and this record, represented by `TimeSpan`. You can use `After` and `Before` where `Before` subtracts from the timestamp the previous record has. The records will be emitted in the order they're added to the input. **Using `Before` will create input with not continuously rising timestamps**. However the framework will calculate and emit ideal watermarks in this case. 

* `.emit(record, TimeSpan span, int times)` adds the record a number of times to the end of the input. With the `TimeSpan` between each repetition. 

* `.repeatAll(int, TimeSpan span)` repeats all records, added to the input up to this point, a number of times. `TimeSpan` defines the gap between each repetition of the whole input. The relative time span between the records already defined will be kept.

`EventTimeInput` is used in the same way `Input` is used:
```java
DataStream<Tuple2<String,Integer>> dataStream = createTestDataStream(etInput);
```
Fluent definition of a `DataStream` with event time:
```java
DataStream<Tuple2<Integer, String>> testStream =
		createTimedTestStreamWith(Tuple2.of(1, "fritz"))
			.emit(Tuple2.of(1, "hans"), after(15, seconds))
			.emit(Tuple2.of(1, "heidi"), before(5, seconds))
			.emit(Tuple2.of(3, "peter"), after(20, seconds), times(10))
			.repeatAll(after(10, seconds), times(1))
			.close();
```
