## <a name="Testing">Testing</a>
We are using JUnit 4.4 for testing and PowerMock + Mockito for stubs and mocks.

### Best Practices for Unit tests
- Do NOT write all the tests in a single function. create a test function per test (test small pieces of functionality)
- Test significant functionality (not creating an object and checking if the name is correct)
- Write asserts with meaningful messages in case of failures

`assertEquals("Active Pokemon should be evolved type", "stage-one", pokemon.getType());`

### Using JUnit Annotations
- Use `@BeforeClass` for things that only need to be setup once before all the tests (Cards and Abilities Database for example)
- Use `@Before` for things that need to be setup before EACH test (Getting a new hand of cards for example)
- Use `@After` and `@AfterClass` for any tear down

### Mocking and Stubbing 
#### Mocking normal class instances
Use mockito to mock the class

`Player mockPlayer = Mockito.mock(Player.class);`

From there you can mock and stub your method with Mockito

`Mockito.when(mockPlayer.setEnergyInPokemon()).thenReturn(0);`

_The use of mocks and stubs is very useful for tricking a function that requires some UI input from the player_

### Mocking static methods
We use PowerMock to mock and stub Static methods in classes (Like functions in the controller that call the UI)

1 Annotate the Test class with : 

```
@RunWith(PowerMockRunner.class)
@PrepareForTest(ClassWithStatic.class)
```
2 Mock the static class with PowerMock

`PowerMockito.mockStatic(ClassWithStatic.class);`

3 mock or stub the static methods

**CAUTION: methods mocked with Mockito.when(...).thenReturn(...),  still execute the method but return the "thenReturn" result. To completely cut the execution of a method and return the desired result use the stub and method API from PowerMock**

[@see PlayerTest.java](https://github.com/DrunkDutch/comp-354/blob/master/src/test/java/com/dmens/pokeno/PlayerTest/PlayerTest.java) 