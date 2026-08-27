### prepared by 
--- Zakia Sultana Mahima 
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Playwright Testing Manual</h1><p>This guide demonstrates how to create a basic Playwright project, build a simple webpage, record user interactions using Codegen, and write an end-to-end (E2E) test. It also introduces locators, actions, assertions, debugging, and UI Mode.</p><hr><h2>1. Create the Playwright Project</h2><p>First, create a separate folder for practicing Playwright. Open PowerShell or the VS Code terminal and run:</p><pre><code class="language-bash">cd C:\Users\hp\OneDrive\Documents

mkdir Playwright-Practice

cd Playwright-Practice
</code></pre><p>Open the project in VS Code:</p><pre><code class="language-bash">code .
</code></pre> 
<img width="975" height="593" alt="image" src="https://github.com/user-attachments/assets/79aea44f-1fee-42d7-823a-8cf1e8aa0762" />

<p>The project will contain the Playwright tests and the webpage that we will test.</p><hr><h2>2. Install Playwright</h2><p>Initialize a new Playwright project using the official project generator:</p><pre><code class="language-bash">npm init playwright@latest
</code></pre><p>During setup, select the following options:</p>
Option | Selection
-- | --
Language | JavaScript
Test directory | tests
GitHub Actions | No
Install Playwright browsers | Yes
<img width="975" height="707" alt="image" src="https://github.com/user-attachments/assets/328f0efc-e806-49d4-ab6d-609f268d663d" />

<p>Playwright will create the required configuration files, test directory, and install the required browser binaries.</p><hr><h2>3. Verify the Installation</h2><p>After installation, run the generated tests to make sure Playwright is working correctly:</p><pre><code class="language-bash">npx playwright test
</code></pre><p>A successful installation should produce output similar to:</p><pre><code class="language-text">Running 3 tests using 3 workers

3 passed
</code></pre><p>You can also view the HTML test report:</p><pre><code class="language-bash">npx playwright show-report
</code></pre> 
<img width="975" height="747" alt="image" src="https://github.com/user-attachments/assets/1a019cf0-1af4-4344-8f9c-3ee874f04f40" />

<p>If the tests pass, Playwright is correctly installed and ready to use.</p><hr><h2>4. Understand the Project Structure</h2><p>The generated project will approximately look like this:</p><pre><code class="language-text">Playwright-Practice/
│
├── node_modules/
│
├── tests/
│   └── home.spec.js
│
├── package.json
├── package-lock.json
└── playwright.config.js
</code></pre><p>The <code inline="">tests</code> directory contains automated tests, while <code inline="">home.spec.js</code> contains a Playwright test. The <code inline="">playwright.config.js</code> file stores Playwright configuration, and <code inline="">package.json</code> contains project information and dependencies.</p><p>The <code inline="">node_modules</code> directory contains installed packages and should not normally be modified manually.</p><hr><h2>5. Create the Webpage to Test</h2><p>Before writing an automated test, we need an application that the test can interact with. For this practice, we will create a very small webpage containing a textbox, a button, and a message area.</p><p>Create an <code inline="">index.html</code> file in the root of the project:</p><pre><code class="language-text">Playwright-Practice/
│
├── index.html
├── tests/
│   └── home.spec.js
├── package.json
└── playwright.config.js
</code></pre><p>Add the following code to <code inline="">index.html</code>:</p><pre><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html lang="en"&gt;

&lt;head&gt;
    &lt;meta charset="UTF-8"&gt;
    &lt;title&gt;Playwright Testing Practice&lt;/title&gt;
&lt;/head&gt;

&lt;body&gt;

    &lt;h1&gt;Playwright Testing Practice&lt;/h1&gt;

    &lt;input
        id="name"
        type="text"
        placeholder="Enter your name"
    &gt;

    &lt;button id="submitBtn"&gt;
        Submit
    &lt;/button&gt;

    &lt;p id="message"&gt;&lt;/p&gt;

    &lt;script&gt;
        document
            .getElementById("submitBtn")
            .addEventListener("click", function () {

                const name =
                    document.getElementById("name").value;

                document.getElementById("message").textContent =
                    "Hello, " + name + "!";

            });
    &lt;/script&gt;

