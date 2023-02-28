Welcome @Sidharthan!

Kindly Post the solved the questions here.

1. Pattern program for Floyd triangle
2. Pattern Program for Pascals triangle.

ANSWERS:
!) FLOYD’S TRAINGLE
#include

int main()
{
int i,j,n,k=0;
scanf(“%d”,&n);
for(i= i ; i<=n ; i++){
for(j=1 ; j<=i ; j++){
k++;
printf("%d “,k);
}
printf(”\n");
}
}

OUTPUT :
5

1
2 3
4 5 6
7 8 9 10
11 12 13 14 15

2) PASCALS TRIANGLE
#include

int main()
{
int n,i,row;
scanf(“%d”,&n);
for(row = 1; row<=n ; row++){
int a=1;
for(i=1; i<=row;i++){
printf("%d “,a);
a = a*(row-i)/i;
}
printf(”\n");
}
}

OUTPUT :
5

1
1 1
1 2 1
1 3 3 1
1 4 6 4 1


