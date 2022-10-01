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

##Hashing

https://www.baeldung.com/cs/hashing


### Issue : Race condition when 2 threads try it 
class A {

     private Map<String, Object> theMap = new ConcurrentHashMap<>();
	public Object getOrCreate(String key) {
		Object value = theMap.get(key);
		if (value == null) {
			value = new Object();
			theMap.put(key, value);
		}
		return value;
	}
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


### ArrayList Vs CopyOnWriteArray 

Both ArrayList and CopyOnWriteArray implement List interface. But There are lots of differences between ArrayList and CopyOnWriteArrayList:

1. CopyOnWriteArrayList creates a Cloned copy of underlying ArrayList, for every update operation at certain point both will synchronized automatically which is takes care by JVM. Therefore there is no effect for threads which are performing read operation. Therefore thread-safety is not there in ArrayList whereas CopyOnWriteArrayList is thread-safe.

1. While Iterating ArrayList object by one thread if other thread try to do modification then we will get Runt-time exception saying ConcurrentModificationException. Where as We won’t get any Exception in the case of CopyOnWriteArrayList.

1. ArrayList is introduced in JDK 1.2 whereas CopyOnWriteArrayList is introduced by SUN people in JDK 1.5.

1. Iterator of ArrayList can perform remove operation while iteration. But Iterator of CopyOnWriteArrayList cant perform remove operation while iteration, otherwise it will throw run-time exception UnsupportedOperationException.

Below is the implementation of this point.


// Java program to illustrate ArrayList 

import java.util.*; 

class CopyDemo 
{ 

    public static void main(String[] args)  
    { 
        ArrayList l = new ArrayList(); 
        l.add("A"); 
        l.add("B"); 
        l.add("C"); 
        Iterator itr = l.iterator(); 
          
        while (itr.hasNext())  
        { 
            String s = (String)itr.next(); 
              
            if (s.equals("B")) 
            { 
                // Can remove 
                itr.remove(); 
            } 
        } 
        System.out.println(l); 
    } 
}