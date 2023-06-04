<h2 dir="auto" data-sourcepos="1:1-1:31"><a aria-hidden="true" href="#quality-assurance-strategies" class="anchor" id="user-content-quality-assurance-strategies"></a>Quality Assurance Strategies</h2>
<p dir="auto" data-sourcepos="2:1-2:337">Technical quality assurance focus will be on largely correctness, reliability, and capability, secondary focus will be on making sure that performance is within the acceptable bounds set in the system requirements. The tertiary focus will be on ensuring that the system has a reasonable degree of maintainability for ease of development.</p>
<p dir="auto" data-sourcepos="4:1-4:495">Tests will start with unit tests on the most basic functions such as createJsonFile or createBankAccount. All of the low-level functions which will be called by higher-level functions will be unit tested to ensure code correctness and capability. Any low-level functions that pass data to one another will then go through integration testing before being implemented together in the higher-level function, That function will then be integration tested to ensure that the data is passed properly.</p>
<p dir="auto" data-sourcepos="6:1-6:214">Avoid nesting functions to increase to better facilitate unit test and integration test, an example being, functions like userJsonCreation should have their data passed to the create jsonFile instead of calling it</p>
<h2 dir="auto" data-sourcepos="8:1-8:23">
<a aria-hidden="true" href="#testing-outlineplan" class="anchor" id="user-content-testing-outlineplan"></a>Testing Outline/Plan</h2>
<p dir="auto" data-sourcepos="9:1-9:17"><strong>Test Strategy</strong></p>
<p dir="auto" data-sourcepos="11:1-11:691">Our testing strategy closely resembles the layered architecture approach which we chose for designing the system. Essentially, there are three main layers to our system, and each function is categorized based on these levels. The top-level roughly includes functions like register, login, GUI interfaces, add/remove account credentials, subscriptions, add/remove notes, creating user JSON files, and news filter functions. All of these functions don't directly connect to the APIs and do connect with the GUI so these are considered top-level functions. Similarly, there are mid-level and low-level functions that do communicate with APIs and do handle much of the back-end functionalities.</p>
<p dir="auto" data-sourcepos="13:1-13:28"><em>Build the test cases first</em></p>
<p dir="auto" data-sourcepos="15:1-15:277">One of the key aspects of our strategy is that we plan on building all of our test cases before we start coding the system. This will ensure that we don't get feature creep in our development cycle as we will know exactly what we need to build to make sure our test cases pass.</p>
<p dir="auto" data-sourcepos="17:1-17:21"><em>Skeleton structures</em></p>
<p dir="auto" data-sourcepos="19:1-19:481">While the top layer functions are being tested, one important factor to consider is the fact that these functions depend on the lid level functions, and to address this issue we will be using mid-level skeleton functions that will connect to top-level functions and mimic some behavior to ensure that the top-level functions can be tested appropriately. We will also use mocks to test certain functions to ensure faster testing and to ensure that our API call traffic is minimized.</p>
<p dir="auto" data-sourcepos="21:1-21:15"><em>Testing Tools</em></p>
<ul dir="auto" data-sourcepos="23:1-25:0">
<li data-sourcepos="23:1-23:8">pytest</li>
<li data-sourcepos="24:1-25:0">pytest-mock</li>
</ul>
<p dir="auto" data-sourcepos="26:1-26:13"><strong>Test Plan</strong></p>
<p dir="auto" data-sourcepos="28:1-28:748">NOTE: This document for Milestone 3 only consists of testing that relates to the minimum viable product (MVP). In other words, most of the test cases presented here are only relating to the must-have features. It's extremely difficult to outline a completely accurate test plan since there will be changes that might occur when building the project. Our main goal here is to showcase a thorough understanding of testing principles and to showcase that a concrete plan has been put in place to execute successful testing. There might be some test cases missing and there might be some functions that get added or removed during the building process. The newly added functions will be tested using the testing methodologies outlined in this document.</p>
<p dir="auto" data-sourcepos="30:1-30:21"><em>Testing Environment</em></p>
<p dir="auto" data-sourcepos="32:1-32:237">Our testing environment will be pytest and pytest-mock. We are using python for our programming language and we found that the pytest fits our needs the best and also many group members are already familiar with the pytest functionality.</p>
<p dir="auto" data-sourcepos="34:1-34:15"><em>Testing Order</em></p>
<p dir="auto" data-sourcepos="36:1-36:327">The order of testing will be based on the implementation process. Because we will be following a top-down approach the unit tests for the top-level functions will be the first to be implemented followed by integration tests for top-level functions such as subscription functions. Lastly, we will test the end-to-end functions.</p>
<p dir="auto" data-sourcepos="38:1-38:20"><em>End to End Testing</em></p>
<p dir="auto" data-sourcepos="40:1-40:363">Our system will mostly consist of unit tests and integration tests. There will be very few end-to-end tests that will essentially test the key user flows that a typical user will take in our system. The end-to-end tests will run through several components of our system to achieve some end goal. Some examples of end-to-end tests that our system will contain are:</p>
<ul dir="auto" data-sourcepos="42:1-46:0">
<li data-sourcepos="42:1-42:100">Flow #1: Register, log in, connect a bank account, view transactions, add a note to a transaction.</li>
<li data-sourcepos="43:1-43:81">Flow #2: Log in, open bank account, view account balance, view overdraft limit.</li>
<li data-sourcepos="44:1-44:103">Flow #3: Log in, access subscriptions, add a subscription, edit a subscription, delete a subscription</li>
<li data-sourcepos="45:1-46:0">Flow #4: Log in, access financial plan, add a new note to a financial plan, edit an existing note, delete a note, and edit news filters.</li>
</ul>
<p dir="auto" data-sourcepos="47:1-47:21"><em>Integration Testing</em></p>
<p dir="auto" data-sourcepos="49:1-49:392">Similarly, the Integration tests will consist of testing subsystems. Our integration test will be classified based on the functionalities of the functions. For instance functions such as createClient(), getBalance(), getTransactions(), getInstitutions(), getAccesstoken(), and getLinkToken() all relate to the plaid API and so these functions will be grouped together in the following manner:</p>
<ul dir="auto" data-sourcepos="51:1-56:0">
<li data-sourcepos="51:1-51:251">Integration Test #1: API auxiliary functions testing. createClient(), getLinkToken() and getInstitutions() will be tested in conjunction since getLinkToken and getInstitutions will utilize the createClient function from the Plain API python library.</li>
<li data-sourcepos="52:1-52:243">Integration Test #2: Account Testing. addAccount(), getBalance(), getTransactions(), and getAccessToken() will be tested in conjunction because the access token obtained form API will be required for both getBalance(), and getTransactions().</li>
<li data-sourcepos="53:1-53:160">Integration Test #3: User login and register testing. login(), register(), and createUserJson() will be tested together since all three depend on each other.</li>
<li data-sourcepos="54:1-54:109">Integration Test #4: Subscriptions testing. createSubscription(), editSubscription(), deleteSubscription().</li>
<li data-sourcepos="55:1-56:0">Integration Test #5: Financial plan testing. createNote(), editNote(), deleteNote(), addNewFilter(), editNewsFilters().</li>
</ul>
<p dir="auto" data-sourcepos="57:1-57:14"><em>Unit Testing</em></p>
<p dir="auto" data-sourcepos="59:1-59:492">For unit testing, our plan is to essentially test each and every function in our system. The sample test cases we have provided in the repository are unit tests and will give you some indication as to how we plan on doing our unit tests. One important thing to keep in mind is that the example tests don't use any mocks or any harnesses because they are just a sample. Our actual test cases will be much more in-depth and will have more in-depth testing. Here are some examples of unit tests.</p>
<ul dir="auto" data-sourcepos="61:1-71:0">
<li data-sourcepos="61:1-61:40">unit test #1: register() (key feature)</li>
<li data-sourcepos="62:1-62:37">unit test #2: login() (key feature)</li>
<li data-sourcepos="63:1-63:147">unit test #3: userFileCreation (storage system testing. Test to see if a file is created properly by checking the categories stored in the file.)</li>
<li data-sourcepos="64:1-64:85">unit test #4: addAccount() (key feature. Works by checking Plaid API JSON response)</li>
<li data-sourcepos="65:1-65:31">unit test #5: removeAccount()</li>
<li data-sourcepos="66:1-66:107">unit test #6: accountFileCreation (storage system testing. Verifies proper account information is stored)</li>
<li data-sourcepos="67:1-67:92">unit test #7: getTransaction() (key feature, Test by verifying the json response from API)</li>
<li data-sourcepos="68:1-68:88">unit test #8: getBalance() (key feature, Test by verifying the json response from API)</li>
<li data-sourcepos="69:1-69:137">unit test #9: addNewsFilters() (key feature, test by checking news API response and verifying the filters are yielding valid responses)</li>
<li data-sourcepos="70:1-71:0">unit test #10: createNote() (key feature)</li>
</ul>
<p dir="auto" data-sourcepos="72:1-72:20"><strong>Test Case Design</strong></p>
<p dir="auto" data-sourcepos="74:1-74:187">In this section, we will discuss specifics regarding how specific implementations will be tested. We will discuss both positive and negative testing for test cases where it's applicable.</p>


