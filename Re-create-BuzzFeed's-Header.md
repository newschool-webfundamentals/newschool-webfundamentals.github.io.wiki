#### What
![](https://i.imgur.com/Kje109u.png)
![](https://i.imgur.com/vuQa50O.png)

#### How
1. In a new folder, create index.html, style.css and reset.css files.
2. Copy the HTML below and put it in your index.html file
3. Copy the CSS below and put it in your reset.css file
4. [Link](https://www.w3schools.com/tags/tag_link.asp) your reset and empty style css files to your html, remember to put this code in the head of your file. The reset link should come first, followed by the style link.
5. Recreate the header by styling the h1. Change the color to red and the font-wight to be bold.
6. Change the background of the unordered list to be be grey
7. Change the list items to display inline
8. Use margin and padding to add space between the list items

### Bonus
- Add the [Add the Montserrat font to your file](https://www.google.com/fonts#UsePlace:use/Collection:Montserrat)

#### Resources
```html
<!doctype html>
<html>
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <title>BuzzFeed</title>
  </head>
  <body>
    <header>
      <h1>BuzzFeed</h1>
      <div class="navbar">
        <ul>
          <li>News</li>
          <li>Video</li>
          <li>Quizzes</li>
          <li>Food</li>
          <li>DIY</li>
          <li>More</li>
        </ul>
      </div>
    </header>
  </body>
</html>

```

```css
/* http://meyerweb.com/eric/tools/css/reset/ 
   v2.0 | 20110126
   License: none (public domain)
*/

html, body, div, span, applet, object, iframe,
h1, h2, h3, h4, h5, h6, p, blockquote, pre,
a, abbr, acronym, address, big, cite, code,
del, dfn, em, img, ins, kbd, q, s, samp,
small, strike, strong, sub, sup, tt, var,
b, u, i, center,
dl, dt, dd, ol, ul, li,
fieldset, form, label, legend,
table, caption, tbody, tfoot, thead, tr, th, td,
article, aside, canvas, details, embed, 
figure, figcaption, footer, header, hgroup, 
menu, nav, output, ruby, section, summary,
time, mark, audio, video {
	margin: 0;
	padding: 0;
	border: 0;
	font-size: 100%;
	font: inherit;
	vertical-align: baseline;
}
/* HTML5 display-role reset for older browsers */
article, aside, details, figcaption, figure, 
footer, header, hgroup, menu, nav, section {
	display: block;
}
body {
	line-height: 1;
}
ol, ul {
	list-style: none;
}
blockquote, q {
	quotes: none;
}
blockquote:before, blockquote:after,
q:before, q:after {
	content: '';
	content: none;
}
table {
	border-collapse: collapse;
	border-spacing: 0;
}
```