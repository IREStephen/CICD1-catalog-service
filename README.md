This lab does manage the product catalog 
The port is 8081
End points are the GET /api/products and the POST /api/products
This service stores any product in the List<Product>

db<>fiddle link: https://dbfiddle.uk/Oqn3hZhu

Lab 5

Product has a link to Category 

so now POST /products needs an existing categoryId:

If categoryId isn't there it just wont make a product


Lab 9

The Reflection questions

1. What is the difference between @Mock and @MockitoBean (or @MockBean)?
@Mock is plain Mockito and creates a mock object with no Spring involved. @MockitoBean creates a Mockito mock and puts it into the Spring application context, replacing the real bean, so Spring can inject it into the controller in a @WebMvcTest.

2. Why does ProductServiceTest mock two repositories?
ProductService needs both ProductRepository and CategoryRepository in its constructor. Mocking both lets @InjectMocks build the real service and lets us control what each one returns, with no database.

3. Why would an HTTP 200 assertion alone be insufficient for the minimum-price endpoint?
A 200 only means the request worked. It does not check that the right products came back in the JSON or that the price was passed to the service correctly, so it could return an empty or wrong list and still pass.

4. Why does the unknown-category test verify that save() is never called?
It proves that an invalid category stops the method before anything is saved, so no product without a valid category ends up in the database. Checking the exception alone would not show that.

5. Would these tests detect an incorrect JPQL JOIN in ProductRepository? What type of test would be needed?
No because The repository is mocked, so the JPQL query is never run. A JPA integration test (for example @DataJpaTest with H2) that saves real data and runs the query would be needed.
