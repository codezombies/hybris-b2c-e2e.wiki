We are using smart selectors all throughout the codebase. When we use the `Find` annotation or using inherited methods like `$by(selector)`, `$(selector)`, `$$(selector)`, we use smart selectors.

Here are the rules for our selector and what they translate into in Selenium.
1. if selector string starts with `#`, then we are using `By.id`
2. if selector string starts with `=`, then we are using `By.partialLinkText`
3. if selector string starts with `==`, then we are using `By.linkText`
4. if selector string starts with `//` or `./`, then we are using `By.xpath`
5. if selector doesn't fall into any of the rules above, then we are using `By.cssSelector`

Here's the implementation of the `Selector` class which translates all the selectors.

```java
public final class Selector {
    private Selector() {}
    public static By $by(String selector) {
        if(selector.startsWith("#")) {
            return By.id(selector.substring(1));
        }
        else if (selector.startsWith("=")) {
            return By.partialLinkText(selector.substring(1));
        }
        else if (selector.startsWith("==")) {
            return By.linkText(selector.substring(2));
        }
        else if (selector.startsWith("//") || selector.startsWith("./")) {
            return By.xpath(selector);
        }

        return By.cssSelector(selector);
    }   
}
```