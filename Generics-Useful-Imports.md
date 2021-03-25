# Useful Imports (with most common uses)

## Arrays -> java.util.Arrays 
- use Arrays.sort to sort the primitive array after importing Arrays
- use Arrays.asList(arrayName).stream() #convert array to a list before you can create stream. 

## ArrayList -> java.util.ArrayList
- creates a mutable list of type E, common functions are add, get, remove, forEach, etc...
- can be used with Comparator as well with method -> void sort(Comparator<? super E> c)

## Comparable -> java.util.Comparable
- override compareTo(method in Comparable), to affect the way items are sorted

## Collections -> java.util.Collections
- used to implement Collections.sort methods to sort

## HashMap -> java.util.HashMap
## Map -> java.util.Map
- acts like a dictionary in python
- put method to put items in dictionary, get method to get value of a certain key
- Try to use map interface when creating hashmaps, to enable flexible switching between maps in a code

## function -> java.util.function
- Predicate, Consumer, BiFunction (help to add on!!)

## PriorityQueue -> java.util.PriorityQueue
- creates a queue of type E objects where you can use add, remove, or poll(removes and returns highest priority item) methods
- can be used with Comparator as well, to make elements order w.r.t. the comparator passed in


Note: Please help to add more useful imports or correct any mistakes :)