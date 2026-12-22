# Learn Tomorrow — Reading Order

Read the 5 TypeScript files in this order to follow the full Demoblaze test flow from top to bottom:

1. **[tests/pom-demo.spec.ts](tests/pom-demo.spec.ts)** — *The test script (start here)*
   - Configures serial execution (`test.describe.configure({ mode: 'serial' })`) so tests run in order and share the `signedUpUser` created in Test 1.
   - Opens `https://www.demoblaze.com/index.html` before each test and closes the page after each test.
   - Runs three scenarios: sign up -> log in & add `Nexus 6` to cart -> log in, add `Nexus 6`, and remove it from cart.

2. **[pages/SignUpPage.ts](pages/SignUpPage.ts)** — *Step 1: Creating an account*
   - Encapsulates the `#signin2` link, modal inputs (`#sign-username`, `#sign-password`), and the modal's `Sign up` button.
   - Notice how `signUp()` sets up `page.waitForEvent('dialog')` **before** clicking `Sign up`, so it catches and accepts the browser alert and returns its message to the test.

3. **[pages/LoginPage.ts](pages/LoginPage.ts)** — *Step 2: Logging in*
   - Encapsulates the `#login2` link, `#loginusername`, `#loginpassword`, and `Log in` button.
   - Shows how small actions (`fillUsername`, `fillPassword`, `submitLogin`) combine into a composite `login()` helper, plus simple verification/getter helpers.

4. **[pages/HomePage.ts](pages/HomePage.ts)** — *Step 3: Browsing and adding a product*
   - Locates product cards (`div#tbodyid div.card h4.card-title a`), category links, `Add to cart`, and the `#cartur` navigation link.
   - `addProductToCart()` finds and clicks the product by name, registers a one-time `dialog` handler to accept the "Product added" alert, and clicks `Add to cart`.

5. **[pages/CartPage.ts](pages/CartPage.ts)** — *Step 4: Verifying and removing items in the cart*
   - Reads table rows (`#tbodyid tr`) to check if a product is present (`isProductInCart`), list names/prices, get the total (`#totalp`), or delete a matching row (`removeProductFromCart`).
   - `waitForCartToLoad()` waits for `#tbodyid tr` to become visible before the test asserts on cart contents.
