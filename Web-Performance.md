## Overview

Web performance shouldn’t be an afterthought, but rather something that we measure throughout the lifespan of the project.

On the frontend, page speed is impacted by:
* the number of resources loaded
* the size of the resources loaded
* whether any of those resources block further page rendering while they load

Resources may be images, videos, fonts, scripts, styles, or data.

### Render-blocking Resources
CSS (unless it is excluded via a `media` query) and JavaScript (unless it is marked as asynchronous) will block rendering of the page at the position in the document they are referenced until the resource has been fetched, parsed and (in the case of JavaScript) executed. 

### Goals
Our goals with web performance should be to:
* minimize the number of requests for resources
* minimize the size of our resources
* defer requesting as many resources as possible

## Resources
### Images
Images can carry a lot of weight and we typically load many of them. It is crucial to use the most appropriate format for each image, and use [`srcset`](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images) and a tool like [Imgix](https://imgix.com) to compress and size images responsively.

Lazy-loading images hidden below the fold (or in carousels) is also vitally important. Images are not render-blocking, but the sheer volume of requests will slow down the page, so we need to prioritise only the images that are actually visible.

**Formats**<br>
SVG: vector images<br>
PNG: images with few colors (e.g. computer-generated assets)<br>
JPEG: images with many colors (e.g. photos)<br>
WEBP: a [modern alternative](https://developers.google.com/speed/webp/) to both PNG and JPEG, offering savings of 25-34% on size

### Fonts
Webfonts bring typographical options to the web, but usually require multiple files to cover all variations needed (regular, bold, italic, etc.), and are full of characters we don’t use to boot. Worse, most browsers will not render any text at all until the font has finished downloading and is ready to use. It is crucial to provide a fallback system font so that users can see page content before the font is loaded. 

Zach Leat has a [comprehensive guide](https://zachleat.com/web/comprehensive-webfonts/) to loading webfonts with a complete breakdown of the various font loading techniques available today. Where possible, fonts should generally be loaded in stages with fallbacks, so that users first see the system font, then a critical subset of the regular webfont with faux bold and italic, then finally the full set.

### JavaScript
Expensive not just in gzipped weight sent down the wire, but in parsing and execution time. Don’t write/import more than needed!

* Only pick a JS framework/SPA when the project actually demands it
* If it does, use [code-splitting](https://webpack.js.org/guides/code-splitting/), [tree-shaking](https://developers.google.com/web/fundamentals/performance/optimizing-javascript/tree-shaking/) and [scope-hoisting](https://medium.com/adobetech/optimizing-javascript-through-scope-hoisting-2259ef7f5994)
* Choose external libraries carefully, checking with e.g. https://bundlephobia.com/
* Monitor bundle size and identify culprits with, e.g.<br>
  - https://www.npmjs.com/package/bundlesize
  - https://www.npmjs.com/package/@zeit/next-bundle-analyzer
  - https://github.com/ai/size-limit

### Styles
Inline critical CSS, load full stylesheet async.

### Data
Optimize queries for a balance between the number of requests and the size of the responses.

## Testing
### Measuring
- Measure regularly with [Lighthouse](https://developers.google.com/web/tools/lighthouse/) in Chrome Dev Tools → Audits
  - Run in an incognito window / clean profile and in production mode
  - Mobile Device, Perfomance Audit, Simulated Fast 3G, 4x CPU Slowdown
  - Reports can be saved as (private) gists and viewed with https://googlechrome.github.io/lighthouse/viewer/
  - Can include links in PRs to show before / after to verify impact of changes
- Consider incorporating into CI tests with [Lighthouse Bot](https://github.com/GoogleChromeLabs/lighthousebot)
- Also services like [WebpageTest](https://www.webpagetest.org/), [Calibre](https://calibreapp.com/) or [SpeedCurve](https://speedcurve.com)

### Performance budgets
* How do we choose what the budget metrics are and how do we set them?
* Which pages do we track?
* Which pages do users interact with most?
* Which pages are important to the business?
* Which pages are particularly slow?
* Drop off/bounce rates?

Consider using RUM (real user metrics) such as [Boomerang](https://developer.akamai.com/tools/boomerang/docs/)

## Misc
### What if we can't address potential performance issues immediately?
 - Create issues instead of comments for performance issues if we notice them in the development process