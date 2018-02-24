`@Find` annotation is the marker to inject a field into an instance of `Component`, `Page`, or a `PageTemplate`. All the types will be eagerly loaded (once the page is created), except for WebElement. To lazy-load an element, use `Supplier<T>` as the type. To mark a field as an optional, use `Optional<T>` as type.  A find can inject a List or a single element.

### Single element field
```java
@Find(".product-details.page-title > .name") // eagerly loaded
private String name;

@Find(".product-details.page-title > .name") // lazily-loaded
private Supplier<String> name;

@Find(".product-details.page-title > .name") // eagerly-loaded, optional field
private Optional<String> name;

@Find(".product-details.page-title > .name") // lazily-loaded, optional field
private Supplier<Optional<String>> name;
```
### List field
```java
@Find(".product__listing.product__list .product__list--item") // eagerly-loaded
public List<ProductListItem> products;

@Find(".product__listing.product__list .product__list--item") // lazily-loaded
public Supplier<List<ProductListItem>> products;

@Find(".product__listing.product__list .product__list--item") // eagerly-loaded, optional field
public Optional<List<ProductListItem>> products;

@Find(".product__listing.product__list .product__list--item")
public Supplier<Optional<List<ProductListItem>>> products; // lazily-loaded, optional field
```

Here are the types that can be injected using `@Find` annotation
- `String` - `getText()` value of element
```java
@Find(".selector")
private String value
```

- `Integer` - `getText()` but strips all non-numeric characters
```java
@Find(value = ".selector", transform = TransformType.IntegerOnly)
private Integer value
```

- `Long` - `getText()` but strips all non-numeric characters
```java
@Find(value = ".selector", transform = TransformType.LongOnly)
private Long value
```

- `Double` - `getText()` but strips all non-numeric + '.' characters
```java
@Find(value = ".selector", transform = TransformType.DoubleOnly)
private Double value
```

- `WebElement` - always get's loaded lazily via proxy
```java
@Find(".selector")
private WebElement value
```

- `<T extends Component>` - eagerly loaded
```java
@Find(".selector")
private Pagination value
```

- `List<T>` - where T is the types defined above
```java
@Find(".product__listing.product__list .product__list--item")
private List<ProductListItem> products;
```

- `Optional<T>` - where T is the types defined above, will not fail if element cannot be found on the page
```java
@Find(".selector")
private Optional<Pagination> value
```

- `Supplier<T>` - where T is the types defined above, lazy-loads the element, WILL fail if element cannot be found on the page
```java
@Find(".selector")
private Supplier<Pagination> value
```
