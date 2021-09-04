```

#include <bits/stdc++.h>
using namespace std;
struct Trie{
    bool isEnd;
    struct Trie* children[26];
};
#define trie struct Trie
trie* newNode(){
    trie *t = (trie*)malloc(sizeof(trie));
    t->isEnd = 0;
    for(int i = 0; i < 26; i++){
        t->children[i]=NULL;
    }
    return t;
}
void  insert(string word, trie* root){
    trie* t = root;
    for(int i = 0; i < word.length(); i++){
        if(t->children[word[i]-'a'] == NULL){
            t->children[word[i]-'a']=newNode();
        }
        t = t->children[word[i]-'a'];
    }
    t->isEnd = 1;
    return;
}
bool search(string word, trie* root){
    trie* t = root;
    for(int i = 0; i < word.size(); i++){
        if(t->children[word[i]-'a'] == NULL){
            return false;
        }
        t = t->children[word[i]-'a'];
    }
    return t->isEnd;
}
bool startWith(string word, trie* root){
    trie* t = root;
    for(int i = 0; i < word.size(); i++){
        if(t->children[word[i]-'a'] == NULL){
            return false;
        }
        t = t->children[word[i]-'a'];
    }
    return true;
}
int main()
{
    trie *root = newNode();
    insert("abc",root);
    insert("abdj", root);
    insert("lmn", root);
    cout<<search("abc", root);
    cout<<search("", root);
    cout<<startWith("pk", root);
    cout<<startWith("ab", root);
    
    return 0;
}

```