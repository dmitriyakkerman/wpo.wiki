## Web Vitals guide
https://web.dev/vitals/

## First Contentful Paint (FCP) improving

FCP is the time after which the user will see at least some content of your site on his screen.
In most cases this content is text and images.

Therefore, to reduce the time to First Contentful Paint, we need some text or image to render faster.
It seems it is more logical to start with accelerating the rendering of texts, since they are already in the HTML-code: there is no need to make separate requests.

Most often browsers do not display text that is written in a custom font at all until the font file is loaded.

![](https://pbs.twimg.com/media/EwsFGSHWQAUAmFo?format=jpg&name=4096x4096)

The download chronology for most sites looks like this: the browser downloads and parses HTML, finds a link to a CSS file in it and loads it, finds a font-face block in the CSS code and downloads the font file.

So you can speed up the appearance of the text by shortening the chain of critical requests, "telling" the browser about the font at the stage of parsing the page itself. The font download will start earlier and the text will appear on the screen faster.

![](https://pbs.twimg.com/media/EwsJGSxXIAMni2c?format=jpg&name=large)

Fortunately, there is a font-display CSS property that can be used to tell the browser to display text in a different font (from the font-family chain) while the font file is downloading.

![](https://pbs.twimg.com/media/EwsJci2WUAMN3YT?format=jpg&name=large)

With font-display: swap enabled, texts will be rendered on the page immediately after loading the CSS code.

![](https://pbs.twimg.com/media/EwsJnU4XAAQ8aqb?format=jpg&name=4096x4096)

## Time to Interactive и Blocking Time improving

Open the "Performance" tab in DevTools, enable emulation of a slow CPU (you can also slow down the connection) and record the first seconds of page load.

![](https://pbs.twimg.com/media/EwTrXZSWEAE3HRM?format=jpg&name=large)

Expand the "Main" section and find the tasks marked with shading - they block the main thread the most and greatly interfere with the rendering of the page.

![](https://pbs.twimg.com/media/EwTr_p-WQAkMTIV?format=png&name=large)

In most cases, the call chains that you will see inside these tasks refer to blocks that do not appear in the first viewport at all.

Just make their code run only when the user scrolls to related elements. For example using the IntersectionObserver API

![](https://pbs.twimg.com/media/EwTwsrAXIAIYPem?format=jpg&name=large)
