## How It Works

The `svg` banner at the top of my profile repository takes advantage of the way browsers render svg images to enable the use of HTML+CSS+JS in a single HTML page which is embedded in the SVG tag itself. 

If you try to download the image and view it with a local SVG image gallery application or even use Inkscape/Illustrator to view it, you will find it doesn't render at all. **That is because GitHub renders `.svg` images as normal HTML files, using the XHTML format, but that is not exactly the case with desktop applications or even your browser.** Therefore to use the same sort of SVG banner, you can either iteratively render it on GitHub, making changes then committing it and seeing how they look or do local edits using a text editor that will require you to push the changes to check out they work. Yes, that is a bit cumbersome of a process to do for each and every change made to the image as compared to the workflow of normal web development as well as being pretty hacky but that is how it works. 

## Animations

One reason I endure the cumbersome workflow described above is it enables me to utilize some rather cool animations in my banner image that provide a unique, glitchy effect that reminds me of early digital cable in the late 90s. These are applied and defined with CSS and JS that is applied to specific HTML elements as is normal for these sorts of animations in HTML for reasons described above. 

## SVG Background within the SVG Banner (or, SVG Inception) 

Using the background field of the CSS selectors providing the banner's background and the CSS encoded SVG image of a circuit board generously provided by [Hero Patterns](https://heropatterns.com/), I have utilized an SVG background within the SVG banner in what is a somewhat funny and tongue tying means of giving the banner some additional stylistic pop without much additional overhead other than modifying the svg background's parameters slightly to suit my taste. Credit is due to the original author for the image and the idea. 