# Floating Elements

*SciDown* support a variety of floating elements:
 
 * Figure
 * Table
 * Listing
 * Equation

Inside of the floating elements the user can insert any standard markdown code inside the floating sections.  It is also possible to give an id to the floating sections to then reference to them. Moreover some of the floating blocks support as well captioning. 

To add a caption (optionally) simply use `@caption(Your caption)`.

## Figure

The figure block support `id` and `captioning` and is defined as: 

```markdwon
@figure(id)
USER CODE
@caption(caption text)
@/
``` 
If you do not need the `id` you can simply use `@figure` or `@figure()`.

Example code:
```markdown
@figure
![](falcon.png)
@caption(This is a picture the *Falcon Heavy* rocket.)
@/
```

HTML rendered:

![](https://github.com/mandarancio/scidown/blob/master/doc/ex_floating_fig.png)

## Table

The table floating block has the same property of the figure. To open the table floating section the syntax is simple: `@table` or `@table(id)`.

Example code:
```markdown
@table
|Col. 1|Col. 2|Col. 3|
|:-----|:-----|:-----|
|A     |B     |C     |
|D     |E     |F     |
|G     |H     |I     |
@caption(A simple table)
@/  
```

HTML rendered:

![](https://github.com/mandarancio/scidown/blob/master/doc/ex_floating_table.png)

## Listing

Listing works as the previous two, the syntax is `@listing` or `@listing(id)`.

Example code:
~~~markdown
@listing
```c
int main(int argc, char** argv)
{
  printf("hello world\n");
  return 0;
}
```
@caption(Some lines of code)
@/  
~~~


HTML rendered:

![](https://github.com/mandarancio/scidown/blob/master/doc/ex_floating_listing.png)
