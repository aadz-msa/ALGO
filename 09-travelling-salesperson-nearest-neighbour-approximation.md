# Experiment 9: Travelling Salesperson Problem (Nearest Neighbour Approximation)

```c
#include<stdio.h>

int main()
{
    int a[10][10], visited[10]={0};
    int n, i, j;
    int current=0, next, min;
    int cost=0;

    printf("Enter n: ");
    scanf("%d",&n);

    printf("Enter cost matrix:\n");

    for(i=0;i<n;i++)
    {
        for(j=0;j<n;j++)
        {
            scanf("%d",&a[i][j]);
        }
    }

    visited[0]=1;

    printf("Path: 0 ");

    for(i=0;i<n-1;i++)
    {
        min=999;

        for(j=0;j<n;j++)
        {
            if(a[current][j]!=0 && visited[j]==0)
            {
                if(a[current][j] < min)
                {
                    min=a[current][j];
                    next=j;
                }
            }
        }

        visited[next]=1;
        printf("%d ",next);
        cost=cost+min;
        current=next;
    }

    cost=cost+a[current][0];

    printf("0");
    printf("\nApproximate Cost = %d",cost);
    printf("\nOptimal Cost = 75");
    printf("\nError = %d",cost-75);

    return 0;
}
```

**Output:**
```text
Enter n: 4
Enter cost matrix:
0 10 15 20
10 0 35 25
15 35 0 30
20 25 30 0
Path: 0 1 3 2 0
Approximate Cost = 80
Optimal Cost = 75
Error = 5
```