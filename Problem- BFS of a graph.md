## 01. Problem: BFS of a graph

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/bfs-traversal-of-graph/1)

### Problem Description

**Task:** Given a connected undirected graph containing V vertices, represented by a 2-d adjacency list adj[][], where each adj[i] represents the list of vertices connected to vertex i.Perform a Breadth First Search (BFS) traversal starting from vertex 0, visiting vertices from left to right according to the given adjacency list, and return a list containing the BFS traversal of the graph.Note: Do traverse in the same order as they are in the given adjacency list.Examples:Input: adj[][] = [[2, 3, 1], [0], [0, 4], [0], [2]]Output: [0, 2, 3, 1, 4]Explanation: Starting from 0, the BFS traversal will follow these steps: Visit 0 → Output: 0 Visit 2 (first neighbor of 0) → Output: 0, 2 Visit 3 (next neighbor of 0) → Output: 0, 2, 3 Visit 1 (next neighbor of 0) → Output: 0, 2, 3, 1Visit 4 (neighbor of 2) → Final Output: 0, 2, 3, 1, 4Input: adj[][] = [[1, 2], [0, 2], [0, 1, 3, 4], [2], [2]]Output: [0, 1, 2, 3, 4]Explanation: Starting from 0, the BFS traversal proceeds as follows: Visit 0 → Output: 0 Visit 1 (the first neighbor of 0) → Output: 0, 1 Visit 2 (the next neighbor of 0) → Output: 0, 1, 2 Visit 3 (the first neighbor of 2 that hasn't been visited yet) → Output: 0, 1, 2, 3 Visit 4 (the next neighbor of 2) → Final Output: 0, 1, 2, 3, 4

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (3)

#### Solution 1 (Java)

- **Submitted:** 2026-12-28 15:15:33
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public ArrayList<Integer> bfs(ArrayList<ArrayList<Integer>> adj) {
        // code here
        ArrayList<Integer> result=new ArrayList<>();
        int n=adj.size();
        boolean visited[]=new boolean[n];
        
        bfs(adj,visited,result,0);
        
        return result;
    }
    public void bfs(ArrayList<ArrayList<Integer>> adj,boolean visited[],ArrayList<Integer> result,int start){
        Queue<Integer> q=new LinkedList<>();
        q.add(start);
        visited[start]=true;
        while(!q.isEmpty()){
            int curr=q.poll();
            result.add(curr);
            for(int x: adj.get(curr)){
                if(!visited[x]){
                    q.add(x);
                    visited[x]=true;
                }
            
            }
        }
        
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-03-15 22:12:09
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public ArrayList<Integer> bfs(ArrayList<ArrayList<Integer>> adj) {
        // code here
        ArrayList<Integer> ans=new ArrayList<>();
        int n=adj.size();
        Queue<Integer> q=new LinkedList<>();
        boolean visited[]=new boolean[n+1];
        q.add(0);
        visited[0]=true;
        while(!q.isEmpty()){
            int node=q.poll();
            ans.add(node);
            for(int x:adj.get(node)){
                if(!visited[x]){
                    visited[x]=true;
                    //ans.add(x);
                    q.add(x);
                }
            }
            
        }
        return ans;
    }
}
```

#### Solution 3 (Java)

- **Submitted:** 2025-11-27 14:14:03
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
  public:
    vector<int> bfs(vector<vector<int>> &adj) {
        // code here
        queue<int>q;
        int n=adj.size();
        vector<bool>visited(n,false);
        vector<int>ans;
        
        q.push(0);
        //ans.push_back(0);
        visited[0]=true;
        while(!q.empty()){
            int node=q.front();
            q.pop();
            ans.push_back(node);
            for(auto x:adj[node]){
                if(!visited[x]){
                    visited[x]=true;
                    q.push(x);
                }
                
            }
            
        }
        return ans;
    }
};
```

*Generated on: 12/28/2026, 3:23:10 PM*