`ExpectedOutput` lets you define a set of expected records:
```java
ExpectedOutput<Tuple2<String, Integer>> expectedOutput = ExpectedOutput
			.create(Tuple2.of("test", 1))
			.expect(Tuple2.of("why", 2))
			.expect(Tuple2.of("not", 3));
```
By default this just expects your output to contain these records.