&lt;/body&gt;

&lt;/html&gt;
</code></pre><p>The JavaScript listens for a button click, reads the name entered by the user, and displays a greeting. This gives us a simple behavior that Playwright can test.</p><hr><h2>6. Start the Webpage</h2><p>Playwright needs a URL to access the application. We can use <code inline="">http-server</code> to serve the local HTML file through <code inline="">localhost</code>.</p><p>Install the development server:</p><pre><code class="language-bash">npm install --save-dev http-server
</code></pre><p>Then add a <code inline="">start</code> script to <code inline="">package.json</code>:</p><pre><code class="language-json">"scripts": {
    "start": "http-server . -p 5500"
}
</code></pre><p>Start the server:</p><pre><code class="language-bash">npm start
</code></pre><p>You should see something similar to:</p><pre><code class="language-text">Available on: http://127.0.0.1:5500
</code></pre><p>Open the following address in your browser:</p><pre><code class="language-text">http://localhost:5500
</code></pre><p>The webpage should display:</p><pre><code class="language-text">Playwright Testing Practice
</code></pre><p>Keep this terminal running because Playwright will use this server while executing the tests.</p><hr><h2>7. Test the Application Manually</h2><p>Before automating the test, first verify that the application works correctly from a user's perspective.</p><p>Enter:</p><pre><code class="language-text">mahima
</code></pre><p>Then click <strong>Submit</strong>.</p><p>The page should display:</p><pre><code class="language-text">Hello, mahima!
</code></pre> 
<img width="975" height="747" alt="image" src="https://github.com/user-attachments/assets/0fefe5e9-0055-487d-807f-099fba17344c" />

<p>This manual check is important because automated tests should verify application behavior, not compensate for an application that has not been checked at all.</p><hr><h2>8. Understand What Will Be Automated</h2><p>The manual interaction can be represented as a simple user flow:</p><pre><code class="language-text">Open webpage
     ↓
Enter "mahima"
     ↓
Click Submit
     ↓
Check "Hello, mahima!"
</code></pre><p>Playwright will automate the same flow using a combination of navigation, locators, actions, and assertions:</p><pre><code class="language-text">page.goto()
     ↓
locator / fill()
     ↓
click()
     ↓
expect()
</code></pre><p>The important idea is that Playwright is reproducing the user's interaction and then verifying the expected result.</p><hr><h2>9. Use Playwright Codegen</h2><p>Playwright Codegen can record interactions with a webpage and generate Playwright commands. This is useful for learning locators and understanding how user actions can be translated into test code.</p><p>Keep <code inline="">npm start</code> running and open a second terminal:</p><pre><code class="language-bash">npx playwright codegen http://localhost:5500
</code></pre> 
<img width="975" height="340" alt="image" src="https://github.com/user-attachments/assets/78eed68a-679d-415b-90c5-26ec72e9fbdd" />

<p>Playwright will open a browser and its Codegen/Inspector interface.</p><hr><h2>10. Record the User Interaction</h2><p>In the Codegen browser, perform only the actions required for the test: enter <code inline="">mahima</code> into the textbox and click <strong>Submit</strong>.</p><p>Codegen should generate commands similar to:</p><pre><code class="language-javascript">await page
    .getByRole('textbox', { name: 'Enter your name' })
    .fill('mahima');

await page
    .getByRole('button', { name: 'Submit' })
    .click();
</code></pre><p>The exact generated code may vary depending on the installed Playwright version and the actions performed during recording.</p><hr><h2>11. Understand the Generated Code</h2><p>The generated commands represent normal browser interactions. <code inline="">page.goto()</code> navigates to the webpage, <code inline="">getByRole()</code> locates an element using its accessible role and name, <code inline="">fill()</code> enters text, and <code inline="">click()</code> performs a click.</p><p>For example:</p><pre><code class="language-javascript">await page.goto('http://localhost:5500/');
</code></pre><p>opens the webpage.</p><pre><code class="language-javascript">await page
    .getByRole('textbox', { name: 'Enter your name' })
    .fill('mahima');
