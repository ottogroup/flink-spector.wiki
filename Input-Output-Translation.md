##Input translation
In some cases it can be too much hassle to define the actual input of the data flow you're testing:
```java
Input<String> input = InputBuilder
		.startWith("{ \"name\":\"hans\", \"age\":\"65\", \"ts\":12, \"id\":\"joto12345\" }")
		.emit(\"{ \"name\":\"fritz\", \"age\":\"12\", \"ts\":12, \"id\":\"joto12345\" }")
		.emit(\"{ \"name\":\"rose\", \"age\":\"21\", \"ts\":12, \"id\":\"joto12345\" }")
		.emit(\"{ \"name\":\"samanta\", \"age\":\"45\", \"ts\":12, \"id\":\"joto12345\" }");
```
In this example the logic of your dataflow only works with the values of name and age. The rest is kept for later stages of processing.

Specifying an `InputTranslator` lets you build your input in another form:
```java
class TupleToJsonString 
	extends InputTranslator<Tuple2<String, Integer>, String> {

	public TupleToJsonString(Input<Tuple2<String, Integer>> input) {
		super(input);
	}

	@Override
	protected String translate(Tuple2<String, Integer> elem) {
		return "{ \"name\":\"" +
				elem.f0 +
				"\", \"age\":" +
				elem.f1 +
				", \"ts\":12, \"id\":\"joto12345\"}";
	}
}
```
Using the translator:
```java
Input<Tuple2<String,Integer>> input = InputBuilder
		.startWith(Tuple2.of("hans",65))
		.emit(Tuple2.of("fritz",12))
		.emit(Tuple2.of("rose",21))
		.emit(Tuple2.of("samanta", 45));

Input<String> translatedInput = new TupleToJsonString(input);
```
Now test cases for your data flow are easier to setup allowing you to write more and smaller tests for corner cases. 

##Output translation
You can apply the same logic to output of your dataflow. But not the actual output gets converted, instead the `OutputVerifier` or `Matcher` works with another type.

