/*# determining-the-type-of-Integer-*/
#include <stdio.h>
int main() {
    int p;
    printf("enter an integer:",p);
    scanf("%d", &p);
    if (p<0 && p%2==0) {
        printf("negative even\n");
    }
    else if (p>0 && p%2==0) {
        printf("positive even\n");    }
    else if (p>0 && p%2!=0 ) {
        printf("positive odd\n");
    }
    else if (p<0 && p%2!=0) {
        printf("negative odd\n");
    
    }
    else { 
        printf("zero");
    
    }
    return 0;
}
