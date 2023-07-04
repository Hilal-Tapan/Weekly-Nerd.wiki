# Exploring the Power of the :has Selector in CSS
CSS (Cascading Style Sheets) is a powerful language that allows developers to style and design web pages. Over the years, CSS has evolved and introduced various selectors to target specific elements. One such selector is :has, which provides a way to select elements based on their descendants. During the minor Web Development I was introduced to the :has selector and it really opened my mind. You can achieve so much with it without using javascript.

In this article, we will explore the :has selector, its syntax, and practical use cases.

## Understanding the :has Selector:
The :has selector is a relatively new addition to CSS, introduced in the Level 4 Selectors specification. It allows you to select an element if it contains one or more elements that match a specific selector. In other words, it lets you apply styles to an element based on the presence of certain child elements within it.

## Syntax:
The syntax for the :has selector is as follows:

``` css
parent:has(child)
```

Here, parent represents the element you want to select, and child represents the selector for the element(s) you want to check for within the parent. If the parent element contains one or more child elements that match the specified selector, it will be selected.

Example Usage:
Let's consider a simple HTML structure to demonstrate the usage of the :has selector:

```html
<div class="container">
  <h2>Container Title</h2>
  <p>Some text inside the container</p>
  <ul>
    <li>List item 1</li>
    <li>List item 2</li>
    <li>List item 3</li>
  </ul>
</div>
```

Now, suppose we want to apply a special style to the <div> elements that contain an unordered list (<ul>). We can achieve this using the :has selector in CSS:

```css
div:has(ul) {
  background-color: lightblue;
}
In the above example, any <div> element that contains an <ul> will have a light blue background color applied to it.
```

But there are many ways to use it:
```css
.selector:has(.class) { ... }
.selector:has(#id) { ... }
.selector:has(div) { ... }
```

## Chainability
You can chain multiple :has() pseudo-classes one after the other whenever you see fit. The code below demonstrates how this chaining works:

```css
.selector:has(div):has(.class):has(#id) {
  ...
}
```

## Compatibility and Browser Support:
As of the time of writing this article, the :has selector is not widely supported by all browsers. However, some modern browsers like Firefox have started to implement it. It is essential to check the current browser support and consider using alternative approaches or JavaScript-based solutions if broad compatibility is a requirement.

If you use chrome you can set the Experimental Web Platform features to Enabled and you’re good to go. Relaunch the browser and you can work with CSS :has() in your Chrome browser.

## Alternative Approaches:
If the :has selector is not supported by your target audience or browser, you can achieve similar functionality using JavaScript or jQuery. By manipulating the DOM, you can check for the presence of specific elements and apply styles accordingly. However, keep in mind that JavaScript-based solutions might have performance implications, and the :has selector offers a more straightforward and efficient approach when supported.

## What is not possible with :has?
The :has selector in CSS has a specific purpose, but there are certain limitations and use cases where it may not be suitable or applicable. Here are a few scenarios where the :has selector falls short:

- Styling Descendants of the Selected Element:
The :has selector allows you to select the parent element based on the presence of specific child elements. However, it doesn't provide a way to style the actual descendants of the selected parent element. For example, you cannot directly style the child elements of the selected parent using the :has selector alone.

- Selecting Non-descendant Elements:
The :has selector is designed to select elements based on their descendants. It cannot be used to select elements that are not descendants of the parent. For instance, you cannot use the :has selector to target sibling elements, previous or subsequent siblings, or elements located elsewhere in the document structure.

- Complex Combinations and Nested Selectors:
While the :has selector allows you to target elements based on the presence of specific child elements, it doesn't support complex combinations or nested selectors within the :has parentheses. For instance, you cannot use combinators like > (child selector) or ~ (general sibling selector) directly inside the :has selector.

When faced with scenarios where the :has selector is not applicable or falls short, you can explore alternative solutions.

## Conclusion:
The :has selector in CSS opens up new possibilities for targeting elements based on their descendants. It provides a concise and powerful way to apply styles to parent elements that contain specific child elements. Although its support is limited, the :has selector demonstrates the evolution of CSS and its commitment to enhancing selectors for developers. When supported, it can streamline your stylesheets and simplify the selection process. As browser support improves, the :has selector is expected to become an essential tool in a front-end developer's toolkit.

Remember to always check for browser compatibility and consider fallback options if necessary. With a solid understanding of the :has selector, you can leverage its power to create more flexible and expressive CSS styles.

### References
- Mozilla. (n.d.). :has. MDN Web Docs. Retrieved from https://developer.mozilla.org/en-US/docs/Web/CSS/:has

- CSS-Tricks. (n.d.). The :has Selector. Retrieved from https://css-tricks.com/the-css-has-selector/

- McKenney, D. (2021, May 12). An advanced guide to the CSS :has selector. LogRocket Blog. Retrieved from https://blog.logrocket.com/advanced-guide-css-has-selector/

- Apple Inc. (2021, August 6). CSS :has pseudo-class. WebKit. Retrieved from https://webkit.org/blog/13096/css-has-pseudo-class/





