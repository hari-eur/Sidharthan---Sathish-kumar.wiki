Hi @sidharth,

Please download the Virtual Box application(Linux OS) and Just see the basic linux commands, How it is used.

1. Find a number to check armstrong or not
2. Set , Clear and Toggle a 16 bit number using Bitwise operator.
3. By using Ternary Operator, Check the given number is ODD or EVEN.

ANSWERS:

1) 
#include <stdio.h>
int main()
{
    int num,rem,sum = 0,temp;
    scanf("%d",&num);
    temp = num;
    while(num > 0 ){
        rem = num%10;
        sum = sum + (rem*rem*rem) ;
        num = num/10;
    }
    if(temp == sum){
        printf("The given number is armstrong number");
    }
    else{
        printf("The given number is not a armstrong number");
    }
    return 0;
}

2)
//Referred geeks for geeks for this question alone//

#include <stdio.h>
  
int setBit(int n, int k)
{
    return (n | (1 << (k - 1)));
}
  
int clearBit(int n, int k)
{
    return (n & (~(1 << (k - 1))));
}
  
int toggleBit(int n, int k)
{
    return (n ^ (1 << (k - 1)));
}
  
int main()
{
    int n = 5, k = 1;
  
    printf("%d with %d-th bit Set: %d\n",n, k, setBit(n, k));
    printf("%d with %d-th bit Cleared: %d\n",n, k, clearBit(n, k));
    printf("%d with %d-th bit Toggled: %d\n",n, k, toggleBit(n, k));
    return 0;
}

3)
#include <stdio.h>
  
int main(){
    int num;
    scanf("%d",&num);
    (num % 2 == 0) ? printf("number is even") : printf("number is odd");
    return 0;
}