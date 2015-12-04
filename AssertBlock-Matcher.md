`AssertBlock` lets you build a matcher, querying tupled output on value basis:
```java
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
                                                          "timestamp")


```
