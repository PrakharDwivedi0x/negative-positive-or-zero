# negative-positive-or-zero

Negative positive or zero


#include <stdio.h>

int main() {
    int x;
    printf("enter x");
    scanf("%d" ,&x);
    if ( x>0){
        printf("x is positive");
    }
   else if (x<0) {
       printf("x is negative");
   }
   else { printf("x is zero");}
    return 0;
}

