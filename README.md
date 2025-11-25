# odin-hashmap

This repository presents an answer to the [Project: HashMap](https://www.theodinproject.com/lessons/javascript-hashmap) task to implement the hashmap (hash table) data structure using JavaScript. The hash function used in this implementation was suggested by the curriculum:
```js
function hash(key, currentCapacity) { 
    let hashCode = 0;
    const primeNumber = 31;
    for (let i = 0; i < key.length; i++) {
      hashCode = (primeNumber * hashCode + key.charCodeAt(i)) % currentCapacity;
    }
    return hashCode;
  }
```
1) The `hash` function allows the given `key` equally likely to hash into any of the [0, `currentCapacity`] hashes.
2) The hash table implementetion utilises *collision resolution by chaining*, that is the value assigned for each key is a linked list that contains all (`key`, `value`) pairs with distinct keys for which the hash is the same.

Both of the described points combined allow for the searching on the hash table to be performed in constant time $$O(1)$$, with load factor affecting the running time by a constant.

The full code snippet implementing the data structure is presented below.
> [!NOTE]
> The implementation utilises the [previously implemented linked list data structure](https://github.com/bulkassi/odin-linked-lists).
```js
function createHashMap() {
  const loadFactor = 0.75;
  let capacity = 16;
  
  const pairToStr = ({key, value}) => `${key} - ${value}`;
  let buckets = Array.from({ length: capacity }, () => createLinkedList(pairToStr));
  let keysCount = 0; // Track the number of unique key-value pairs
  
  function hash(key, currentCapacity) { 
    let hashCode = 0;
    const primeNumber = 31;
    for (let i = 0; i < key.length; i++) {
      hashCode = (primeNumber * hashCode + key.charCodeAt(i)) % currentCapacity;
    }
    return hashCode;
  }
  
  function resize() {
    let newBuckets = Array.from({ length: 2 * capacity }, () => createLinkedList(pairToStr));
    const newCapacity = newBuckets.length; 

    buckets.forEach((bucket) => {
      let currentNode = bucket.getHead();
      while (currentNode !== null) {
        const { key, value } = currentNode.value; 
        const newIndex = hash(key, newCapacity); 
        newBuckets[newIndex].append({ key, value });
        
        currentNode = currentNode.next;
      }
    });
    
    // Update
    buckets = newBuckets;
    capacity = newCapacity;
  }
  
  function set(key, value) {
    if (keysCount + (!has(key)) > loadFactor * capacity) {
      console.log('Resizing...')
      resize();
    }
    
    const index = hash(key, capacity); 
    const bucketList = buckets[index];

    let currentNode = bucketList.find({ key, value });
    if (currentNode !== null) { // Found existing key
      currentNode.value.value = value;
    }
    else { // Key not found, proceed to add
      bucketList.append({ key, value });
      keysCount++; 
    }
  }
  
  function get(key) {
    const bucket = buckets[hash(key, capacity)];
    let currentNode = bucket.getHead();
    
    while (currentNode !== null) {
      if (currentNode.value.key === key) {
        return currentNode.value.value;
      }
      currentNode = currentNode.next;
    }
    
    return null;
  }
  
  function has(key) {
    const bucket = buckets[hash(key, capacity)];
    let currentNode = bucket.getHead();
    
    while (currentNode !== null) {
      if (currentNode.value.key === key) {
        return true;
      }
      currentNode = currentNode.next;
    }
    
    return false;
  }
  
  function remove(key) {
    const bucket = buckets[hash(key, capacity)];
    let currentNode = bucket.getHead();
    let index = 0;
    
    while (currentNode !== null) {
      if (currentNode.value.key === key) {
        bucket.removeAt(index);
        keysCount--;
        return true;
      }
      
      index++;
      currentNode = currentNode.next;
    }
    
    return false;
  }
  
  function length() {
    return keysCount;
  }
  
  function clear() {
    capacity = 16;
    buckets = Array.from({ length: capacity }, () => createLinkedList(pairToStr));
  }
  
  function keys() {
    return buckets.reduce(function(accum, bucket) {
      let currentNode = bucket.getHead();
      
      while (currentNode !== null) {
        accum.push(currentNode.value.key);
        currentNode = currentNode.next;
      }
      
      return accum;
    }, [])
  }
  
  function values() {
    return buckets.reduce(function(accum, bucket) {
      let currentNode = bucket.getHead();
      
      while (currentNode !== null) {
        accum.push(currentNode.value.value);
        currentNode = currentNode.next;
      }
      
      return accum;
    }, [])
  }
  
  function entries() {
    return buckets.reduce(function(accum, bucket) {
      let currentNode = bucket.getHead();
      
      while (currentNode !== null) {
        accum.push([ currentNode.value.key, currentNode.value.value ]);
        currentNode = currentNode.next;
      }
      
      return accum;
    }, [])
  }

  return {
    set,
    get,
    has,
    remove,
    length,
    clear,
    keys,
    values,
    entries,
    getCapacity: () => capacity,
  }
}

```
