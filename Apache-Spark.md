```
//local[2] - 2 cors in local machine
//local[*] all available cors
//local - 1 core
SparkConf conf = new SparkConf().setAppName("airports").setMaster("local[2]"); 
JavaSparkContext sc = new JavaSparkContext(conf);
JavaRDD<String> airports = sc.textFile("in/airports.text");
JavaRDD<String> airportsInUSA = airports.filter(line -> Float.valueOf(line.split(Utils.COMMA_DELIMITER)[6]) > 40);
JavaRDD<String> airportsNameAndCityNames = airportsInUSA.map(line -> {
                    String[] splits = line.split(Utils.COMMA_DELIMITER);
                    return StringUtils.join(new String[]{splits[1], splits[6]}, ",");
                }
        );
airportsNameAndCityNames.saveAsTextFile("out/airports_by_latitude.text");
```
# Transformations
zwracają nowy RDD - jak map czy filer

# Actions
Operacje zwracające rezultat
- collect
nie można użyć na dużych kolekcjach bo wszystko musi się zmieścić w pamięci
- count, cloutByValue
- take - zwraca tylko określoną liczbę elementów z przodu
- saveAsTextFile - może zapisać też w AMAZON S3
- reduce - z 2 elementów zwraca 1

# caching and persistance
jak używamy danego rdd wiele razy
```
        Logger.getLogger("org").setLevel(Level.ERROR);
        SparkConf conf = new SparkConf().setAppName("reduce").setMaster("local[*]");
        JavaSparkContext sc = new JavaSparkContext(conf);

        List<Integer> inputIntegers = Arrays.asList(1, 2, 3, 4, 5);
        JavaRDD<Integer> integerRdd = sc.parallelize(inputIntegers);
        integerRdd.persist(StorageLevel.MEMORY_ONLY()); jest więcej możliwości
        integerRdd.reduce((x, y) -> x * y);
        integerRdd.count();
```
# innerJoin, leftOuterJoin, lightOuterJoin, rightOuterJoin, fullOuterJoin

# Architektura
![arch](https://github.com/rlip/java/blob/master/images/spark-architecture.png)

# Komponenty
- Spark Streaming
- Spark SQL
- Spark MLlib
- GraphX

# Accumulators
Zmienne służace zliczaniu czegoś podczas procesu
```java
 Logger.getLogger("org").setLevel(Level.ERROR);
        SparkConf conf = new SparkConf().setAppName("StackOverFlowSurvey").setMaster("local[1]");

        SparkContext sparkContext = new SparkContext(conf);
        JavaSparkContext javaSparkContext = new JavaSparkContext(sparkContext);

        final LongAccumulator total = new LongAccumulator();
        final LongAccumulator missingSalaryMidPoint = new LongAccumulator();

        total.register(sparkContext, Option.apply("total"), false);
        missingSalaryMidPoint.register(sparkContext, Option.apply("missing salary middle point"), false);

        JavaRDD<String> responseRDD = javaSparkContext.textFile("in/2016-stack-overflow-survey-responses.csv");

        JavaRDD<String> responseFromCanada = responseRDD.filter(response -> {
            String[] splits = response.split(Utils.COMMA_DELIMITER, -1);

            total.add(1);

            if (splits[14].isEmpty()) {
                missingSalaryMidPoint.add(1);
            }

            return splits[2].equals("Canada");

        });

        System.out.println("Count of responses from Canada: " + responseFromCanada.count());
        System.out.println("Total count of responses: " + total.value());
        System.out.println("Count of responses missing salary middle point: " + missingSalaryMidPoint.value());
```
# Broadcast Variables
zmienne, które bęą przekazane do każdego noda, np. kopia dużego zestawu danych. Jest to efektywniejsze niż czytanie wszystkiego od zera.