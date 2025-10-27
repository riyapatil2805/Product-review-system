# Product-review-system
#include <stdio.h>

int main()
{
    
int dis,build_quality,os,battery,price,storage,connectivity,add=0;	
printf("Product Quality Assessment System (Laptop)\nAssesment of the laptop   will be done on various basis. \n");
	
printf("Note:please give the rating for each parameter out of 5\n");	
printf("1.How much would you rate the display quality of the Laptop?\n");	
scanf("%d",&dis);
printf("\n");
printf("2.How much would you rate the Build Quality & Design of the Laptop?\n");
scanf("%d",&build_quality);
printf("\n");
printf("3.How much would you rate the Operating System of the Laptop?\n");
scanf("%d",&os);
printf("\n");
printf("4.How much would you rate the Battery Life of the Laptop?\n");
scanf("%d",&battery);
printf("\n");
printf("5.How much would you rate the Storage Capacity of the Laptop?\n");
scanf("%d",&storage);
printf("\n");
printf("6.How much would you rate the connectivity of the Laptop?\n");
scanf("%d",&connectivity);
printf("\n");
printf("7.How much would you rate the overall performance compared to the price of the Laptop?\n");
scanf("%d",&price);
printf("\n");
  add=dis+build_quality+os+battery+price+storage+connectivity;
  printf("%d/35\n",add);
  if(add>=30)
  {
  printf("The overall quality and performance of the laptop is great and Purchase of  this product is profitable!"); 
    }
    else if(add>=25)
    {
        printf("The overall quality and performance of the laptop is Good and Purchase of this product may be profitable for some!");  
    }
    else if(add>=20)
    {
        printf("The overall quality and performance of the laptop is not satisfactory!"); 
    }
    else
    {
        printf("The overall quality and performance of the laptop is very bad!");
    }
    
    return 0;
}
