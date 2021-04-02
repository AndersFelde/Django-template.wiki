### Add a new page

- create `page.html` in `webpage/templates/webpage/`
- create `page.py` in `webpage/views/`
- add `path("page", page.page, name="page")`, in `webpage/urls.py`

- copy code from `index.py` to `page.py`
	- change _index.html_ to _page.html_
	- to send data, use `context` parameter in `render()`

- copy code from `index.html` to `page.html`
	- change `title` to _page_
	- change value of active element to _page_
		- hidden input element at the top

- change `webpage/templates/webpage/includes/navbar.html`
	- add a new element in navbar
