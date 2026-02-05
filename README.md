#include <stdio.h>
#include <stdlib.h>




int i;
float T[10];

void remplire(){
for(i=0;i<10;i++){
    scanf("%f", &T[i]);
}
}

void invr(){
    float x;
for(i=0;i<10/2;i++){
    x=T[i];
    T[i]=T[10-i-1];
    T[10-i-1]=x;
}
}
void ecrire(){
for(i=0;i<10;i++){
   printf("%.2f",T[i]);
}
}


int main()
{

printf("entre les valeur de tableu svp:");
    remplire();
    invr();
    ecrire();

    return 0;
}

