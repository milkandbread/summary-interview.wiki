1 不用乘法或者加法增加8倍，现在用同样的方法增加7倍
```
  n<<3  (n<<3)-n
```
2 实现将一个整形转换成字符串函数int2str
```
char* int2str(unsigned int values)  
{  
    int len = 0;  
    const char digits[11] = "0123456789";  
    unsigned int tvalue = values;  
    while(tvalue >= 100)  
    {  
        tvalue /= 100;  
        len += 2;  
    }  
    if (tvalue > 10)  
        len += 2;  
    else if(tvalue > 0)  
        len++;  
  
    char* crtn = new char[len+1];  
    crtn += len;  
    *crtn = '\0';  
    do   
    {  
        *--crtn = digits[values%10];  
    } while (values /= 10);  
  
    return crtn;      
} 
```
3 给定一个旋转排序数组，在原地恢复其排序
什么是旋转数组？

比如，原始数组为[1,2,3,4], 则其旋转数组可以是[1,2,3,4], [2,3,4,1], [3,4,1,2], [4,1,2,3]
样例
[4, 5, 1, 2, 3] -> [1, 2, 3, 4, 5]

```
class Solution {
public:
    /**
     * @param nums: An integer array
     * @return: nothing
     */
    void recoverRotatedSortedArray(vector<int> &nums) {
        // write your code here
     int i=0;
     int len = 0;
     for(i=0;i<nums.size()-1;i++)
     {
         if(nums[i]>nums[i+1])
         {
             len = i+1;
             break;
         }
     }
     int m=0,q=0;
     int tmp=0;
     for(m=0;m<len;m++)
     {
         tmp = nums[0];
         for(q=0;q<nums.size()-1;q++)
         {
             nums[q] = nums[q+1];
         }
         nums[q]=tmp;
     }
    }
};
```
4. 在数组中找到第k大的元素
```
class Solution {
public:
    /*
     * @param n: An integer
     * @param nums: An array
     * @return: the Kth largest element
     */
    int kthLargestElement(int k, vector<int> &nums) {
        // write your code here
        int aim = nums.size() - k;
        int position = quickSort(nums,0, nums.size() - 1);
        int start = 0;
        int end = nums.size() - 1;
        while (position != aim) {
            if (position < aim) {
                start = position + 1;
            }
            else {
                end = position - 1;
            }
            position = quickSort(nums, start, end);
        }
        return nums[position];
    }

    int quickSort(vector<int> & nums,int start, int end) {
        int flag = rand() % (end - start + 1) + start;
        int temp = nums[flag];
        nums[flag] = nums[start];
        nums[start] = temp;
        int last_small = start;
        for (int i = start + 1; i <= end; ++i) {
            if (nums[i] < nums[start]) {
                last_small++;
                temp = nums[last_small];
                nums[last_small] = nums[i];
                nums[i] = temp;
            }
        }
        temp = nums[last_small];
        nums[last_small] = nums[start];
        nums[start] = temp;
        return last_small;
    }
};
```
5 找出一个序列中乘积最大的连续子序列（至少包含一个数）。
比如, 序列 [2,3,-2,4] 中乘积最大的子序列为 [2,3] ，其乘积为6。