Test Case ID | Test Type | Test Scenario | Test Steps | Test Data | Expected Results
-- | -- | -- | -- | -- | --
E2E#1 | End-to-End | Registering to viewing transactions | Register user by providing necessary credentials, log in with those credentials, go to accounts page, add a new account, provide account details, once the account is connected to, view transactions, add a note to a specific transaction. | username, name, password, email, bank account id and password, access_token | User can successfully register, login, add an account, and attach a note to a transaction. Also, proper exceptions and errors are thrown when the negative inputs for each specified variable are inputted.
E2E#2 | End-to-End | Login to viewing balance | login with user credentials, go to accounts page, add a new account, provide account details, once the account is connected to, view balance and overdraft limit | username, password, bank account id and password, access_token | User can successfully log in, add account and view account balance and overdraft limit. Also, proper exceptions and errors are thrown when the negative inputs for each specified variable are inputted.
E2E#3 | End-to-End | Login to managing subscriptions | login with user credentials, go to the subscriptions page, add a subscription by providing payment frequency, start date, subscription amount, edit an existing subscription, delete a subscription | username, password, subscription amount, start date, payment frequency | User can successfully log in, add subscription, edit and delete subscriptions. Also, proper exceptions and errors are thrown when the negative inputs for each specified variable are inputted.
E2E#4 | End-to-End | Login to managing financial plan | login with user credentials, go to the financial plans page, add a new note by providing title and note body, edit an existing note, delete a note, add a new news filter, and edit the existing filters | username, password, note content, note title, news filter options | User can successfully log in, add a new note, edit and delete existing notes, add news filters from a selection, and edit existing filters. Also, proper exceptions and errors are thrown when the negative inputs for each specified variable are inputted.
IT#1 | Integration Test | Plaid API auxiliary function testing | create a client using createClient() and by providing client_id and secret. Then once the client is created, utilize the client to obtains a link token by providing the necessary config variables. Next use the client once again to query the institutions and verify that the four Canadian institutes that our program should support are available | client_id, secret, environment, config variables such as products, country_name, country_codes, language, and account_filters. institutions require query string that will be used to query for institutes | Successful if able to create a client and successfully obtain link token and verify institution support while successfully handling erroneous inputs by throwing the correct exceptions
IT#2 | Integration Test | Plaid API Account Testing | Able to obtain an access_token and connect a bank account and obtain bank transactions and account balance along with overdraft limit. Once an access_token is obtained use that to obtain transactions and balance. To obtain transactions and balance you will need to provide start date and end date to specify range of transactions. | access_token, client_id, secret, start_date, end_date | Successful if able to obtains an access_token corresponding to a bank account and successfully obtain transactions within specified range along with balance and overdraft limit. Also able to successfully handle exceptions and errors caused by faulty inputs.
IT#3 | Integration Test | User login and register testing | Pass the user data to the Register function, register will create the user json which will be passed to a create user file function then call the login function with the login information.  Once a successful login occurs display the system homepage. | username, password, email, name, user_id | On a successful test login will return the user_id which will be used to access that user's data profile. It will also be successful if it successfully handles faulty inputs accordingly.
IT#4 | Integration Test | Subscriptions testing | Call the addSubscription function, then pass the data json data to the fileCreation function. Once the subscription is created edit the subscription to ensure the stored data is modified and then delete the subscription to ensure proper deletion occurs. | subscription amount, start date, payment frequency, company, list of subscriptions | addSubscription function should return a subscription json and pass it to the create subscription json function. Once that's done the edit and delete should do their corresponding jobs and as long all of the functions are working and handling errors successfully then the test case will pass.
IT#5 | Integration Test | Financial plan testing | access the create note function and successfully create a note using note title and content and date, next step is to edit that particular note and once that is done lastly delete the note. After this add a new news filter from the available options and once the news feed updates edit the news filters and also delete a filter. | note content, note title, news filter options | If create a note passes a json to the create note file and successfully stores the note, if edit and delete note does their respective functionality and also if the add/editing/deleting of news filter is successful then this test case will be considered successful.
UT#1 | Unit Test | register() | This function takes in the username, email, name, and password. It then uses that to create a user profile JSON. | username, email, name, and password | Successful if it is able to handle all possible invalid inputs safely and if valid inputs are provided it creates a json object
UT#2 | Unit Test | login() | The login function takes in username and password and once the login button is clicked the function will login user and in the back end the function will provide the user_id which will be used by other functions to access that users data. Provide valid and invalid data to create multiple test steps | username, password | Successful if it shows proper errors messages when invalid inputs are entered. And if valid inputs are entered it provides the correct user_id
UT#3 | Unit Test | userFileCreation() | Obtain data from register function, start parsing data, creates a modified JSON object. Check JSON object formatting and check the validity of the format. Once the file is created check file name, once data is added in the file verify that the file is not empty. | filename, username, email, password, name | Successful if json file is created appropriately. Successful if it handles errors successfully.
UT#4 | Unit Test | addAccount() | Test by providing faulty account information, provide proper data, check and make sure the access_token is obtained once the addAccount performs the API contact. | bank account login credentials, access_token | Successful if it handles API responses appropriately in positive and negative cases.
UT#5 | Unit Test | removeAccount() | Test by entering account data for an account that doesn't exist. Enter proper account credentials. Test by mismatching input data for instance account_owner doesn't match the actual account. | account_name, access_token, account_owner | If the account credentials are invalidated and deleted from files when the provided info is valid then it's successful. If an exception is thrown when false or mismatched data is provided then the test is successful.
UT#6 | Unit Test | accountFileCreation() | Obtain data from addAccount(), start parsing data, creates a modified JSON object. Check JSON object formatting and check the validity of the format. Once the file is created check the file name, once data is added to the file verify that the file is not empty. | filename, access_token, account_name, account_owner | Successful if JSON file is created appropriately. Successful if it handles errors successfully.
UT#7 | Unit Test | getTransaction() | Provide an incorrect time range, provide incorrect access_token, provide correct access_token and time range. | access_token, start_date, end_date | If the exceptions from invalid ranges are handled and if the data is correct then the JSON object containing transactions is obtained. If that JSON object is valid it's successful.
UT#8 | Unit Test | getBalance() | provide false access_token, provide false account_owner, provide correct information. | account_owner, and access_token | If the function handles erroneous data correctly and obtains the balance data when correct info is provided then it's successful.
UT#9 | Unit Test | addNewsFilters() | add each possible filter individually to generate an individual test case for each filter. Add collections of filters to check multiple filter functionality, add all filters to check support for all filters. | news_filters | Successful if each individual filter is applied successfully and multiple filters and all filters cases are also handled successfully.
UT#10 | Unit Test | createNote() | Try to create with no title, try with no subject, try to put special characters in the title. | title, date, note_content, note_author | Successful if all invalid and valid cases are handled safely and correctly.


