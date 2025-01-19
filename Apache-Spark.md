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
# Architektura
![arch](https://github.com/rlip/java/blob/master/images/spark-architecture.png)