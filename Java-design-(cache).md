A builder of LoadingCache and Cache instances having any combination of the following features:

automatic loading of entries into the cache
least-recently-used eviction when a maximum size is exceeded
time-based expiration of entries, measured since last access or last write
keys automatically wrapped in weak references
values automatically wrapped in weak or soft references
notification of evicted (or otherwise removed) entries
accumulation of cache access statistics


Usage example:

    ` LoadingCache<Key, Graph> graphs = CacheBuilder.newBuilder()
       .maximumSize(10000)
       .expireAfterWrite(10, TimeUnit.MINUTES)
       .removalListener(MY_LISTENER)
       .build(
           new CacheLoader<Key, Graph>() {
             public Graph load(Key key) throws AnyException {
               return createExpensiveGraph(key);
             }
           }); `

https://guava.dev/releases/17.0/api/docs/com/google/common/cache/CacheBuilder.html



## How to write a chache implementation where keys should expired or removed after N seconds ?
https://crunchify.com/how-to-create-a-simple-in-memory-cache-in-java-lightweight-cache/ 