# 4ads_prac
#include <iostream>
#include <vector>
#include <queue>
using namespace std;

vector<int> topoSort(int V, vector<vector<int>>& adj) {
    vector<int> indegree(V, 0);
    
    // Calculate indegree
    for(int i = 0; i < V; i++) {
        for(auto it : adj[i]) {
            indegree[it]++;
        }
    }
    
    queue<int> q;
    
    // Push nodes with indegree 0
    for(int i = 0; i < V; i++) {
        if(indegree[i] == 0)
            q.push(i);
    }
    
    vector<int> result;
    
    while(!q.empty()) {
int node = q.front();
        q.pop();
        result.push_back(node);
        
        for(auto it : adj[node]) {
            indegree[it]--;
            if(indegree[it] == 0)
                q.push(it);
        }
    }
    
    // Cycle check
    if(result.size() != V) {
        cout << "Cycle detected! No valid order possible.\n";
        return {};
    }
    
    return result;
}

int main() {
    int V = 6;
    vector<vector<int>> adj(V);
    
    adj[5].push_back(2);
    adj[5].push_back(0);
    adj[4].push_back(0);
    adj[4].push_back(1);
    adj[2].push_back(3);
    adj[3].push_back(1);
    
    vector<int> order = topoSort(V, adj);
    
    cout << "Course Order: ";
    for(int x : order)
        cout << x << " ";
    
    return 0;
} 
