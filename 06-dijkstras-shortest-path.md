# Experiment 6: Dijkstra's Shortest Path

```c
#include<stdio.h>

int main()
{
    int a[10][10], dist[10], visited[10];
    int n, i, j, start, min, next;

    printf("Enter n: ");
    scanf("%d",&n);

    for(i=0;i<n;i++)
        for(j=0;j<n;j++)
            scanf("%d",&a[i][j]);

    printf("Enter start vertex: ");
    scanf("%d",&start);

    for(i=0;i<n;i++)
    {
        dist[i]=a[start][i];
        visited[i]=0;
    }

    visited[start]=1;
    dist[start]=0;

    for(i=0;i<n-1;i++)
    {
        min=999;

        for(j=0;j<n;j++)
        {
            if(!visited[j] && dist[j]<min)
            {
                min=dist[j];
                next=j;
            }
        }

        visited[next]=1;

        for(j=0;j<n;j++)
        {
            if(!visited[j] && dist[next]+a[next][j] < dist[j])
                dist[j]=dist[next]+a[next][j];
        }
    }

    printf("Shortest paths:\n");

    for(i=0;i<n;i++)
        printf("%d -> %d = %d\n",start,i,dist[i]);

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
Enter start vertex: 0
Shortest paths:
0 -> 0 = 0
0 -> 1 = 3
0 -> 2 = 5
0 -> 3 = 6
```