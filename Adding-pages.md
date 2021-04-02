### Add a new page

```
- create side.html in webpage/templates/webpage/
- create side.py in webpage/views/side.py
- add path("side", side.side, name="side"), in webpage/urls.py

- copy code from index.py to side.py
	change "index.html" to "side.html"
	to send data, use "context" parameter in render()

- copy code from index.html to side.html
	change title to "side"
	change value of active element to "side"

- change webpage/templates/webpage/includes/navbar.html
	add a new element in navbar
```