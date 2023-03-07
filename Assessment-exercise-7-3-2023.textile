1) Bank statements:
#include<stdio.h>
int main(){
    char acc_name[20];
    scanf("%s",acc_name);
    printf("enter acc name\n");
    printf("%s\n",acc_name);
    
   
        int option;
        printf("select the option");
        scanf("%d",&option);
       
        switch(option){
            case 1:
            printf("Bank name : ICICI BANK\n");
            printf("Branch name : 1234\n");
            printf("Savings : 2,00,000\n");
            printf("Current savings : 1,50,000\n");
            printf("demat : mutual fund\n");
            printf("Advantages:\n");
            printf("the interest rate is cheaper that is 3 percent\n");
            printf("The user will receive 5 times the money after 5 years\n");
            break;
            
            case 2:
            printf("Bank name : andhra BANK\n");
            printf("Branch name : 4321\n");
            printf("Savings : 3,00,000\n");
            printf("Current savings : 2,50,000\n");
            printf("demat : creditables & deposits\n");
            printf("Advantages:\n");
            printf("The process of receiving credit card is much more easier\n");
            printf("The interest rates are much lesser than 2.5 percent\n");
            break;
            
            case 3:
            printf("Bank name : sbi BANK\n");
            printf("Branch name : 2981\n");
            printf("Savings : 1,00,000\n");
            printf("Current savings : 50,000\n");
            printf("demat : loans and interets\n");
            printf("Advantages:\n");
            printf("Easy Home Loans\n");
            printf("The loan end date is upto 40 years\n");
            break;
            
            default : 
            printf("pick one option from (1,2,3)");
            
            
        }
    
    return 0;
}
Output
<img width="364" alt="image" src="https://user-images.githubusercontent.com/75293719/223486789-7a41a1ba-c9fd-464c-a20a-083e729ac5c7.png">

2) HALF PYRAMID:
#include <stdio.h>
int main() {
   int i, j, rows;
   scanf("%d", &rows);
   for (i = 1; i <= rows; ++i) {
      for (j = 1; j <= i; ++j) {
         printf("* ");
      }
      printf("\n");
   }
   return 0;
}

Output:
7
* 
* *
* * *
* * * * 
* * * * * 
* * * * * * 
* * * * * * * 

FULL PYRAMID 

#include <stdio.h>
int main() {
   int i, space, rows, k = 0;
   scanf("%d", &rows);
   for (i = 1; i <= rows; ++i, k = 0) {
      for (space = 1; space <= rows - i; ++space) {
         printf("  ");
      }
      while (k != 2 * i - 1) {
         printf("* ");
         ++k;
      }
      printf("\n");
   }
   return 0;
}

Output
7
            *
          * * *
        * * * * *
      * * * * * * *
    * * * * * * * * *
  * * * * * * * * * * *
* * * * * * * * * * * * *

FULL INVERTED PYRAMID 
#include <stdio.h>
int main() {
   int rows, i, j, space;
   scanf("%d", &rows);
   for (i = rows; i >= 1; --i) {
      for (space = 0; space < rows - i; ++space)
         printf("  ");
      for (j = i; j <= 2 * i - 1; ++j)
         printf("* ");
      for (j = 0; j < i - 1; ++j)
         printf("* ");
      printf("\n");
   }
   return 0;
}

Output 
7

* * * * * * * * * * * * *
  * * * * * * * * * * *
    * * * * * * * * *
      * * * * * * *
        * * * * * 
          * * * 
            *