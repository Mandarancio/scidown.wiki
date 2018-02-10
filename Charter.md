# Charter

[Charter](https://github.com/mandarancio/charter) is a simple *DSL* to generate SVG plots, more information on the syntax can be found in the [readme](https://github.com/mandarancio/charter) and examples can be found on the [wiki](https://github.com/Mandarancio/charter/wiki/Gallery).

To define a charter polt in *SciDown* simply put your plot code inside a codeblock with language `charter`.

Example code
~~~markdown
```charter
plot:
  x: range: 0 100 10
  y: math: sqrt(x)
```
~~~

This is a simple plot generated with charter (not from the code above):
![](https://raw.githubusercontent.com/Mandarancio/charter/master/gallery/ex2.svg?sanitize=true)