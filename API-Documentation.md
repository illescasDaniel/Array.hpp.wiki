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
`public template<typename Container>`  <br/>`inline  Array(const Container & elements)` | 
`public template<typename Container>`  <br/>`inline  Array(Container && elements)` | 
`public inline  Array(std::initializer_list< Type > elements)` | 
`public inline  explicit Array(const `[`Array`](#classevt_1_1_array)` & otherArray)` | 
`public inline  explicit Array(`[`Array`](#classevt_1_1_array)` && otherArray)` | 
`public inline std::size_t size() const` | 
`public inline std::size_t count() const` | 
`public inline std::size_t capacity() const` | 
`public inline void insertAt(const Type * position,const Type & newElement)` | 
`public inline void insertAt(const Type * position,Type && newElement)` | 
`public inline void insert(const Type & newElement,const std::size_t index)` | 
`public inline void insert(Type && newElement,const std::size_t index)` | 
`public inline void assignRange(std::size_t first,std::size_t last)` | 
`public inline void append(const Type & newElement)` | 
`public inline void append(Type && newElement)` | 
`public inline void append(std::initializer_list< Type > newElements)` | 
`public inline void appendElements(std::initializer_list< Type > newElements)` | 
`public template<typename Container>`  <br/>`inline void appendElements(const Container & newElements)` | 
`public template<typename Container>`  <br/>`inline void appendElements(Container && newElements)` | 
`public inline void reserve(const std::size_t newSize)` | Only reserves new memory if the new size if bigger than the array capacity.
`public inline void resize(std::size_t newSize)` | Only reserves new memory if the new size if smaller than the array count.
`public inline bool shrink()` | 
`public inline void clear()` | 
`public inline void removeAll(const bool keepCapacity)` | 
`public inline void removeAt(const std::size_t index,const bool shrinkIfEmpty)` | 
`public inline void removeLast(const bool shrinkIfEmpty)` | 
`public inline void removeFirst(const bool shrinkIfEmpty)` | 
`public inline void removeSubrange(const std::size_t startPosition,const std::size_t endPosition,bool lessEqual)` | 
`public inline void removeSubrange(std::initializer_list< int > position,bool lessEqual)` | 
`public inline void swap(`[`Array`](#classevt_1_1_array)` & otherArray)` | 
`public template<typename Container>`  <br/>`inline void swap(Container & container)` | 
`public inline bool contains(const Type & element) const` | 
`public inline bool isEmpty() const` | 
`public inline std::string toString() const` | 
`public inline Type & operator*() const` | 
`public inline Type & operator[](const std::size_t index)` | 
`public inline Type & operator[](const std::size_t index) const` | 
`public template<typename Container>`  <br/>`inline `[`Array`](#classevt_1_1_array)` & operator-=(const Container & newElements)` | 
`public inline `[`Array`](#classevt_1_1_array)` & operator-=(std::initializer_list< Type > newElements)` | 
`public template<typename Container>`  <br/>`inline `[`Array`](#classevt_1_1_array)` operator-(const Container & newElements) const` | 
`public template<typename Container>`  <br/>`inline `[`Array`](#classevt_1_1_array)` operator+(const Container & newElements) const` | 
`public template<typename Container>`  <br/>`inline `[`Array`](#classevt_1_1_array)` & operator+=(const Container & newElements)` | 
`public template<typename Container>`  <br/>`inline `[`Array`](#classevt_1_1_array)` & operator+=(Container && newElements)` | 
`public inline `[`Array`](#classevt_1_1_array)` & operator+=(std::initializer_list< Type > newElements)` | 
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
`public inline Type & first() const` | 
`public inline Type & last() const` | 
