Given the root of a Binary Tree, find the vertical traversal of the tree starting from the leftmost level to the rightmost level.

Note: If there are multiple nodes passing through a vertical line, then they should be printed as they appear in level order traversal of the tree.

Examples:
```
Input: root = [1, 2, 3, 4, 5, 6, 7, N, N, N, 8, N, 9, N, 10, 11, N]
                    
Output: [[4], [2], [1, 5, 6, 11], [3, 8, 9], [7], [10]]
Explanation: The below image shows the horizontal distances used to print vertical traversal starting from the leftmost level to the rightmost level.
```
``` 
Input: root = [1, 2, 3, 4, 5, N, 6]
     
Output: [[4], [2], [1, 5], [3], [6]]
Explanation: From left to right the vertical order will be [[4], [2], [1, 5], [3], [6]]
```
Constraints:
1 ≤ number of nodes ≤ 105
1 ≤ node->data ≤ 105

```cpp
/*
class Node {
  public:
    int data;
    Node* left;
    Node* right;

    Node(int val) {
        data = val;
        left = NULL;
        right = NULL;
    }
};
*/

class Solution {
  public:
    vector<vector<int>> verticalOrder(Node *root) {
           vector<vector<int>> result;

        queue<pair<int, Node*>> q;

        map<int, vector<int>> table;

 

        if (root == nullptr)

            return result;

 

        q.push({0, root});

 

        while (!q.empty()) {

            int index = q.front().first;

            Node* currentNode = q.front().second;

            q.pop();

 

            table[index].push_back(currentNode->data);

 

            if (currentNode->left) {

                 q.push({index - 1, currentNode->left});

            }

 

            if (currentNode->right) {

                 q.push({index + 1, currentNode->right});

            }

        }

 

        for (auto column : table) {

            result.push_back(column.second);

        }

 

        return result;

   
    }
};

```
