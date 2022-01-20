Use Doctype, then declare html then nest style between head tags.

```
<!DOCTYPE html>
<html>
<head>
<style>
</style>
</head>
<body>
</body>
```

## External CSS

Create a separate CSS file like: style.css add it to your directory then refer to the file in the HTML.
Add link to head section after <title> tag. Note: <title> goes between <head> tags.


```
<link rel="stylesheet" type="text/css" href="style.css" />
```

## Inline CSS

```
<p style="color:white;">Something usefull here.</p>
```