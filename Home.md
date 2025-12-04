## Welcome to the demo-basic-java-20251203 wiki!

```mermaid
classDiagram
    class Book {
        -int id
        -String title
        -double basePrice
        +Book(int id, String title)
        +int getId()
        +String getTitle()
        +double getBasePrice()
    }

    class ShoppingBasket {
        -List~Book~ books
        +ShoppingBasket()
        +void addBook(Book book)
        +void removeBook(Book book)
        +List~Book~ getBooks()
        +int getTotalBookCount()
        +Map~Integer, Integer~ getBookCountByTitle()
    }

    class DiscountRule {
        -int numberOfDifferentBooks
        -double discountPercentage
        +DiscountRule(int numberOfDifferentBooks, double discountPercentage)
        +int getNumberOfDifferentBooks()
        +double getDiscountPercentage()
        +double calculateDiscountedPrice(double totalPrice)
    }

    class DiscountStrategy {
        -List~DiscountRule~ discountRules
        +DiscountStrategy()
        +void addDiscountRule(DiscountRule rule)
        +DiscountRule getDiscountRule(int numberOfBooks)
        +List~DiscountRule~ getAllDiscountRules()
    }

    class BookGroup {
        -Set~Integer~ bookIds
        -int size
        +BookGroup()
        +void addBook(int bookId)
        +boolean contains(int bookId)
        +int getSize()
        +Set~Integer~ getBookIds()
        +double calculatePrice(double basePrice, DiscountRule rule)
    }

    class PriceCalculator {
        -DiscountStrategy discountStrategy
        +PriceCalculator(DiscountStrategy discountStrategy)
        +double calculateTotalPrice(ShoppingBasket basket)
        -List~BookGroup~ optimizeBookGroups(Map~Integer, Integer~ bookCounts)
        -double calculateGroupsPrice(List~BookGroup~ groups)
    }

    class PotterKataApplication {
        +static void main(String[] args)
        +static DiscountStrategy initializeDiscountStrategy()
    }

    ShoppingBasket "1" --> "*" Book : contains
    PriceCalculator "1" --> "1" DiscountStrategy : uses
    PriceCalculator "1" --> "1" ShoppingBasket : calculates price for
    DiscountStrategy "1" --> "*" DiscountRule : contains
    PriceCalculator ..> BookGroup : creates and uses
    BookGroup ..> DiscountRule : applies
    PotterKataApplication ..> PriceCalculator : uses
    PotterKataApplication ..> ShoppingBasket : creates
    PotterKataApplication ..> DiscountStrategy : initializes
```