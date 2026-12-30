## 01. Undirected Graph Cycle

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1)

### Problem Description

**Task:** Given an undirected graph with V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], where adj[u] contains all vertices adjacent to vertex u, find if the graph contains a cycle.Return true if the graph contains a cycle; otherwise, return false.Note: The graph may consist of multiple connected components.Examples:Input: adj[][] = [[1, 2], [0, 2], [0, 1, 3], [2]]

#### Examples

##### Example 1

- **Output:**
```text
true 1 - > 2 - > 0 - > 1 is a cycle.
```

##### Example 2

- **Input:**
```text
adj[][] = [[1], [0, 2], [1, 3], [2]]
```
- **Output:**
```text
false No cycle in the graph.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-30 10:24:41
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public boolean isCycle(ArrayList<ArrayList<Integer>> adj) {
        // Code here
        int n=adj.size();
        boolean visited[]=new boolean[n];
        for(int i=0;i<n;i++){
            if(!visited[i]){
                if(cycleBFS(adj,i,visited)){
                    return true;
                }
            }
        }
        return false;
        
    }
    public boolean cycleBFS(ArrayList<ArrayList<Integer>> adj,int node,boolean visited[]){
        Queue<ArrayList<Integer>> q=new LinkedList<>();
        ArrayList<Integer> li=new ArrayList<>();
        li.add(node);
        li.add(-1);
        q.add(li);
        visited[node]=true;
        while(!q.isEmpty()){
            ArrayList<Integer> arr=q.poll();
            int curr=arr.get(0);
            int parent=arr.get(1);
            for(int x:adj.get(curr)){
                if(x==parent){
                    continue;
                }
                if(visited[x]){
                    return true;
                }
                visited[x]=true;
                ArrayList<Integer> list=new ArrayList<>();
                list.add(x);
                list.add(curr);
                q.add(list);
            }
        }
        return false;
    }
    public boolean dfs(ArrayList<ArrayList<Integer>>adj,boolean visited[],int start,int parent){
        visited[start]=true;
        for(int x:adj.get(start)){
            if(x==parent){
                continue;
            }
            if(visited[x]){
                return true;
            }
            
            if(dfs(adj,visited,x,start)){
                return true;
            }
        }
        return false;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-28 16:17:42
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public boolean isCycle(ArrayList<ArrayList<Integer>> adj) {
        // Code here
        int n=adj.size();
        boolean visited[]=new boolean[n];
        for(int i=0;i<n;i++){
            if(!visited[i]){
                if(dfs(adj,visited,i,-1)){
                    return true;
                }
            }
        }
        return false;
        
    }
    public boolean dfs(ArrayList<ArrayList<Integer>>adj,boolean visited[],int start,int parent){
        visited[start]=true;
        for(int x:adj.get(start)){
            if(x==parent){
                continue;
            }
            if(visited[x]){
                return true;
            }
            visited[x]=true;
            if(dfs(adj,visited,x,start)){
                return true;
            }
        }
        return false;
    }
}
```

*Generated on: 12/30/2026, 10:26:05 AM*