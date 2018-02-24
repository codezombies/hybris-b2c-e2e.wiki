#### Extend `Page` Object
Every Page object needs a PageTemplate, make sure to define a [PageTemplate](https://github.com/codezombies/hybris-b2c-e2e/wiki/Creating-A-Page-Template) before creating a Page. See [Creating A Page Template](https://github.com/codezombies/hybris-b2c-e2e/wiki/Creating-A-Page-Template) article.

```java
import com.codingzombies.support.ui.Page;

public class HomePage extends Page<DefaultTemplate> {
    public HomePage(WebDriver driver) {
        super(driver);
    }
}
```

#### Adding page properties
See [Find](https://github.com/codezombies/hybris-b2c-e2e/wiki/Find) section on what can be added as a property or field in a page. See below for an example of Listing page with fields defined under it.
```java
public class ListingPage extends Page<DefaultTemplate> {

    public ListingPage(WebDriver driver) {
        super(driver);
    }

    @Find(".pagination-bar.top select")
    public Select sortBy;

    @Find(".pagination-bar.top .pagination")
    public Optional<Pagination> pagination;
            
    @Find(".product__listing.product__list .product__list--item")
    public Supplier<List<ProductListItem>> products;
 
    @Find("#product-facet")
    public Optional<Supplier<SearchFacets>> facets;
    
    @Find(value = ".pagination-bar-results", transform = TransformType.LongOnly)
    private Long totalResults;
    
    public long getTotalResults() {
        return totalResults;
    }
    
}
```

#### `Page` has the following methods that can be used 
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
- `File getScreenshot()` - returns a `File` representing the screenshot of the page. NOTE: not all WebDriver implementation supports taking a screenshot and they have different implementation on how and what screenshots to take
- `T getTemplate()` - returns an instance of the template defined on the `Page` object

Aside from the methods mentioned above, the `EnhancedWebDriver` object can also be retrieved via a `driver` variable as well as the `PageTemplate` using the `template` variable.