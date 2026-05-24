# Experiment 7: Floyd's All-Pairs Shortest Path

```c
#include<stdio.h>

int main()
{
    int a[10][10], n, i, j, k;

    printf("Enter n: ");
    scanf("%d",&n);

    for(i=0;i<n;i++)
        for(j=0;j<n;j++)
            scanf("%d",&a[i][j]);

    for(k=0;k<n;k++)
    {
        for(i=0;i<n;i++)
        {
            for(j=0;j<n;j++)
            {
                if(a[i][j] > a[i][k] + a[k][j])
                    a[i][j] = a[i][k] + a[k][j];
            }
        }
    }

    printf("Shortest path matrix:\n");

    for(i=0;i<n;i++)
    {
        for(j=0;j<n;j++)
            printf("%d ",a[i][j]);
        printf("\n");
    }

    return 0;
}
```

**Output:**
```text
Enter n: 4
0 3 999 7
3 0 2 999
999 2 0 1
7 999 1 0
Shortest path matrix:
0 3 5 6
3 0 2 3
5 2 0 1
6 3 1 0
```