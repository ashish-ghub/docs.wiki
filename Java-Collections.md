``## hashtable-vs-hashmap-vs-concurrenthashmap
https://medium.com/@mr.anmolsehgal/hashtable-vs-hashmap-vs-concurrenthashmap-4aa0ff1eecc4

## java-hashmap-internal-implementation
https://medium.com/@mr.anmolsehgal/java-hashmap-internal-implementation-21597e1efec3

## concurrenthashmap-internal-working-in-java
https://medium.com/@mr.anmolsehgal/concurrenthashmap-internal-working-in-java-b2a1a48c7289

## concurrenthashmap details
https://medium.com/@itsromiljain/curious-case-of-concurrenthashmap-90249632d335

## ConcurrentHashMap isn't always enough
https://dzone.com/articles/concurrenthashmap-isnt-always-enough

### Issue : Race condition when 2 threads try it 

     private Map<String, Object> theMap = new ConcurrentHashMap<>();
	public Object getOrCreate(String key) {
		Object value = theMap.get(key);
		if (value == null) {
			value = new Object();
			theMap.put(key, value);
		}
		return value;
	}



### solution 1: not good

    public synchronized Object getOrCreate(String key) {
		Object value = theMap.get(key);
		if (value == null) {
			value = new Object();
			theMap.put(key, value);
		}
		return value;
    }


### solution 2 : Good

A much better approach should be using Java 8  Map's  computeIfAbsent(K key, Function mappingFunction), which, in  ConcurrentHashMap's implementation runs atomically:

	private Map<String, Object> theMap = new ConcurrentHashMap<>();

	public Object getOrCreate(String key) {
		return theMap.computeIfAbsent(key, k -> new Object());
	}


The atomicity of  computeIfAbsent(..) assures that only one new  Object will be created and put into theMap, and it'll be the exact same instance of  Object that will be returned to all threads calling the  getOrCreate function.
Here, not only the code is correct, it's also cleaner and much shorter. 




 	            ArrayList	                       CopyOnWriteArrayList

Synchronized	    ArrayList is not synchronized.	CopyOnWriteArrayList is synchronized.
Thread Safe	    ArrayList is not thread safe.	CopyOnWriteArrayList is thread safe.

Iterator type	    ArrayList iterator is fail-fast and ArrayList throws ConcurrentModificationException if concurrent modification happens during 
                     iteration.CopyOnWriteArrayList is fail-safe and it will never throw ConcurrentModificationException during iteration. The reason 
                     behind the it that CopyOnWriteArrayList creates a new arraylist every time it is modified.

Remove Opearation   ArrayList iterator supports removal of element during iteration.	CopyOnWriteArrayList.remove() method throws exception if 
                                                                                                 elements are tried to be removed during iteration.

Performance	      ArrayList is faster.	CopyOnWriteArrayList is slower than ArrayList.
Since Java Version	1.2	                                    1.5