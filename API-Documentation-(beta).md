# namespace `evt`



## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`evt::Array`](#classevt_1_1_array)    | 
# class `evt::Array`






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  Array()` | 
`public inline  Array(InitializerList elements)` | 
`public inline  Array(const `[`Array`](#classevt_1_1_array)` & otherArray)` | 
`public inline  Array(`[`Array`](#classevt_1_1_array)` && otherArray)` | 
`public template<typename Container>`  <br/>`inline  Array(const Container & elements)` | 
`public template<typename Container>`  <br/>`inline  Array(Container && elements)` | 
`public inline sizeType size() const` | 
`public inline sizeType count() const` | 
`public inline sizeType capacity() const` | 
`public inline bool isEmpty() const` | 
`public inline void insertAt(const Type * position,const Type & newElement)` | 
`public inline void insertAt(const Type * position,Type && newElement)` | 
`public inline void insert(const Type & newElement,const sizeType index)` | 
`public inline void insert(Type && newElement,const sizeType index)` | 
`public inline void assignRange(sizeType first,sizeType last)` | Replaces the contents with copies of those in the range.
`public inline void append(const Type & newElement)` | 
`public inline void append(Type && newElement)` | 
`public inline void append(InitializerList newElements)` | 
`public inline void appendElements(InitializerList newElements)` | 
`public template<typename Container>`  <br/>`inline void appendElements(const Container & newElements)` | 
`public template<typename Container>`  <br/>`inline void appendElements(Container && newElements)` | 
`public inline void reserve(const sizeType newSize)` | Only reserves new memory if the new size if bigger than the array capacity.
`public inline void resize(sizeType newSize)` | Only reserves new memory if the new size if smaller than the array count.
`public inline bool shrink()` | Requests the removal of unused capacity. The new capacity will be the number of elements (count)
`public inline void clear()` | Removes all elements in array, count will be 0, capacity won't be affected.
`public inline void removeAll(const bool keepCapacity)` | Removes all elements in array, capacity will be 1 if desired.
`public inline void removeAt(const sizeType index,const bool shrinkIfEmpty)` | 
`public inline void removeLast(const bool shrinkIfEmpty)` | 
`public inline void removeFirst(const bool shrinkIfEmpty)` | 
`public inline void removeSubrange(const sizeType startPosition,const sizeType endPosition,bool lessEqual)` | 
`public inline void removeSubrange(std::initializer_list< int > position,bool lessEqual)` | 
`public inline void swap(`[`Array`](#classevt_1_1_array)` & otherArray)` | 
`public template<typename Container>`  <br/>`inline void swap(Container & container)` | 
`public inline bool contains(const Type & element) const` | 
`public inline std::string toString() const` | 
`public template<typename Container>`  <br/>`inline bool equal(const Container & elements) const` | 
`public inline bool equal(InitializerList elements) const` | 
`public inline Type * operator*() const` | Returns the pointer of the array.
`public inline Type & operator[](const sizeType index)` | 
`public inline const Type & operator[](const sizeType index) const` | 
`public template<typename Container>`  <br/>`inline `[`Array`](#classevt_1_1_array)` & operator-=(const Container & newElements)` | Removes a subrange of elements.
`public inline `[`Array`](#classevt_1_1_array)` & operator-=(InitializerList newElements)` | 
`public template<typename Container>`  <br/>`inline `[`Array`](#classevt_1_1_array)` operator-(const Container & newElements) const` | Returns a subrange of elements.
`public template<typename Container>`  <br/>`inline `[`Array`](#classevt_1_1_array)` operator+(const Container & newElements) const` | 
`public template<typename Container>`  <br/>`inline `[`Array`](#classevt_1_1_array)` & operator+=(const Container & newElements)` | 
`public template<typename Container>`  <br/>`inline `[`Array`](#classevt_1_1_array)` & operator+=(Container && newElements)` | 
`public inline `[`Array`](#classevt_1_1_array)` & operator+=(InitializerList newElements)` | 
`public template<typename Container>`  <br/>`inline bool operator==(const Container & elements) const` | 
`public template<typename Container>`  <br/>`inline bool operator!=(const Container & elements) const` | 
`public template<typename Container>`  <br/>`inline bool operator<(const Container & elements)` | 
`public template<typename Container>`  <br/>`inline bool operator<=(const Container & elements)` | 
`public template<typename Container>`  <br/>`inline bool operator>(const Container & elements)` | 
`public template<typename Container>`  <br/>`inline bool operator>=(const Container & elements)` | 
`public inline `[`Array`](#classevt_1_1_array)` & operator=(const `[`Array`](#classevt_1_1_array)` & otherArray)` | 
`public inline `[`Array`](#classevt_1_1_array)` & operator=(`[`Array`](#classevt_1_1_array)` && otherArray)` | 
`public inline void shuffle()` | 
`public inline `[`Array`](#classevt_1_1_array)` shuffled() const` | 
`public inline void sort(std::function< bool(Type &, Type &)> compareFunction)` | 
`public inline `[`Array`](#classevt_1_1_array)` sorted(std::function< bool(Type &, Type &)> compareFunction) const` | 
`public inline Type * begin() const` | 
`public inline Type * end() const` | 
`public inline Type & first()` | 
`public inline Type & last()` | 
`public inline const Type & first() const` | 
`public inline const Type & last() const` | 