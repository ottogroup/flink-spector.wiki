If you'd like to add functionality to the framework there are some good places to start.

## Providing input
You use existing any existing `InputFormat` or `SourceFunction`, or write your own, to feed data flows with input.
But if you just like to create a new way of defining a list of input records,
implement the [`Input`](https://github.com/ottogroup/flink-spector/blob/master/flinkspector-core/src/main/java/org/flinkspector/core/input/Input.java) or [`EventTimeInput`](https://github.com/ottogroup/flink-spector/blob/master/flinkspector-datastream/src/main/java/org/flinkspector/datastream/input/EventTimeInput.java) interface. 

## Verification of output
The output of data flows is verified by implementing an [`OutputVerifier`](https://github.com/ottogroup/flink-spector/blob/master/flinkspector-core/src/main/java/org/flinkspector/core/runtime/OutputVerifier.java).
If you just wan't to verify the output once at the end, extend: [`SimpleOutputVerifier`](https://github.com/ottogroup/flink-spector/blob/master/flinkspector-core/src/main/java/org/flinkspector/core/runtime/SimpleOutputVerifier.java):
```java
class Verifier<String> extends SimpleOutputVerifier<String> {
	@Override
	public void verify(List<String> output) throws Exception {
        	if(!output.contains("cheese")) 
                     throw new AssertionError("there's no cheese!");
	}      
}
```

## Finish triggers
Write a custom [`VerifyFinishedTrigger`](https://github.com/ottogroup/flink-spector/blob/master/flinkspector-core/src/main/java/org/flinkspector/core/trigger/VerifyFinishedTrigger.java) to provide a new condition for finishing a verification early.