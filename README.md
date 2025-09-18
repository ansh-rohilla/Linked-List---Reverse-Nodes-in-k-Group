# Linked-List---Reverse-Nodes-in-k-Group
This solution reverses a linked list in groups of size k using recursion. It first checks if there are at least k nodes; if not, it returns the current head. Otherwise, it recursively reverses the rest of the list after the first k nodes. Then, it reverses the current k nodes and connects them to the already processed part, returning the new head.
