Renaming use a custom format with **tags** and **expression**.  
All **tags** and **expression** begins with `<` and end with `>`  
**Tags** are predefined E.g : `<t>` is the title.  
**Expression** are unknown **tags** or either anything enclosed in `<...>` E.g : `<Mytag>` or `<<t> HD>`  

# Format

Default format for movies is `<t> (<y>)` 

```
The Matrix (1999).mkv
```
This is great, but what happens if there is no year (`<y>`) information ?

```
The Matrix ().mkv
```
Your file will look ugly which is why **expression** exist.

## Expression    

**Expression** let you display or not information or you own text (or both), the rule is simple if the first **tag** or **expression** encountered return nothing (empty string) then nothing is returned  

Let's try to fix our precedent issue with format `<t>< (<y>)>`  
As you see `(<y>)` was enclosed with `<` and `>` and then it become an **expression** and then we've got :  

```
The Matrix.mkv
```
*Trailing space will be removed with default option so instead of `<t>< (<y>)>` you can use `<t> <(<y>)>`*

Our file look nice now due to `< (<y>)>` **expression**  
This expression have 3 part ` (` , tag `<y>` and `)` and remember

> if the first **tag** or **expression** encountered return nothing then nothing is returned



