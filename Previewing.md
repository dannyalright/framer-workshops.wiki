
## See all local projects in your browser
http://localhost:8000


## View your Framer Cloud prototype without browser chrome
Especially useful for services such as [Lookback](https://help.lookback.io/recording-editing-and-sharing-research/common-questions-about-recording-editing-and-sharing-research/which-prototyping-tools-work-with-lookback-how-do-i-set-them-up).

Take your Cloud link, for example: `https://framer.cloud/nxBCT/`, and append `index.html` to the end. So the full URL slug should be:

```
https://framer.cloud/your-unique-url/index.html
```

This works because the standard `https://framer.cloud/nxBCT/` is wrapped inside of an `iframe`. The `index.html` file has the following `meta` tag that tells browsers to remove their chrome:

```
<meta name="apple-mobile-web-app-capable" content="yes">
```