</code></pre><p>finds the textbox and enters <code inline="">mahima</code>.</p><pre><code class="language-javascript">await page
    .getByRole('button', { name: 'Submit' })
    .click();
</code></pre><p>finds the Submit button and clicks it.</p><hr><h2>12. Do Not Blindly Use All Codegen Output</h2><p>Codegen records the actions you perform. If you accidentally press a key, click the page background, or perform an unnecessary action, those actions may also appear in the generated code.</p><p>For example, Codegen might record commands such as:</p><pre><code class="language-javascript">press('Enter')
</code></pre><p>or:</p><pre><code class="language-javascript">locator('html').click()
</code></pre><p>These may not be necessary for the actual test.</p><p>Therefore, <strong>Codegen should be treated as a starting point rather than the final test</strong>. Review the generated code and keep only the actions required to represent the intended user flow.</p><hr><h2>13. Write the Actual Playwright Test</h2><p>Open:</p><pre><code class="language-text">tests/home.spec.js
</code></pre><p>Remove the generated example test and replace it with the following:</p><pre><code class="language-javascript">import { test, expect } from '@playwright/test';

test('user can submit their name', async ({ page }) =&gt; {

    await page.goto('http://localhost:5500/');

    await page
        .getByRole('textbox', { name: 'Enter your name' })
        .fill('mahima');

    await page
        .getByRole('button', { name: 'Submit' })
        .click();

    await expect(
        page.getByText('Hello, mahima!')
    ).toBeVisible();

});
</code></pre><p>This is now a complete end-to-end test. It opens the application, interacts with it like a user, and verifies that the expected message appears.</p><hr><h2>14. Understand Assertions</h2><p>An automated test should not only perform actions; it should also verify the expected result. This is the purpose of an assertion.</p><p>Without an assertion:</p><pre><code class="language-javascript">await page
    .getByRole('button', { name: 'Submit' })
    .click();
</code></pre><p>the test only confirms that Playwright clicked the button.</p><p>With an assertion:</p><pre><code class="language-javascript">await expect(
    page.getByText('Hello, mahima!')
).toBeVisible();
</code></pre><p>the test verifies that the expected message is actually visible after the interaction.</p><p>A typical E2E test therefore follows this pattern:</p><pre><code class="language-text">ACTION
  ↓
ACTION
  ↓
ACTION
  ↓
ASSERTION
</code></pre><hr><h2>15. Run the Test</h2><p>Keep the local server running in Terminal 1:</p><pre><code class="language-bash">npm start
</code></pre><p>In Terminal 2, run the specific test:</p><pre><code class="language-bash">npx playwright test tests/home.spec.js
</code></pre><p>A successful execution should look similar to:</p><pre><code class="language-text">Running 1 test

✓ user can submit their name

1 passed
</code></pre><p>This confirms that Playwright successfully reproduced the user interaction and verified the expected result.</p><hr><h2>16. Run the Test with the Browser Visible</h2><p>By default, Playwright tests run in headless mode, meaning the browser runs without displaying its window.</p><p>To watch the test execution, use:</p><pre><code class="language-bash">npx playwright test --headed
</code></pre><p>You can then observe Playwright:</p><pre><code class="language-text">Open browser
     ↓
Open localhost:5500
     ↓
Fill "mahima"
     ↓
Click Submit
     ↓
