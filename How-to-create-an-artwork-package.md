## How to create an art work package

The artworks on css-art.com use a directory based package format with a `package.json` file. The CSS and HTML are separated into individual files and it is possible to add links to your website, social media, avatar, original source URL, codepen etc.

An example artwork package can be found on the following URL

https://github.com/style-tools/css-art.com/tree/master/artwork/aku-aku-css-art

```json
{
    "name": "aku-aku-css-art",
    "version": "1.0.0",
    "title": "Aku Aku CSS art",
    "description": "Crash Bandicoot: Responsive Aku Aku in CSS",
    "author": {
        "name": "João Santos",
        "avatar": "https://s.cdpn.io/profiles/user/16670/512.jpg?1502727078",
        "web": "https://jotavejv.github.io",
        "social": [{
            "title": "Codepen",
            "url": "https://codepen.io/jotavejv/"
        }, {
            "title": "Twitter",
            "url": "https://twitter.com/_jotavejv"
        }, {
            "title": "Google+",
            "url": "https://plus.google.com/u/2/communities/118377057769827266257"
        }]
    },
    "html": "aku-aku-css-art.html",
    "css": ["aku-aku-css-art.css"],
    "js": "",
    "thumbnail": "thumbnail.png",
    "splash": "splash.png",
    "keywords": ["animated", "css painting"],
    "original": "https://codepen.io/jotavejv/pen/VzyaeV",
    "codepen": "https://codepen.io/jotavejv/pen/VzyaeV"
}
```

It may be most easy to copy an artwork directory locally and edit the files.

```bash
git clone https://github.com/style-tools/css-art.com.git
```

The artworks are located in the directory `/artwork/`.

**About CSS-ART.COM:**

The website is visited by thousands of people per week with 80% entering the website with a search related to CSS art. In the past year the website was visited from 177 countries.

![Screenshot_2021-09-30 Analytics](https://user-images.githubusercontent.com/8843669/135505499-545d83ca-6cd9-4263-848f-d86364f7d526.png) ![Screenshot_2021-09-30 Analytics(1)](https://user-images.githubusercontent.com/8843669/135505484-09258be0-4e03-44f4-98b7-59c7844ccd4c.png) 

![Screenshot_2021-09-30 css art - Google Search](https://user-images.githubusercontent.com/8843669/135506708-deee3788-865a-4064-90c4-145d244768a0.png)