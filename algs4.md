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
    