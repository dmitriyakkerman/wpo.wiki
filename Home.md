## Web Vitals guide
https://web.dev/vitals/

## First Contentful Paint (FCP) improving

FCP is the time after which the user will see at least some content of your site on his screen.
In most cases this content is text and images.

Therefore, to reduce the time to First Contentful Paint, we need some text or image to render faster.
It seems it is more logical to start with accelerating the rendering of texts, since they are already in the HTML-code: there is no need to make separate requests.

Most often browsers do not display text that is written in a custom font at all until the font file is loaded.

The download chronology for most sites looks like this: the browser downloads and parses HTML, finds a link to a CSS file in it and loads it, finds a font-face block in the CSS code and downloads the font file.

So you can speed up the appearance of the text by shortening the chain of critical requests, "telling" the browser about the font at the stage of parsing the page itself. The font download will start earlier and the text will appear on the screen faster.

![](https://pbs.twimg.com/media/EwsJGSxXIAMni2c?format=jpg&name=small)

Fortunately, there is a font-display CSS property that can be used to tell the browser to display text in a different font (from the font-family chain) while the font file is downloading.

![](https://pbs.twimg.com/media/EwsJci2WUAMN3YT?format=jpg&name=large)
