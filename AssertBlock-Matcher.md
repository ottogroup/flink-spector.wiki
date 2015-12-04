`AssertBlock` lets you build a matcher, querying tupled output on value basis:
```java
import static org.hamcrest.Matchers.*;
//...
OutputMatcher<Tuple2<String, Integer>> matcher =
				new AssertBlock<Tuple2<String, Integer>>("name", "age")
						.assertThat("name", isA(String.class))
						.assertThat("age", lessThan(5))
						.anyOfThem()
						.onEachRecord();
```
The first step of creating an `AssertBlock` is to name the values in the `Tuple`:
```java
new AssertBlock<Tuple5<String,String,String,Integer,Long>("id",
                                                          "name",
                                                          "type",
                                                          "count",
                                                          "timestamp");
```
Now each value in the tuple is accessible by a `String` key.
If you wan`t to reuse a mapping you can define it separately:
```java
TupleMask<Tuple3<String,String,Integer>> mask = 
		TupleMask.create("name","postcode","age");

AssertBlock.fromMask(mask);
``` 
If you don't wan't to use assertions on the whole tuple you can declare a mapping, shorter than the actual arrity of the tuple. Or ignore fields by using `ignore` or `null`:
new AssertBlock<Tuple5<String,String,String,Integer,Long>("id", "name");
After mapping the `Tuple` you can add assertions to the keys:
```java
new AssertBlock<Tuple2<String, Integer>>("name", "age")
		.assertThat("name", isA(String.class))
		.assertThat("age", lessThan(5))
```
* `.assertThat(key,matcher)` takes a `String` key and a hamcrest matcher.

You you can utilize the whole library of hamcrest matchers and it's [extensions](https://github.com/hamcrest/JavaHamcrest/wiki/Related-Projects).

The last step is specify how many matchers have to be positive for a record to pass,
and how many records have to pass to make the test successful:
```java
new AssertBlock<Tuple2<String, Integer>>("name", "age")
		.assertThat("name", isA(String.class))
		.assertThat("age", lessThan(5))
		.anyOfThem().onEachRecord();
```
`.anyOfThem()` states that at least one of the asserts have to be positive to declare a record verified. `.onEachRecord()` enforces each record produced by the output to be valid.

If no statement is made regarding the quantity of matching asserts, each specified assert has to match in order to make a record valid.
```java
new AssertBlock<Tuple2<String, Integer>>("name", "age")
		.assertThat("name", isA(String.class))
		.assertThat("age", lessThan(5))
		.onEachRecord();
```