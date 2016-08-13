Oona relies on AJAX for navigation. This means you are loading only pieces of pages and not an entire HTML page on page change. By default, on page load and history change (pop state change), Oona will handle the page loading.

## Enabling AJAX links
If you need to create an internal AJAX link, just make sure the href contains the following structure — `#/page`. It can also be a nested page, like so — `#/category/page`.