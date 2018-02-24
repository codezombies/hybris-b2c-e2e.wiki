#### Extend `PageTemplate` Object

```java
import com.codingzombies.support.ui.PageTemplate;

public class DefaultTemplate extends PageTemplate {
    public DefaultTemplate(WebDriver driver) {
        super(driver);
    }
}
```


#### Adding template properties
See [Find](https://github.com/codezombies/hybris-b2c-e2e/wiki/Find) section on what can be added as a property or field in a page. See below for an example of a Template with fields defined under it.
```java
public class DefaultTemplate extends PageTemplate {

    public DefaultTemplate(WebDriver driver) {
        super(driver);
    }

    @Find("#js-site-search-input")
    public InputSearch searchInput;

    @Find(".js_search_button")
    public Button searchButton;

    @Find(".nav__links--account a")
    public Link signIn;

    @Find(".js-site-logo img")
    public Image logo;

    @Find("nav.navigation.navigation--bottom")
    public Navigation headerNavigation;

    @Find(".navigation .desktop__nav .nav-cart")
    public MiniCart miniCart;
    
    @Find(".footer__top .footer__left")
    public Navigation footerNavigation;

    @Find("#lang-selector")
    public Select languageSelector;

    @Find("#currency-selector")
    public Select currencySelector;

    @Find(".breadcrumb-section .breadcrumb")
    public Optional<Breadcrumbs> breadcrumbs;

    @Find(".ui-autocomplete")
    public WebElement autocompleteContainer;

    public void search(String text) {
        searchInput.search(text);
        searchButton.submit();
    }

    public void searchAutoComplete(String text, String selector) {
        searchInput.search(text);
        WebElement autocomplete = getWait().until(ExpectedConditions.visibilityOf(autocompleteContainer));
        autocomplete.findElement($by(selector)).click();
    }

    public void changeCurrency(String currency) {
        currencySelector.selectByVisibleText(currency);
    }

    public void changeLanguage(String language) {
        languageSelector.selectByVisibleText(language);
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