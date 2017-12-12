There are three parameters in a block:
* pointers to the name
* the replacement text
* the next block 

example: 
`struct nlist {
        struct nlist *next;
        char *name;
        char *defn;
};`