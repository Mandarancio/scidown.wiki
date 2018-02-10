# Floating Elements

*SciDown* support a variety of floating elements:
 
 * Figure
 * Listing
 * Table
 * Equation

Inside of the floating elements the user can insert any standard markdown code inside the floating sections.  It is also possible to give an id to the floating sections to then reference to them. Moreover some of the floating blocks support as well captioning.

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

Rendered:
![](https://github.com/mandarancio/scidown/blob/master/doc/ex_floating_fig.png)
