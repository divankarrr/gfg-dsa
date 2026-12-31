## 01. Bipartite Graph

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/bipartite-graph/1)

### Problem Description

**Task:** Given an undirected graph represented by an adjacency list adj[][], check whether the graph is bipartite or not.A bipartite graph is a graph whose vertices can be colored using two colors such that no two adjacent vertices have the same color. Equivalently, the vertices can be divided into two disjoint sets such that:Every edge connects a vertex from one set to a vertex in the other set.No edge connects two vertices within the same set.Examples:Input: adj[][] = [[1], [0, 2], [1]]

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** The vertices can be colored using two colors such that every pair of adjacent vertices has different colors.Input: adj[][] = [[3, 2], [2], [0, 1, 3], [0, 2]]Output: false Explanation: The vertices form a triangle, so it is not possible to color them using two colors without two adjacent vertices having the same color.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-31 15:19:23
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public boolean isBipartite(ArrayList<ArrayList<Integer>> adj) {
        
        // code here
        int n=adj.size();
        int colour[]=new int[n];
        Arrays.fill(colour,-1);
        for(int i=0;i<n;i++){
            if(colour[i]==-1){
                if(!solveBFS(adj,colour,i,0)){
                    return false;
                }
            }
        }
        return true;
        
    }
    public boolean solveBFS(ArrayList<ArrayList<Integer>> adj,int colour[],int start,int currColour){
        Queue<Integer> q=new LinkedList<>();
        q.add(start);
        colour[start]=currColour;
        while(!q.isEmpty()){
            int curr=q.poll();
            int nextColour=1-colour[curr];
            for(int x:adj.get(curr)){
                if(colour[x]==colour[curr]){
                    return false;
                }else if(colour[x]==-1){
                    q.add(x);
                    colour[x]=nextColour;
                }
            }
        }
        return true;
        
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-31 14:55:34
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public boolean isBipartite(ArrayList<ArrayList<Integer>> adj) {
        
        // code here
        int n=adj.size();
        int colour[]=new int[n];
        Arrays.fill(colour,-1);
        for(int i=0;i<n;i++){
            if(colour[i]==-1){
                if(!solve(adj,colour,i,0)){
                    return false;
                }
            }
        }
        return true;
        
    }
    public boolean solve(ArrayList<ArrayList<Integer>> adj,int colour[],int start,int currColour){
        colour[start]=currColour;
        for(int x:adj.get(start)){
            if(colour[x]==-1){
                int nextColour=currColour==0?1:0;
                if(!solve(adj,colour,x,nextColour)){
                    return false;
                }
                
            }else{
                if(colour[x]==currColour){
                    return false;
                }
            }
        }
        return true;
    }
}
```

*Generated on: 12/31/2026, 3:21:36 PM*