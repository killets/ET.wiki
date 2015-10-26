https://uva.onlinejudge.org/external/3/369.html

[segmented_sieve](http://primesieve.org/segmented_sieve.html)

(http://www.wolframalpha.com/input/?i=%283%5E560%29+mod+561)

### W1-Assignment Percolation

>No, you just check the index for the root of the virtual top. If it's true then the top and bottom are connected and it percolates.

>8.25 N^2 + 0.00 N + 208.00

>Kevin Yarosh· 3 days ago 
It took me a loooong time, but I was finally able to get Percolation.java working such that it handles backwash and only uses 1 N-by-N 2D byte array and 1 UF object (as well as 1 boolean value for caching the percolation state and 3 integers for code readability).  I'm using a virtual top and bottom node to determine percolation, but to determine whether a site is full, I used a recursive backFill() method in open().

>I'm curious to know what the BitSet implementation looks like, since I'm not sure I want to invest the time it would take to make it work out myself. =P I'm still getting re-accustomed to Java.

>Estimated memory for mine:
>9.00 N^2 + 32.00 N + 176.00

    Here are the timings as well:
                                                 2 * connected()
                 N   seconds       union()              + find()        constructor
    ---------------------------------------------------------------------------------------------
    => passed        8     0.00           66                    88                   1         
    => passed       32     0.01          760                  1228                   1         
    => passed      128     0.04        11294                 19174                   1         
    => passed      512     0.23       185343                311580                   1         
    => passed     1024     0.21       728916               1236128                   1         
    ==> 5/5 tests passed


>Chang He· 3 days ago 
Hi Rafael,
My approach, I think, is similar to yours. I use a WeightedQuickUnionUF instance and two arrays. However, I use one of the boolean array to directly store whether the site is connected to the top virtual node (rather than to bottom node) and use that array to back up isFull method. I think I use the way similar to yours to recursively propagate connectivity. Actually, I later found that in this way I could even eliminate the WeightedQuickUnionUF instance, and only use two boolean array, since I can use the last element of the "fullness" array to store whether the virtual bottom node is connected.

* 1st approach: use 2 weightedUF instances.
* 2nd approach: use 1 weightedUF instance(N*N+1) + 1 N*N array to store the information of bottom connectedness+ 1 percolation status. Everytime open a site, find neighbor's root, union the new site with its opened neighbor, do this four times, and finally update the root's status byte in 1-D array, also check and update the percolation flag. IsPercolation returns the reading result of percolation flag.  
* 3rd approach: instead do the operation of checking connected status, IsPercolation method will check the virtual top's root(using find() method) about the 1-D array bottom connectedness.
* 4th approach: use multiple virtual bottom point(N/2 max), if a new opened site is connected to both the vn and virtual top, then connect vn with virtual top.

  [REF](https://www.cs.princeton.edu/courses/archive/fall10/cos226/precepts/15UnionFind-Tarjan.pdf)

* Update: 2 July

  Estimated student memory = 10.00 N^2 + 32.00 N + 208.00  (R^2 = 1.000)

### W1-Interview Question 3

**Successor with delete:** Given a set of N integers S={0,1,...,N−1} and a sequence of requests of the following form:

* Remove x from S

* Find the successor of x: the smallest y in S such that y≥x.

design a data type so that all operations (except construction) should take logarithmic time or better.

Question Explanation

Hint: use the modification of the union-find data discussed in the previous question.

***

    Initialization: 0, 1, 2,..N-1, every node is alone(root is itself) and

                    has a successor data record. 

                 int [] id; //father or root, id[i]=i;
                 int [] suc;//successor, suc[i]=i+1;
 
     Delete i: union(i, suc[i]);
     Find successor: return root(suc[i]);

     Eg: 0 2 3 4 5
       
       /

     1 (deleted)

     Find successor(0)= root(suc[0])=root(1)=2;
 
* Ref:[blog](http://tech-wonderland.net/blog/interview-questions-successor-with-delete.html)

       > The algorithm to solve the problem is to use union-find with path compression only 

       > (i.e., do not use weighted quick union). (IT USES QU+path compression!)

* Updated: we can use weighted union-find, and return max in component. This will also decrease the running time to logarithmic. Then the Find = return max[suc[i]];
     
        max[]: keep track max number in component. 

        int max=0;

        while[i!=id[i]]{

        if(id[i]>max)max=id[i];

        i=id[i];

        } 
    