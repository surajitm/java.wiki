## Let's think we have two set A={1,3,5,6,2,8} and B={5,7,10,11,12,6}.

## Union(A,B)={1,2,3,5,6,7,8,10,11,12}

```
Let's see how we can do it in java:
public List<Object> union(List<Object> list1,List<Object> list2){
     //There could be duplicate
     //Remove duplicate in the result so we will use set
     HashSet<Object> set=new HashSet<>(list1);
     //Union Operation
     set.addAll(list2);
     List<Objetc> list=new ArrayList<>(set);
     return list;
}

```

## Intersection(A,B)={5,6}

```
Let's do it in java:
public List<Object> intersection(List<Object> list1,List<Object> list2){
  //In intersection we get the common element
  //We can  use the list1.retainAll(list2);
   return list1; 
}
```

## Difference(A,B)={1,3,2,8}

```
Let's do it in java:
public List<Object> diff(List<object> list1,List<Object> list2){
    //Remove all element which are present in the list2 for list1.
     list1.removeAll(list2);
    return list1;
}
```