Check "Hello, mahima!"
</code></pre><p>This is particularly useful when learning Playwright or investigating unexpected behavior.</p><hr><h2>17. Use Playwright UI Mode</h2><p>Playwright provides an interactive UI Mode for running and inspecting tests.</p><p>Run:</p><pre><code class="language-bash">npx playwright test --ui
</code></pre><p>UI Mode provides an interface for selecting tests, running them, and inspecting their execution.</p><p>It becomes especially useful when a project contains multiple test files and more complex test scenarios.</p><hr><h2>18. Deliberately Break the Application</h2><p>A useful way to understand assertions is to intentionally introduce a small application error.</p><p>Open <code inline="">index.html</code> and change:</p><pre><code class="language-javascript">"Hello, " + name + "!";
</code></pre><p>to:</p><pre><code class="language-javascript">"Hi, " + name + "!";
</code></pre><p>The application will now display:</p><pre><code class="language-text">Hi, mahima!
</code></pre><p>However, the test still expects:</p><pre><code class="language-text">Hello, mahima!
</code></pre><p>Run:</p><pre><code class="language-bash">npx playwright test
</code></pre><p>The test should fail because the actual application output no longer matches the expected result.</p><p>This demonstrates the purpose of assertions: <strong>they detect when the application's behavior differs from what the test expects.</strong></p><hr><h2>19. Learn Locators and Selectors</h2><p>Locators are one of the most important concepts in Playwright. They tell Playwright how to identify elements on a webpage.</p><h3>Role Locator</h3><pre><code class="language-javascript">page.getByRole('button', { name: 'Submit' })
</code></pre><p>Finds an element based on its accessible role and name.</p><h3>Text Locator</h3><pre><code class="language-javascript">page.getByText('Hello, mahima!')
</code></pre><p>Finds an element containing the specified text.</p><h3>Label Locator</h3><p>For:</p><pre><code class="language-html">&lt;label for="email"&gt;Email&lt;/label&gt;
&lt;input id="email"&gt;
</code></pre><p>you can use:</p><pre><code class="language-javascript">page.getByLabel('Email')
</code></pre><h3>Placeholder Locator</h3><p>For:</p><pre><code class="language-html">&lt;input placeholder="Enter your name"&gt;
</code></pre><p>you can use:</p><pre><code class="language-javascript">page.getByPlaceholder('Enter your name')
</code></pre><h3>CSS Locator</h3><p>You can also use a CSS selector:</p><pre><code class="language-javascript">page.locator('#submitBtn')
</code></pre><p>In general, prefer user-facing and accessible locators such as <code inline="">getByRole()</code>, <code inline="">getByLabel()</code>, and <code inline="">getByText()</code> when they clearly identify the intended element.</p><hr><h2>20. Understand Actions and Assertions</h2><p>Actions tell Playwright to interact with the application, while assertions verify that the application produced the expected result.</p><h3>Actions</h3><p>Common actions include:</p><pre><code class="language-javascript">page.goto()
page.click()
page.fill()
page.press()
</code></pre><h3>Assertions</h3><p>Common assertions include:</p><pre><code class="language-javascript">expect(...).toBeVisible()
expect(...).toHaveText()
expect(...).toHaveURL()
expect(...).toHaveTitle()
</code></pre><p>For example, a login test might follow this structure:</p><pre><code class="language-javascript">await page.goto('http://localhost:5500/');

await page.getByLabel('Email').fill('user@example.com');

await page
    .getByRole('button', { name: 'Login' })
    .click();

await expect(page).toHaveURL(/dashboard/);
</code></pre><p>The actions change or interact with the application, while the final assertion verifies the expected outcome.</p><hr><h2>21. Debugging and Test Reports</h2><p>After understanding basic tests, the next step is learning how to investigate failures and inspect test execution.</p><p>Run the debugger with:</p><pre><code class="language-bash">npx playwright test --debug
</code></pre><p>You can also generate and view the HTML report using:</p><pre><code class="language-bash">npx playwright show-report
</code></pre><p>As the test suite becomes more advanced, useful Playwright features to learn include:</p><ul><li><p>Screenshots</p></li><li><p>Videos</p></li><li><p>Traces</p></li><li><p>Test reports</p></li><li><p>Retries</p></li><li><p>Parallel testing</p></li></ul><p>These features help diagnose failures and make larger E2E test suites easier to maintain.</p><hr><h2>Conclusion</h2><p>This practice introduced the basic Playwright workflow: creating a project, installing Playwright, serving a local application, recording actions with Codegen, writing a test, using locators, and adding assertions.</p><p>The most important concept is that an E2E test should represent a meaningful user flow and verify the expected application behavior rather than simply reproducing a sequence of browser actions.</p></body></html><!--EndFragment-->
</body>
</html>