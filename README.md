res.send() is used to send text or JSON back to the browser.
res.sendFile() is used to send an actual file like an HTML page.
I would use res.send() for simple messages and res.sendFile() when I want to load a real webpage.

The path module is needed so the server can find the correct file no matter where the project is running.
If I used a normal relative path like "public/index.html", it might not work because the server may not know the exact location.
path.join() makes the file path safe.

To add a third page, I would create a new HTML file in the public folder (like menu.html).
Then I’d add a new route in server.js that sends that file.
After that, I can open it in the browser by going to /menu.