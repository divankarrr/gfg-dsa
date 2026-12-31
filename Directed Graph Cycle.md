## 01. Directed Graph Cycle

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1)

### Problem Description

**Task:** Given a directed graph with V vertices, numbered from 0 to V - 1, represented by an adjacency list adj[][], where adj[u] contains all vertices reachable from vertex u through a directed edge, check whether the graph contains a cycle.Return true if cycle exists, otherwise; return false.Note: The graph may have multiple connected components. Self-loops are allowed, but repeated edges are not allowed.Examples:Input: adj[][] = [[1], [2], [0, 3], []]

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** The graph does not contain any cycle.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (3)

#### Solution 1 (Java)

- **Submitted:** 2026-12-31 06:58:11
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public boolean isCyclic(ArrayList<ArrayList<Integer>> adj) {
        // code here
        int n=adj.size();
        int indegree[]=new int[n];
        for(int i=0;i<n;i++){
            for(int x:adj.get(i)){
                indegree[x]++;
            }
        }
        Queue<Integer> q=new LinkedList<>();
        for(int i=0;i<n;i++){
            if(indegree[i]==0){
                q.add(i);
            }
        }
        int count=0;
        while(!q.isEmpty()){
            int curr=q.poll();
            count++;
            for(int x:adj.get(curr)){
                indegree[x]--;
                if(indegree[x]==0){
                    q.add(x);
                }
            }
        }
        if(count!=n){
            return true;
        }else{
            return false;
        }
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-30 11:31:27
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public boolean isCyclic(ArrayList<ArrayList<Integer>> adj) {
        // code here
        int n=adj.size();
        boolean visited[]=new boolean[n];
        boolean pathVisited[]=new boolean[n];
        for(int i=0;i<n;i++){
            if(!visited[i]){
                if(cycleDFS(adj,visited,pathVisited,i)){
                    return true;
                }
            }
        }
        return false;
    }
    public boolean cycleDFS(ArrayList<ArrayList<Integer>> adj,boolean visited[],boolean pathVisited[],int node){
        visited[node]=true;
        pathVisited[node]=true;
        for(int x:adj.get(node)){
            if(!visited[x]){
                visited[x]=true;
                pathVisited[x]=true;
                if(cycleDFS(adj,visited,pathVisited,x)){
                    return true;
                }
            }else if(visited[x] && pathVisited[x]){
                return true;
            }
        }
        pathVisited[node]=false;
        return false;
    }
}
```

#### Solution 3 (Java)

- **Submitted:** 2025-11-28 11:19:48
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
  public:
    bool isCyclic(int v, vector<vector<int>> &edges) {
        // code here
        vector<int>adj[v];
        vector<int>indegree(v,0);
        for(auto x: edges){
            adj[x[0]].push_back(x[1]);
            indegree[x[1]]++;
        }
        queue<int>q;
        for(int i=0;i<v;i++){
            if(indegree[i]==0){
                q.push(i);
            }
        }
        vector<int>res;
        while(!q.empty()){
            int node=q.front();
            q.pop();
            res.push_back(node);
            for(auto nei:adj[node]){
                indegree[nei]--;
                if(indegree[nei]==0){
                    q.push(nei);
                }
            }
        }
        return res.size()!=v;
    }
};
```

*Generated on: 12/31/2026, 6:58:42 AM*