
First, there's a few files that you should become familiar with, as they'll help you out a ton. 

[text.py](https://github.com/SpiffyChatterbox/gallery-dl/blob/master/gallery_dl/text.py) - mikf has put together some handy functions for working with HTML and URLs. These save you from having to write regexes or string manipulate every little thing. Here's a few examples:

split_html - Pass it HTML code. It returns back text that has been split out by the HTML tags. Great to find text fields in an HTML page. 
root_from_url - Pass it a full URL, and it returns back the site.  Pass it `(http://www.cw.com/file/storage/image.jpg)` and it will return `http://www.cw.com/` - For when you want to manipulate a URL. 
ext_from_url - Pass it a full URL, and it returns back the filename extension. Pass it `(http://www.cw.com/file/storage/image.jpg)` and it will return `.jpg`. You'll need this to write your filename. 
nameext_from_url - Pass it a URL that has a parameter `(http://www.cw.com/file/image.php?search=Pretty%20Pictures)` and it returns back the parameter (`Pretty%20Pictures`). Use this if you want to save "Pretty Pictures" as part of the folder or filename. 

Extract the last part of an URL and fill 'data' accordingly"""
def extract(txt, begin, end, pos=0):
    """Extract the text between 'begin' and 'end' from 'txt'

