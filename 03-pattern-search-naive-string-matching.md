# Experiment 3: Pattern Search (Naive String Matching)

```c
#include<stdio.h>
#include<string.h>

int main()
{
    char txt[100], pat[100];
    int i,j,n,m;

    printf("Enter text: ");
    scanf("%s",txt);

    printf("Enter pattern: ");
    scanf("%s",pat);

    n=strlen(txt);
    m=strlen(pat);

    for(i=0;i<=n-m;i++)
    {
        for(j=0;j<m;j++)
        {
            if(txt[i+j]!=pat[j])
                break;
        }

        if(j==m)
            printf("Pattern found at %d\n",i+1);
    }

    return 0;
}
```

**Output:**
```text
Enter text: aabaab
Enter pattern: ab
Pattern found at 2
Pattern found at 5
```