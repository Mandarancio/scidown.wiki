# References

It possible to reference figures, tables, listings and equation by theirs id simply by using the following syntax: `(#id)`.

Example code:
```markdown
This is a reference to the figure (#fig:1) below.

@figure(fig:1)
![](small_fig.png)
@caption(Simple figure.)
@/
```

HTML Rendered:

![](https://github.com/mandarancio/scidown/blob/master/doc/ex_reference.png)