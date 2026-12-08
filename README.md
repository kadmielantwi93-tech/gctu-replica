# GCTU homepage replica

This is a  replica of the Ghana Communication Technology University homepage, built for coursework with HTML and CSS.

- `index.html` holds the structure only.
- `style.css` holds the styling, written separately and then merged with one `<link>` tag.

## When to use GET and POST

**GET** asks the server for something. The form data goes in the URL as a query string (for example `?q=cybersecurity`), so it is visible, can be bookmarked and shared, and is safe to repeat. I would use GET for searching, filtering a list, or looking something up, where nothing on the server changes.

**POST** sends data to the server in the body of the request, not the URL. It is not visible in the address bar, is not bookmarked, and is meant for actions that change something. I would use POST for a login, a registration, an application form, a password, or a file upload.

**In this replica:** a search box on a university site would use GET, because the results page can be bookmarked. The "Apply Online" form or a student login would use POST, because they send personal data and create a record.

**Caution:** POST hides data from the URL, but it is still readable on the network unless the site uses HTTPS. Never send passwords with GET.