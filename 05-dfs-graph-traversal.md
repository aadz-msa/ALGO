# Experiment 5: DFS Graph Traversal

```c
#include<stdio.h>

int a[10][10], visited[10], n;

void dfs(int v)
{
    int i;

    visited[v]=1;
    printf("%d ",v);

    for(i=0;i<n;i++)
    {
        if(a[v][i]==1 && visited[i]==0)
        {
            dfs(i);
        }
    }
}

int main()
{
    int i, j, start;

    printf("Enter number of vertices: ");
    scanf("%d",&n);

    printf("Enter adjacency matrix:\n");

    for(i=0;i<n;i++)
        for(j=0;j<n;j++)
            scanf("%d",&a[i][j]);

    for(i=0;i<n;i++)
        visited[i]=0;

    printf("Enter starting vertex: ");
    scanf("%d",&start);

    printf("DFS Traversal: ");

    dfs(start);

    return 0;
}
```

**Output:**
```text
Enter number of vertices: 4
Enter adjacency matrix:
0 1 1 0
1 0 0 1
1 0 0 1
0 1 1 0
Enter starting vertex: 0
DFS Traversal: 0 1 3 2
```