###Simple List
[Eclipse setup](http://max.berger.name.s3-website-us-east-1.amazonaws.com/howto/cdt/ar01s04.html)

[delete duplicate from vector](http://stackoverflow.com/questions/1041620/whats-the-most-efficient-way-to-erase-duplicates-and-sort-a-vector)

###A little detailed
1.[typecasting](http://www.cplusplus.com/doc/tutorial/typecasting/)
***
2.[quickSort](http://algs4.cs.princeton.edu/23quicksort/QuickBars.java.html) [combo](https://megocode3.wordpress.com/2008/01/28/8/)
    pivot划分medianof3优于random,因为前者能保证每次都取pivot在中间，而不是两端；另外，链接中双指针的用法值得注意，i<=hi, 而j  不用写j>=lo,特别注意的是划分时优先，左边<=，右边>, 这样j就不可能越过lo首位的pivot, 也就不会出现j--直到负数越界的情况，这个负数完全不在[lo, hi]范围内,传到下一个递归中，会乱套，导致程序崩溃。
***
3.[read from file](http://www.cplusplus.com/doc/tutorial/files/), #include fstream 使用ifstream, getline, while(read>>a)此类
***

4.[clock-vs-time-in-c++] (http://stackoverflow.com/questions/12231166/timing-algorithm-clock-vs-time-in-c)
***
5.[stanford link list problems](http://cslibrary.stanford.edu/105/LinkedListProblems.pdf)
***
6.[int to string: std::to_string(), #include string](http://en.cppreference.com/w/cpp/string/basic_string/to_string)
***
7.[binary search, lo<=hi, hi=mid-1; lo=mid+1](https://www.topcoder.com/community/data-science/data-science-tutorials/binary-search/)
***
8.[is_sorted(.begin(),.end())](http://www.cplusplus.com/reference/algorithm/is_sorted/)
***
9.[memcpy(a,tmp,used x sizeof(int)); n x SIZEOF(INT)](http://www.cplusplus.com/reference/cstring/memcpy/)
***
10.[newed item initial value: use() or for to init](https://leetcode.com/submissions/detail/43299258/) `new bool [size] (); wsk = new unsigned int;      // default initialized (ie nothing happens)
wsk = new unsigned int();    // zero    initialized (ie set to 0) `
***
11.[string default size] string s(10,'a');
***
12.[string substr] s.substr(1); s.substr(pos, len);
***
13.[array initialization](http://stackoverflow.com/questions/1065774/c-c-initialization-of-a-normal-array-with-one-default-value) int hash[256] = {-1}; initializes the 0th elem to -1 and the rest to 0. Use a loop. Or std::fill_n(array, 256, -1);
***
14.[int isalnum( int c )](http://www.cplusplus.com/reference/cctype/isalnum/) 判断是否是字母或数字
***
15.[int toupper ( int c )](http://www.cplusplus.com/reference/cctype/toupper/) 不是小写字母则不变，Convert lowercase letter to uppercase
***
16.[ for(i=0, j=0; i<v1.size(), j<v2.size(); i++, j++)]错误的条件判断，应该用&&连接
***
17.#include <string> std::string s = std::to_string(42);
***
