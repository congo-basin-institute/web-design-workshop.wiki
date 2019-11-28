**[HTML Elements Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)**   
Shows how to write each HTML element and to use CSS to style them. 

**[HTML Basics](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/HTML_basics)**
Introduction to get started writing HTML

--- 
## Examples

**[`<h1>-<h6>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/Heading_Elements)** heading elements  
HTML `<h1>–<h6>` elements represent six levels of section headings. `<h1>` is the highest section level and `<h6>` is the lowest. Headings form an outline of your text. You should only need to use 3-4 heading levels. 

# `<h1>This is a heading one</h1>`
## `<h2>This is a heading two</h2>`
### `<h3>This is a heading three</h3>`
#### `<h4>This is a heading four</h4>`
#### `<h5>This is a heading five</h5>`
#### `<h6>This is a heading six</h6>`

1. Avoid using heading tags to resize text. Instead, use the CSS font-size property. Headings use size to indicate their relative importance, but CSS is preferred for general-purpose resizing.
1. Avoid skipping heading levels: always start from `<h1>`, next use `<h2>` and so on.
1. You should consider avoiding using `<h1>` more than once on a page. 


--- 

[`<p>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/p) The paragraph element 
`<p>This is a paragraph tag. Use it to mark a short or long paragraph of text.</p>`

---

**[`<strong>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/strong)**  
The strong element is an inline element. Wrap the text in a strong tag to convey importance, seriousness, or urgency for its contents. 

In this example the strong element wraps around the `<strong>text of importance</strong>` tag.

**[`<b>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/b)**  
The bring to attention element is an inline element. Wrap the text in a b tag to draw the reader's attention to the element's contents. 

In this example the b or bold element wraps around the `<b>text to draw your attention</b>` tag.



--- 

_[`<em>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/em)_  
The `<em>` or emphasis tag `<em>wraps around</em>` text to add _emphasis_.

_[`<i>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/i)_  
The HTML `<i>` element represents a range of text that is set off from the normal text for some reason. Some examples include technical terms, foreign language phrases, or fictional character thoughts. It is typically displayed in italic type.


---

## HTML markup for a book citation

### Code:  

`<p>`Tabi M.K., Tonfack L.B., `<strong>`Ntsomboh-Ntsefong G.`</strong>`, Bilal A.M., Ngando E.G.F., Ngaha D., Njembele C., Kato N.S. & Youmbi E., 2016. Mature zygotic embryo rescue improves in vitro germination and seedling production in high value oil palm (Elaeis guineensis Jacq.) cultivars. `<em>`Industrial Crops and Products`</em>`, 94 : 445-453.`</p>`

### Renders as   
<p>Tabi M.K., Tonfack L.B., <strong>Ntsomboh-Ntsefong G.</strong>, Bilal A.M., Ngando E.G.F., Ngaha D., Njembele C., Kato N.S. & Youmbi E., 2016. Mature zygotic embryo rescue improves in vitro germination and seedling production in high value oil palm (Elaeis guineensis Jacq.) cultivars. <em>Industrial Crops and Products</em>, 94 : 445-453.</p>


