
## Start 

Build your BASE_PATTERN regex for the website. 

*What is the unique url that identifies your extractor for this site?*

## Bare Bones Extractor

Setup a regex for the url page
   Get any key information out of the url like folder name, artist name, unique ID of the image, etc. 

### Setup your __init__ class
 - Use this to assign variables for any of the matches in your regex 

### Setup your items class
The goal here is to find the link for the image, set that to a variable, and yield that variable at the end. 

----
At this point you should have a script that if you input one url, it finds the link to the image, downloads the image. 


Now go back and refine it. I find this is a good time to figure out the directory/folder name you want applied. 

**File name:** You want your file names to be somewhat unique. If your site has unique default names, then just use those. But sometimes you need to add some uniqueness. I've worked on sites where each image has random numbers for the images, so the default filenames looked like:

>```
> 823732723.jpg
> 172943287.jpg
>```

Which is perfectly fine. I've also worked on sites where it defaulted to the artist's name, so the files did not come out unique. I started out with `data["filename"] = self.user_id` which resulted in:

>```
> artistname.jpg
> artistname.jpg `** Error - Cannot create file with duplicate name`
>```

So I had to find some other part of the URL to inject into the filename for randomness until they were sufficiently unique. In this case I changed the filename to `data["filename"] = self.user_id + '-' + self.image_id` and now I get:

>```
> artistname-4321.jpg
> artistname-5678.jpg
>```

**Folder name:** Generally you don't want all of your images in one top level folder, so you need to apply a name. Find some text on the page or in the URL, and set that to a variable. Then add that to `data` which we yield at the end. I use `data["user_id"] = self.user_id` inside items, and     `directory_fmt = ("{category}", "{user_id}")` in my initial Extractor setup. This results in:

>```
> \sitename\artistname\artistname-4321.jpg
> \sitename\artistname2\artistname2-8372.jpg
>```

Which suits me fine. Now I get one top level folder for the sitename (`category`), a subfolder for the artistname (`user_id`), and a unique filename (`self.user_id + '-' + self.image_id`).





-----
Then in your "Extractor" Class, build the pattern for your "Image" pages. 

*What is the style of url that matches when gallery-dl should recognize that it's time to look for an image?

Yield this back as "url."

Yield back "None" to the data field. 

