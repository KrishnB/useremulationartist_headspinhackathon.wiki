Adding a new test is quite simple in this framework, you dont have to worry about how driver is initialised and passed to pages.

## Step 1: 
Create a new test in `src/test/java` folder

## Step 2:

Extend the test to `BaseTest.java` to initialise test flow.

## Step 3: 
Create pages extending `BasePage.java`

## Examples

Test:

```
public class HotelBookingTest extends BaseTest {

    @Inject
    Customer customerProvider;

    public void customerShouldBeAbleToBookAHotel() throws InterruptedException {
        HomePage homePage = getPage(HomePage.class);
        Customer customer = customerProvider.init();
        homePage.getUserSectionComponent()
                .navToLogin()
                .login(customer.getCredentials())
                .getMenuComponent()
                .navToMenu(customer.getBookingDetails().getBookingType())
                .getBookingPlannerComponent(customer.getBookingDetails().getBookingType())
                .makeBooking(customer.getBookingDetails().getBookingType().getBookingPlanner())
                .applyFilters(customer.getBookingDetails().getBookingFilters())
                .selectListing(customer.getBookingDetails())
                .bookNow(customer.getBookingDetails());

    }
}
```

Page:

```
public class LaunchPage extends BasePage {

    @Inject
    @Url
    String url;

    @Inject
    Site site;


    public void launch() {
        log("launches site "+url);
        get(url);
    }

    public Site getSiteDetails() {
        Site siteDetails = site.toBuilder().title(title()).build();
        log("verifies site details "+siteDetails.toString());
        return siteDetails;
    }
}
```
 