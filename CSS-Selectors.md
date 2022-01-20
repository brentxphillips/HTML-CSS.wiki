## # Element Selector

Used to style all items.

Style
```
p {color:red:}
```

## # ID Selector

Selectors used for single items.

Selector has a # in front of name.

Style
```
#idname {colore:red:}
```
Body
```
<p id="idname">hello</p>
```

## # Class Selector

Style items differently by nesting code in divs.

Style
```
.classname {color:red:}
p.classname {color:green:}
```

Body Example:

```
<div class="classname">
    <h1>hello</h1>
    <p>world</>
</div>
```

Class selectors can reference more than one class:

```
<p class="classnameone classnametwo">hello world</p>
```



## Universal Selector

Style
```
* {color:red:}
```