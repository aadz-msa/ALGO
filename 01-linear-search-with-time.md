# Experiment 1: Linear Search with Time

```c
#include<stdio.h>
#include<time.h>

int main()
{
    int a[100], n, i, key;
    clock_t start,end;
    double time;

    printf("Enter n: ");
    scanf("%d",&n);

    for(i=0;i<n;i++)
        scanf("%d",&a[i]);

    printf("Enter key: ");
    scanf("%d",&key);

    start=clock();

    for(i=0;i<n;i++)
    {
        if(a[i]==key)
        {
            end=clock();

            time=(double)(end-start)/CLOCKS_PER_SEC;

            printf("Found at position %d\n",i+1);
            printf("Time taken = %f seconds",time);

            return 0;
        }
    }

    end=clock();

    time=(double)(end-start)/CLOCKS_PER_SEC;

    printf("Not found\n");
    printf("Time taken = %f seconds",time);

    return 0;
}
```

**Output:**
```text
Enter n: 5
10 20 30 40 50
Enter key: 30
Found at position 3
Time taken = 0.000001 seconds
```