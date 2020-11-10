## Code Review Checklist

1. Functionality.
   * The code actually does what it was supposed to do.
2. Readability and Maintainability.
   * Naming for variables actually reflect the thing they represent.
   * Confusing sections of code such as documented, commented are understandable.
3. URL Handler.
   * All of the navigation links can work correctly and routing to the right page.
   * If you redirect a wrong URL, it should show you a 404 page.
4. Testing.
   * The tests cover a good amount of test cases.
   * The code should pass all tests.
   * Implement most of the code (Codecov >= 80%).
   * Travis CI ran all of the test and the build must pass.
5. Template design.
   * Templates should show the right info to the right page.
   * If you create a new template design, it should fit with the overall design style.
   * When the user resizes the  browser window, all of the pages can show detail properly.(user-friendly)
6. Authentication.
   * Users can sign up and login.
   * When a user signs up, the information recorded to the database.
   * Users can not delete that event if they are not creating it.(even if you hard code in URL, you can not delete the event)