<p dir="auto" data-sourcepos="98:1-98:204">NOTE: This is not an exhaustive list of all unit tests. There will be a lot more unit tests that will be designed and implemented. As the new unit tests are decided upon they will be added to this table.</p>
<p dir="auto" data-sourcepos="100:1-100:19"><strong>Test Procedures</strong></p>
<p dir="auto" data-sourcepos="102:1-102:939">Since we will mainly be using pytest and pytest-mock as our testing tools. We decided against using any hooks or any other harnesses because the scope of our project not being too large. We believe the time spent configuring commit hooks and harnesses would be better utilized in testing and building the system. In order to ensure that the code being pushed onto the repo is safe, we have instead devised a custom harness that we will all utilize. We have decided that before a group member wishes to push code onto the repo they must run all unit tests and if the member wishes they can also run the integration tests related to their subsystem. They must append the resulting log along with their merge request. This log and the code being merged will then be verified by at least two other members before it is approved for the merge. The reason behind doing this decision is because not having commit hooks gives us some flexibility.</p>
<h2 dir="auto" data-sourcepos="104:1-104:19">
<a aria-hidden="true" href="#proof-of-concept" class="anchor" id="user-content-proof-of-concept"></a>Proof of concept</h2>
<p dir="auto" data-sourcepos="105:1-105:16"><strong>Introduction</strong></p>
<p dir="auto" data-sourcepos="107:1-107:253">To demonstrate our testing methodologies and approach we decided to provide unit testing code for three separate functions that will be part of our system. These are trivial functions and the sole purpose of this is to demonstrate our general approach.</p>
<p dir="auto" data-sourcepos="109:1-109:24"><strong>Function Description</strong></p>
<p dir="auto" data-sourcepos="111:1-111:88">The three functions we decided to test were register, encryption, and institutionCheck.</p>
<ul dir="auto" data-sourcepos="112:1-115:0">
<li data-sourcepos="112:1-112:110">The register function essentially collects user credentials, verifies them and stores them into a json file.</li>
<li data-sourcepos="113:1-113:116">The encryption function takes in data and a key and uses fernet encryption along with the key to encrypt the data.</li>
<li data-sourcepos="114:1-115:0">The institution function takes in a string query and checks whether the particular institution is available via the plaid API.</li>
</ul>
<p dir="auto" data-sourcepos="116:1-116:16"><strong>Instructions</strong></p>
<p dir="auto" data-sourcepos="118:1-118:252">The code for the three functions can be found in the exampleTests branch of the repository. A readme is also included outlining steps required to run the test cases. Running the test cases will generate a log that will include the results of the tests.</p>
<h2 dir="auto" data-sourcepos="123:1-123:18">
<a aria-hidden="true" href="#code-convention" class="anchor" id="user-content-code-convention"></a>Code Convention</h2>
<p dir="auto" data-sourcepos="124:1-124:12"><strong>Language</strong></p>
<p dir="auto" data-sourcepos="126:1-126:72">Our group has all agreed on using Python 3.8.5 to work on this project.</p>
<p dir="auto" data-sourcepos="128:1-128:13"><strong>Docstring</strong></p>
<p dir="auto" data-sourcepos="130:1-130:290">Our group will be following PEP 257 for docstrings throughout the whole project. The reason why we pick PEP 257 is because most of us are familiar with this docstring convention, so it is easier for us to follow and understand as well. As for the format, we will be following google format.</p>
<p dir="auto" data-sourcepos="132:1-132:45">Here is some example for the google format :</p>
<div class="gl-relative markdown-code-block js-markdown-code">
<pre lang="plaintext" class="code highlight js-syntax-highlight language-plaintext white" data-sourcepos="134:5-148:0" id="code-2"><code><span lang="plaintext" class="line" id="LC1">"""</span>
<span lang="plaintext" class="line" id="LC2">This is an example of Google style.</span>
<span lang="plaintext" class="line" id="LC3"></span>
<span lang="plaintext" class="line" id="LC4">Arguments:</span>
<span lang="plaintext" class="line" id="LC5">    param1: This is the first param.</span>
<span lang="plaintext" class="line" id="LC6">    param2: This is a second param.</span>
<span lang="plaintext" class="line" id="LC7"></span>
<span lang="plaintext" class="line" id="LC8">Returns:</span>
<span lang="plaintext" class="line" id="LC9">    This is a description of what is returned.</span>
<span lang="plaintext" class="line" id="LC10"></span>
<span lang="plaintext" class="line" id="LC11">Raises:</span>
<span lang="plaintext" class="line" id="LC12">    KeyError: Raises an exception.</span>
<span lang="plaintext" class="line" id="LC13"></span>
<span lang="plaintext" class="line" id="LC14">"""</span></code></pre>
<copy-code><button type="button" class="btn btn-default btn-md gl-button btn-icon has-tooltip" data-title="Copy to clipboard" data-clipboard-target="pre#code-2"><svg><use xlink:href="/assets/icons-85d93222827a1ed673b1e26461ae6f00a6fa0cece63b29a2dff3cb8f74f65829.svg#copy-to-clipboard"></use></svg></button></copy-code>
</div>
<p dir="auto" data-sourcepos="149:1-149:12"><strong>Comments</strong></p>
<ul dir="auto" data-sourcepos="151:1-183:0">
<li data-sourcepos="151:1-151:84">
<p data-sourcepos="151:3-151:84">Group members can add comments if they think that part is too complex or abstract.</p>
</li>
<li data-sourcepos="152:1-152:116">
<p data-sourcepos="152:3-152:116">Limit the length of the comment line to 80 characters, after 80 words programmers have to continue in the newline.</p>
</li>
<li data-sourcepos="153:1-183:0">
<p data-sourcepos="153:3-153:81">Start with # and leave white space in between the # and the starting character.</p>
<p data-sourcepos="155:5-155:29"><strong>1.Above line Comments</strong></p>
<ul data-sourcepos="157:5-159:0">
<li data-sourcepos="157:5-157:73">Above line comments is better for explaining a single line of code.</li>
<li data-sourcepos="158:5-159:0">Comment line have to be above the line of code.</li>
</ul>
<p data-sourcepos="160:5-160:13">Example:</p>
<div class="gl-relative markdown-code-block js-markdown-code">
<pre lang="plaintext" class="code highlight js-syntax-highlight language-plaintext white" data-sourcepos="162:7-165:0" id="code-3"><code><span lang="plaintext" class="line" id="LC1">  # sum the param with 5</span>
<span lang="plaintext" class="line" id="LC2">  new_param = param + 5</span></code></pre>
<copy-code><button type="button" class="btn btn-default btn-md gl-button btn-icon has-tooltip" data-title="Copy to clipboard" data-clipboard-target="pre#code-3"><svg><use xlink:href="/assets/icons-85d93222827a1ed673b1e26461ae6f00a6fa0cece63b29a2dff3cb8f74f65829.svg#copy-to-clipboard"></use></svg></button></copy-code>
</div>
<p data-sourcepos="166:5-166:24"><strong>2.Block Comments</strong></p>
<ul data-sourcepos="168:5-172:0">
<li data-sourcepos="168:5-168:79">When docstring is not used in that function, block comments will be used.</li>
<li data-sourcepos="169:5-169:89">Leave a blank comment line in between two comments, making comments easier to read.</li>
<li data-sourcepos="170:5-172:0">Block comments are better to use to explain a section of code. They help to let others understand that certain parts of the
function.</li>
</ul>
<p data-sourcepos="173:5-173:12">Example:</p>
<div class="gl-relative markdown-code-block js-markdown-code">
<pre lang="plaintext" class="code highlight js-syntax-highlight language-plaintext white" data-sourcepos="175:7-183:0" id="code-4"><code><span lang="plaintext" class="line" id="LC1">  Def squareRoot(param):</span>
<span lang="plaintext" class="line" id="LC2">      # Calculating the square root of the given param without using</span>
<span lang="plaintext" class="line" id="LC3">      # any built-in function</span>
<span lang="plaintext" class="line" id="LC4">      #</span>
<span lang="plaintext" class="line" id="LC5">      # a print out will be called and print out the solution</span>
<span lang="plaintext" class="line" id="LC6"></span>
<span lang="plaintext" class="line" id="LC7">      param = param**(1/2)</span>
<span lang="plaintext" class="line" id="LC8">      print(param)</span></code></pre>
<copy-code><button type="button" class="btn btn-default btn-md gl-button btn-icon has-tooltip" data-title="Copy to clipboard" data-clipboard-target="pre#code-4"><svg><use xlink:href="/assets/icons-85d93222827a1ed673b1e26461ae6f00a6fa0cece63b29a2dff3cb8f74f65829.svg#copy-to-clipboard"></use></svg></button></copy-code>
</div>
</li>
</ul>
<p dir="auto" data-sourcepos="184:1-184:10"><strong>Naming</strong></p>
<ul dir="auto" data-sourcepos="186:1-188:0">
<li data-sourcepos="186:1-186:75">Function name will be separate via capitalization, e.g. sampleFunction().</li>
<li data-sourcepos="187:1-188:0">Variable name will be separated via underscore without any capitalization, e.g. sample_variable.</li>
</ul>
<p dir="auto" data-sourcepos="189:1-189:32"><strong>If-else statement Formatting</strong></p>
<ul dir="auto" data-sourcepos="191:1-192:0">
<li data-sourcepos="191:1-192:0">No more than or equal 5 logical symbols inside the if-else statement, if so switch to nested loop.</li>
</ul>
<p dir="auto" data-sourcepos="193:1-193:12"><strong>Constant</strong></p>
<ul dir="auto" data-sourcepos="195:1-196:0">
<li data-sourcepos="195:1-196:0">Use uppercase for the whole variable name, and will use the underscore to do the separation.</li>
</ul>
<p dir="auto" data-sourcepos="197:1-197:8">Example:</p>
<div class="gl-relative markdown-code-block js-markdown-code">
<pre lang="plaintext" class="code highlight js-syntax-highlight language-plaintext white" data-sourcepos="199:5-201:0" id="code-5"><code><span lang="plaintext" class="line" id="LC1">Single-word variable name. (CONSTANT)</span>
<span lang="plaintext" class="line" id="LC2">Variable with more than one word. (SOME_CONSTANT)</span></code></pre>
<copy-code><button type="button" class="btn btn-default btn-md gl-button btn-icon has-tooltip" data-title="Copy to clipboard" data-clipboard-target="pre#code-5"><svg><use xlink:href="/assets/icons-85d93222827a1ed673b1e26461ae6f00a6fa0cece63b29a2dff3cb8f74f65829.svg#copy-to-clipboard"></use></svg></button></copy-code>
</div>
<p dir="auto" data-sourcepos="202:1-202:18"><strong>Bracket Format</strong></p>
<ul dir="auto" data-sourcepos="204:1-205:0">
<li data-sourcepos="204:1-205:0">There will be a single whitespace between the parameters or variables.</li>
</ul>
<p dir="auto" data-sourcepos="206:1-206:8">Example:</p>
<div class="gl-relative markdown-code-block js-markdown-code">
<pre lang="plaintext" class="code highlight js-syntax-highlight language-plaintext white" data-sourcepos="208:5-214:0" id="code-6"><code><span lang="plaintext" class="line" id="LC1">#example 1</span>
<span lang="plaintext" class="line" id="LC2">Def sampleFunction(param1, param2, param3, param4):</span>
<span lang="plaintext" class="line" id="LC3">    …</span>
<span lang="plaintext" class="line" id="LC4"></span>
<span lang="plaintext" class="line" id="LC5">#example 2</span>
<span lang="plaintext" class="line" id="LC6">sample_list = [1, 2, 3, 4, 5,]</span></code></pre>
<copy-code><button type="button" class="btn btn-default btn-md gl-button btn-icon has-tooltip" data-title="Copy to clipboard" data-clipboard-target="pre#code-6"><svg><use xlink:href="/assets/icons-85d93222827a1ed673b1e26461ae6f00a6fa0cece63b29a2dff3cb8f74f65829.svg#copy-to-clipboard"></use></svg></button></copy-code>
</div>
<p dir="auto" data-sourcepos="215:1-215:17"><strong>Space and Tab</strong></p>
<ul dir="auto" data-sourcepos="217:1-220:0">
<li data-sourcepos="217:1-217:59">Space will be used to create whitespace most of the time.</li>
<li data-sourcepos="218:1-218:61">Only use Tab to create the whitespace for the function gap.</li>
<li data-sourcepos="219:1-220:0">Four spaces will be used for indentation.</li>
</ul>
<p dir="auto" data-sourcepos="221:1-221:8">Example:</p>
<div class="gl-relative markdown-code-block js-markdown-code">
<pre lang="plaintext" class="code highlight js-syntax-highlight language-plaintext white" data-sourcepos="223:5-226:55" id="code-7"><code><span lang="plaintext" class="line" id="LC1">Def sampleFunction(param1, param2, param3, param4):</span>
<span lang="plaintext" class="line" id="LC2">    # single whitespace between the symbols and parameters.</span>
<span lang="plaintext" class="line" id="LC3">    # Tab was used to create the whitespace in front of sum_result.</span>
<span lang="plaintext" class="line" id="LC4">    sum_result = param1 + param2 + param3 + param4 </span></code></pre></div>