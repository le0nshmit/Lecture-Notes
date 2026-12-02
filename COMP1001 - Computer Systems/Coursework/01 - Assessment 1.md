

**1)**


Formulas:

A [ i ] + 1 
C [ i ] * 2 + 1
( A [ i ] + C [i] ) / 3


Program:

```
Loop 0-9 (10 times) 

	Input into array b the sum of all formulas
	
Return
```


C: 

```
#include <stdio.h>

int main(){
    unsigned int i, B[10], A[10]={2,2,3,1,7,5,0,8,9,2}, C[10]={1,3,2,5,4,6,0,4,5,8};

    for (i=0; i<10; i++){
     B[i] = (A[i]+1) + (C[i]*2+1) + (A[i]+C[i])/3;
    } 
    
    return 0;
}

```