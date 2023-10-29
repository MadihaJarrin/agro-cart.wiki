# Unit testing
Unit testing is a software testing technique in which individual components or units of a software application are tested in isolation to ensure that they work as expected. As i use JavaScript in my project, One of the most commonly used tools for unit testing in JavaScript is Jest.
* For Test Runner and Assersion library  we will use jets rather than mocha & chia because of the simplicity and popularity of **JEST.** 
* As a Headless Browser, we'll use **Pippetteer** 


![](https://github.com/MadihaJarrin/agro-cart/blob/main/wiki_images/unit%20testing.png)

## Jest
As I use JavaScript, which is a functional programming language, so for each function test of this language is called testing for my project, along with the built-in assert library or libraries like Chai for assertions.

## **Function for fetching my cart that data comes from mongodb database.**
### Here, I'm testing two scenarios for Cart page: 
one where the user is not authenticated (empty cart) and one where the user is authenticated (user's cart data is returned). We're using Jest's mocking capabilities to mock the behavior of useContext and useQuery to simulate different scenarios.

    `// Mock to return the user & loading values`
    `useContext.mockReturnValue({ user, loading });`

    `// Mock to return an empty cart`
    `useQuery.mockReturnValue({ data: [], refetch: jest.fn() });`

    `// Render the custom hook`
    `const { result } = renderHook(() => useCart());`

    `// Verify result is an empty cart & the fetch function`
    `expect(result.current[0]).toEqual([]);`
    `expect(typeof result.current[1]).toBe("function");`

***

    `// Mock to return the user's cart data`
    `useQuery.mockReturnValue({ data: mockCartData, refetch: jest.fn() });`

    `// Render the custom hook`
    `const { result } = renderHook(() => useCart());`

    `// Verify result matches the user's cart data & fetch function`
    `expect(result.current[0]).toEqual(mockCartData);`
    `expect(typeof result.current[1]).toBe("function");`

![](https://github.com/MadihaJarrin/agro-cart/blob/main/wiki_images/useCart.png)


## **Function for fetching my categories that data comes from mongodb database.**
## I'm testing two scenarios for Categories Page: 
* one where the data is successfully fetched (loading is set to false, and the list of categories is returned) 
* and another where the data fetching fails (loading is set to true, and an empty list is returned). We use Jest's mocking capabilities to mock the fetch function and control its behavior during testing.


    `// Wait for the hook to update after fetching data`
    `await waitForNextUpdate();`

    `// Verify result contains the list  and loading is set to false`
    `expect(result.current[0]).toEqual([{ id: 1, name: "Category 1" }, { id: 2, name: "Category 2" }]);`
    `expect(result.current[1]).toBe(false);`

***
    `// Wait for the hook to update after attempting to fetch data`
    `await waitForNextUpdate();`

    `// Verify that the result contains an empty list and loading is set to true`
    `expect(result.current[0]).toEqual([]);`
    `expect(result.current[1]).toBe(true);`

![](https://github.com/MadihaJarrin/agro-cart/blob/main/wiki_images/usecategories.png)




