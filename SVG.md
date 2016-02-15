```python
print('''<html>
<body>

<h1>My first SVG</h1>
<svg height="%d" width="%d">'''%(height,width),file=Outfile)

rect = '<rect x="%d" y="%d" width="%d" height="%d" style="fill:blue;stroke:pink;stroke-width:5;fill-opacity:0.1;stroke-opacity:0.9" />'
#line = '<line x1="%d" y1="%d" x2="%d" y2="%d" style="stroke:rgb(255,0,0);stroke-width:1" />' 
line = '<line x1="%d" y1="%d" x2="%d" y2="%d" stroke="%s" stroke-width="1" />' 
# left dot to right dot
circle = '<circle cx="%d" cy="%d" r="%d" stroke="black" stroke-width="1" fill="%s" fill-opacity="0.4"/>'
# x, y, diameter
text =  '<text x="%d" y="%d" fill="black">%s</text>'
# x, y, text
print('''</svg>

</body>
</html>
''',file=Outfile)

Outfile.close()
```