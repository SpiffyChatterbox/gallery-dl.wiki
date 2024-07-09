
To get started, edit your `pattern` to match your site. Then run gallery-dl with a sample URL and see what happens. 

> `python -m gallery_dl --verbose https://www.contosoweb.com/_img/gallery/2022/fancy-image.jpg`

It's using that site (https://www.contosoweb.com) to match patterns. That's how it knows to use our Extractor. But so far, we're not taking that URL into the extractor as a parameter, so let's fix that. 

Remember from our sample code, we manually set `url`?


So you'll want to think about what data needs to be collected and stored for your site. 
* If you're saving files in albums, then you'll need a string for the name of the album. 
* If you're putting the artists name as part of the filename, then you'll need the artist name. 
* When you click a link for an image, does the URL change? We'll need to add that as well. 


`<< End Draft here. I still need to cover:
    adjusting data, Url, yielding to Message. 
    testing>>`  

****

In case you need additional examples, browse some of the existing PRs. Here's a few straightforward examples:

* https://github.com/mikf/gallery-dl/commit/b17e2dcf939e82bb375db0e581daeaf2d3a42b53 
* https://github.com/mikf/gallery-dl/commit/25297815bcc8609317c4b09378c9c35671259756
* [CatboxFileExtractor](https://github.com/mikf/gallery-dl/blob/da9916c01fab2da9d6cc0c3005c1967b7fd751cc/gallery_dl/extractor/catbox.py#L44-L56) 
