## 01. Topological Sort

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/topological-sort/1)

### Problem Description

**Task:** Given a Directed Acyclic Graph (DAG) with v vertices numbered from 0 to v - 1, represented by an adjacency list adj[][], return a topological ordering of its vertices.A topological ordering is a linear ordering of vertices such that for every directed edge u - > v, vertex u appears before vertex v in the ordering.Note: Multiple valid topological orderings may exist. Any valid ordering is accepted.Examples:Input: adj[][] = [[], [0], [0], [0]]Output: [3, 2, 1, 0]Explanation: Other valid Topological orders for the given graph are [1, 2, 3, 0], [2, 3, 1, 0], etc. Note that any valid topological order is accepted for this problem as this problem accepts any valid output.Input: adj[][] = [[], [3], [3], [], [1, 0], [0, 2]]Output: [4, 5, 0, 1, 2, 3]

#### Examples

##### Example 1

- **Explanation:** Other valid Topological orders of the graph are, [5, 2, 4, 0, 1, 3], [4, 1, 5, 2, 3, 0], etc. Note that any valid topological order is accepted for this problem as this problem accepts any valid output.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (3)

#### Solution 1 (Java)

- **Submitted:** 2026-12-31 06:36:21
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    ArrayList<Integer> topoSort(ArrayList<ArrayList<Integer>> adj) {
        int n=adj.size();
        int indegree[]=new int[n];
        for(int i=0;i<n;i++){
            for(int x:adj.get(i)){
                indegree[x]++;
            }
        }
        ArrayList<Integer> res=new ArrayList<>();
        Queue<Integer> q=new LinkedList<>();
        for(int i=0;i<n;i++){
            if(indegree[i]==0){
                q.add(i);
            }
        }
        while(!q.isEmpty()){
            int curr=q.poll();
            res.add(curr);
            for(int x:adj.get(curr)){
                indegree[x]--;
                if(indegree[x]==0){
                    q.add(x);
                }
            }
        }
        return res;
    }
    
    
    
    
    // ArrayList<Integer> topoSort(ArrayList<ArrayList<Integer>> adj) {
    //     // code here
    //     ArrayList<Integer> result=new ArrayList<>();
    //     int n=adj.size();
    //     boolean visited[]=new boolean[n];
    //     Stack<Integer> st=new Stack<>();
    //     for(int i=0;i<n;i++){
    //         if(!visited[i]){
    //             dfs(adj,visited,i,st);
    //         }
    //     }
    //     while(!st.isEmpty()){
    //         result.add(st.pop());
    //     }
    //     return result;
        
    // }
    // public void dfs(ArrayList<ArrayList<Integer>> adj,boolean visited[],int node,Stack<Integer> st){
    //     visited[node]=true;
    //     for(int neigh:adj.get(node)){
    //         if(!visited[neigh]){
    //             dfs(adj,visited,neigh,st);
    //         }
    //     }
    //     st.push(node);
    // }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-30 19:59:21
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    ArrayList<Integer> topoSort(ArrayList<ArrayList<Integer>> adj) {
        // code here
        ArrayList<Integer> result=new ArrayList<>();
        int n=adj.size();
        boolean visited[]=new boolean[n];
        Stack<Integer> st=new Stack<>();
        for(int i=0;i<n;i++){
            if(!visited[i]){
                dfs(adj,visited,i,st);
            }
        }
        while(!st.isEmpty()){
            result.add(st.pop());
        }
        return result;
        
    }
    public void dfs(ArrayList<ArrayList<Integer>> adj,boolean visited[],int node,Stack<Integer> st){
        visited[node]=true;
        for(int neigh:adj.get(node)){
            if(!visited[neigh]){
                dfs(adj,visited,neigh,st);
            }
        }
        st.push(node);
    }
}
```

#### Solution 3 (Java)

- **Submitted:** 2025-11-28 11:12:43
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
  public:
    vector<int> topoSort(int v, vector<vector<int>>& edges) {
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
        return res;
    }
};
```

*Generated on: 12/31/2026, 6:40:00 AM*