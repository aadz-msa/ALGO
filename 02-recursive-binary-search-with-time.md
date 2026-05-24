# Experiment 2: Recursive Binary Search with Time

```c
#include<stdio.h>
#include<time.h>

int binary(int a[], int low, int high, int key)
{
    int mid;

    if(low<=high)
    {
        mid=(low+high)/2;

        if(a[mid]==key)
            return mid;

        else if(a[mid]>key)
            return binary(a,low,mid-1,key);

        else
            return binary(a,mid+1,high,key);
    }

    return -1;
}

int main()
{
    int a[100], n, i, key, pos;
    clock_t start,end;
    double time;

    printf("Enter n: ");
    scanf("%d",&n);

    for(i=0;i<n;i++)
        scanf("%d",&a[i]);

    printf("Enter key: ");
    scanf("%d",&key);

    start=clock();

    pos=binary(a,0,n-1,key);

    end=clock();

    time=(double)(end-start)/CLOCKS_PER_SEC;

    if(pos==-1)
        printf("Not found\n");

    else
        printf("Found at position %d\n",pos+1);

    printf("Time taken = %f seconds",time);

    return 0;
}
```

**Output:**
```text
Enter n: 5
10 20 30 40 50
Enter key: 40
Found at position 4
Time taken = 0.000001 seconds
```