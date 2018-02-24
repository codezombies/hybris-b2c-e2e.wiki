#### Extend `Page` Object
Every Page object needs a PageTemplate, make sure to define a PageTemplate before creating a Page

```java
import com.codingzombies.support.ui.Page;

public class HomePage extends Page<DefaultTemplate> {
    public HomePage(WebDriver driver) {
        super(driver);
    }
}
```

#### `PageTemplate` has the following methods that can be used 
- `By $by(String selector)` - returns a `By` object using the given [selector](https://github.com/codezombies/hybris-b2c-e2e/wiki/Selectors)    
- `WebElement $(String selector)` - returns a `WebElement` object using the given [selector](https://github.com/codezombies/hybris-b2c-e2e/wiki/Selectors) 
- `<T> T $(String selector, Class<T> clazz)` - returns an instance of clazz using the given [selector](https://github.com/codezombies/hybris-b2c-e2e/wiki/Selectors) 
- `List<WebElement> $$(String selector)` - returns a list of `WebElement` using the given [selector](https://github.com/codezombies/hybris-b2c-e2e/wiki/Selectors) 
- `<T> List<T> $$(String selector, Class<T> clazz)` - returns a list of clazz using the given [selector](https://github.com/codezombies/hybris-b2c-e2e/wiki/Selectors)
- `WebDriver getDelegate()` - returns the underlying `WebDriver`
- `WebDriverWait getWait()` - returns an instance of `WebDriverWait`
- `Actions getActions()` - returns an instance of `Actions`
- `JavascriptExecutor getJavascript()` - returns an instance of JavascriptExecutor
- `String getTitle()` - returns current page title
- `String getCurrentUrl()` - returns current page url

Aside from the methods mentioned above, the `EnhancedWebDriver` object can also be retrieved via a `driver` variable.