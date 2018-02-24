#### Extend `Component` Object
A component needs to extend the `com.codingzombies.support.ui.Component` class. 

```java
public class Pagination extends Component {
    public Pagination(WebDriver driver, WebElement delegate) {
        super(driver, delegate);
    }
}
```

#### Adding component properties
See [Find](https://github.com/codezombies/hybris-b2c-e2e/wiki/Find) section on what can be added as a property or field in a component. See below for an example of Pagination component with fields defined under it.
```java
public class Pagination extends Component {

    @Find(".pagination-prev > a")
    private Link previousPageLink;
    
    @Find(".pagination-next > a")
    private Link nextPageLink;
    
    @Find(value = "li.active", transform = TransformType.IntegerOnly)
    private Integer currentPage;

    public Pagination(WebDriver driver, WebElement delegate) {
        super(driver, delegate);
    }

    public void gotoPreviousPage() {
        this.previousPageLink.click();
    }

    public void gotoNextPage() {
        this.nextPageLink.click();
    }

    public int getCurrentPage() {
        return currentPage;
    }
}
```

#### `Component` has the following methods that can be used 
- `By $by(String selector)` - returns a `By` object using the given [selector](https://github.com/codezombies/hybris-b2c-e2e/wiki/Selectors)    
- `WebElement $(String selector)` - returns a `WebElement` object using the given [selector](https://github.com/codezombies/hybris-b2c-e2e/wiki/Selectors) 
- `<T> T $(String selector, Class<T> clazz)` - returns an instance of clazz using the given [selector](https://github.com/codezombies/hybris-b2c-e2e/wiki/Selectors) 
- `List<WebElement> $$(String selector)` - returns a list of `WebElement` using the given [selector](https://github.com/codezombies/hybris-b2c-e2e/wiki/Selectors) 
- `<T> List<T> $$(String selector, Class<T> clazz)` - returns a list of clazz using the given [selector](https://github.com/codezombies/hybris-b2c-e2e/wiki/Selectors)
- `WebElement getDelegate()` - returns the underlying `WebElement`
- `String getText()` - returns the text inside the element
- `File getScreenshot()` - returns a `File` representing the screenshot of the `WebElement`. NOTE: not all WebDriver implementation supports taking a screenshot and they have different implementation on how and what screenshots to take

Aside from the methods mentioned above, the `EnhancedWebDriver` object can also be retrieved via a `driver` variable.