```
class Solution {
public:
    /**
     * @param nums: An array of integers
     * @return: An integer
     */
    int maxProduct(vector<int> &nums) {
        // write your code here
        int posMax = nums[0];  
        int negMax = nums[0];  
        int ret = nums[0];  
        for(int i=1;i<nums.size();i++)  
        {  
            int tempPosMax = posMax;  
            int tempNegMax = negMax;  
            posMax = max(nums[i],max(nums[i]*tempPosMax,nums[i]*tempNegMax));  
            negMax = min(nums[i],min(nums[i]*tempPosMax,nums[i]*tempNegMax));  
            ret = max(ret,posMax);  
        }  
        return ret;  
    }  
};
```
6 设计一种方法，将一个字符串中的所有空格替换成 %20 。你可以假设该字符串有足够的空间来加入新的字符，且你得到的是“真实的”字符长度。
```
class Solution {
public:
    /*
     * @param string: An array of Char
     * @param length: The true length of the string
     * @return: The true length of new string
     */
    int replaceBlank(char string[], int length) {
        // write your code here
        if(length <0 || string == NULL )
        {
            return 0;
        }
        int count =0;
        int i=0;
        while(string[i] != '\0')
        {
            if(string[i] == ' ')
                count++;
            i++;
        }
        if(count == 0)
        {
            return length;
        }
        int len = 2*count+length;
        int tmp = length;
        while(tmp>=0)
        {
            if(string[tmp] == ' ')
            {
                string[len--]='0';
                string[len--]='2';
                string[len--]='%';
                tmp--;
            }
            else 
            {
                string[len] = string[tmp];
                len--;
                tmp--;
            }
        }
        return 2*count+length;
    }
};
```
7 单链表反转
```
/**
 * Definition of singly-linked-list:
 *
 * class ListNode {
 * public:
 *     int val;
 *     ListNode *next;
 *     ListNode(int val) {
 *        this->val = val;
 *        this->next = NULL;
 *     }
 * }
 */

class Solution {
public:
    /**
     * @param head: n
     * @return: The new head of reversed linked list.
     */
    ListNode * reverse(ListNode * head) {
        // write your code here
    ListNode *p1,*p2,*p3;  
    if(head==NULL)  
        return head;  
    p1=head;  
    p2=p1->next;  
    while(p2)             //注意条件  
    {  
        p3=p2->next;       //要改变p2->next的指针，所以必须先保留p2->next           
        p2->next=p1;  
        p1=p2;            //循环往后  
        p2=p3;  
    }  
    head->next=NULL;   //原先的head已经变成tail，别忘了置空，只有到这步才能置空  
    head=p1;  
    return head;
    }
};
```
8 根据前序遍历和中序遍历树构造二叉树.
```
/**
 * Definition of TreeNode:
 * class TreeNode {
 * public:
 *     int val;
 *     TreeNode *left, *right;
 *     TreeNode(int val) {
 *         this->val = val;
 *         this->left = this->right = NULL;
 *     }
 * }
 */

class Solution {
public:
    /**
     * @param inorder: A list of integers that inorder traversal of a tree
     * @param postorder: A list of integers that postorder traversal of a tree
     * @return: Root of a tree
     */
    TreeNode *buildTree(vector<int> &preorder, vector<int> &inorder) {
        // write your code here
        TreeNode *root = NULL;
        vector<int> preorder_l,preorder_r,inorder_l,inorder_r;
        int i,root_index=0;

        if(preorder.empty()!=1 || inorder.empty()!=1) {
            root = new TreeNode(preorder[0]); //  在前序队列中找根节点

            //  在中序队列中找出根节点位置
            for(i=0; i<inorder.size(); i++) {
                if(preorder[0] == inorder[i])
                    break;
                root_index++;
            }

            //  左右子树的前序、中序队列
            for(i=0; i<root_index; i++) {
                preorder_l.push_back(preorder[i+1]);
                inorder_l.push_back(inorder[i]);
            }
            for(i=root_index+1; i<inorder.size(); i++) {
                preorder_r.push_back(preorder[i]);
                inorder_r.push_back(inorder[i]);
            }

            root->left = buildTree(preorder_l, inorder_l);
            root->right = buildTree(preorder_r, inorder_r);
        }
        return root;
    }
};
```

9 正如标题所述，你需要使用两个栈来实现队列的一些操作。
```
class MyQueue {
public:
    stack<int> stack1;  //进来的元素都放在里面  
    stack<int> stack2;  //元素都从这里出去  
  
    void push(int element) {   
        stack1.push(element);  
    }  
      
    int pop() {  
        if(stack2.empty()){  //如果没有元素,就把负责放入元素的栈中元素全部放进来  
            while(!stack1.empty()){  
                stack2.push(stack1.top());  
                stack1.pop();  
            }  
        }  
        //int ret=stack2.top(); //有元素后就可以弹出了  
       // stack2.pop(); 
       int s2 = stack2.top();
       stack2.pop();
        return s2;  
    }  
  
    int top() {  
        if(stack2.empty()){  
            while(!stack1.empty()){  
                stack2.push(stack1.top());  
                stack1.pop();  
            }  
        }  
        return stack2.top();
    }

};
```