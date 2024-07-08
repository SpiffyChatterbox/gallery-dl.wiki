
To get started, edit your `pattern` to match your site. Then run gallery-dl with a sample URL and see what happens. 

> `python -m gallery_dl --verbose https://www.contosoweb.com/_img/gallery/2022/fancy-image.jpg`

It's using that site (https://www.contosoweb.com) to match patterns. That's how it knows to use our Extractor. But so far, we're not taking that URL into the extractor as a parameter, so let's fix that. 

Remember from our sample code, we manually set `url`?


So you'll want to think about what data needs to be collected and stored for your site. 
* If you're saving files in albums, then you'll need a string for the name of the album. 
* If you're putting the artists name as part of the filename, then you'll need the artist name. 
* When you click a link for an image, does the URL change? We'll need to add that as well. 


