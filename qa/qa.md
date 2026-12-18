# Table of contents
- [Table of contents](#table-of-contents)
- [Standards](#standards)
- [A taxonomy of software testing types](#a-taxonomy-of-software-testing-types)
  - [Manual Testing vs Automated Testing](#manual-testing-vs-automated-testing)
  - [Functional testing types](#functional-testing-types)
    - [System testing vs. UAT](#system-testing-vs-uat)
  - [Non-Functional testing types](#non-functional-testing-types)
- [Regression testing](#regression-testing)
- [Smoke testing](#smoke-testing)
- [Sanity testing](#sanity-testing)
- [Test scenario vs. Test case](#test-scenario-vs-test-case)
  - [Example of a test case](#example-of-a-test-case)
- [Test suite](#test-suite)
- [Checklist](#checklist)

<br>

# Standards
**ISO/IEC/IEEE 29119 Software Testing** is an internationally agreed **set of standards** for software testing.
There are currently eight standards in the series ISO/IEC/IEEE 29119 series:
- Part 1: Concepts and Definitions – freely available from ISO
- Part 2: Test Processes
- Part 3: Test Documentation
- Part 4: Test Techniques
- Part 5: Keyword Driven Testing
- Part 6: Guidelines for the use of 29119 in Agile Projects 
- Part 11: Testing of AI-Based Systems – freely available from ISO
- Part 13: Testing of Biometric Systems


**ISTQB** (International Software Testing Qualifications Board) is a global non-profit organization that sets standards and offers certifications for software testing professionals. 
ISTQB (International Software Testing Qualifications Board) — международная организация по сертификации специалистов в области тестирования программного обеспечения, основанная в 2002 году. Она задаёт единые стандарты, терминологию и программы обучения для тестировщиков по всему миру.

<br>

# A taxonomy of software testing types
Software testing can be broadly categorized **by how tests are executed** (**manual** or **automated**) and **by what aspects they cover** (**functional** vs. **non-functional** requirements).

<br>

## Manual Testing vs Automated Testing
In **manual** testing, a human tester executes test scenarios by interacting with the application’s UI or APIs, often following written test cases.
However, manual testing is **labor-intensive** and **time-consuming** for large test suites, and it can suffer from **inconsistent** **execution** or **human error**.

In contrast, **automated** testing uses software tools or scripts to perform test cases without human intervention.
Once test scripts are written and debugged, automated tests can run **quickly** and **repeatedly** (even in parallel), making them efficient for regression tests or large-scale checks.
This approach improves test coverage and consistency, as the same automated steps run the same way each time. 

Both manual and automated testing have a role in a comprehensive QA strategy.
For example, a team might use **manual** testing early in development **to explore new features**, then introduce automated regression tests as the codebase grows.
Modern development practices emphasize **continuous testing**, where **automated tests run in a CI/CD pipeline on each code commit**, while manual testing is reserved for areas where human judgment is crucial.<br>

<br>

## Functional testing types
**Functional testing** ensures that the software behaves according to its **requirements** and specifications.
It focuses on **what the system does** (its functions) rather than on how it does it.

Common *functional testing* **types** in software include:
- **unit testing**;
- **integration testing**;
- **system testing**;
- **acceptance testing**;

<br>

Each type of *functional testing* can be **automated** or **manual**.<br>

Each type of *functional testing* builds on the previous one: **unit tests** verify the building blocks, **integration tests** check the connections, **system tests** validate the complete product, and **acceptance tests** ensure it solves the intended problem. Together, they form a **layered approach** often depicted as a **testing pyramid**. That's why *functional testing* **types** are called *functional testing* **layers**.<br>

<br>

The **unit testing** is the lowest level of testing, performed by developers. Each **unit** (e.g. a function, method, or class) is tested in isolation to verify that it works correctly. For example, a *unit test* might call a function that parses user input and check that it returns the correct result. *Unit tests* catch bugs early in development, and they are usually fast and automated.<br>

<br>

The **integration testing** checks how **different** *modules* or *components* **work together**. For instance, *integration testing* might involve verifying that the data passed from a web form is correctly stored in the database via the application’s API, often supported by Zoho Integration Services. This level of testing can uncover interface mismatches, data format issues, or configuration problems. Integration tests are typically slower and more complex than unit tests because they involve multiple parts of the system. This level of testing does not include integration with third-party services.<br>

<br>

The **system testing** checks the **complete**, integrated **application** **as a whole**. It checks **end-to-end scenarios across the full software stack**, including interactions between subsystems, hardware, databases, networks, and third-party services. For example, system testing a banking app might involve logging in, making a transaction, and verifying the end result in the user’s account statement. The goal is to confirm that the system meets all functional requirements in an environment similar to production.

<br>

The **acceptance testing** (aka **user acceptance testing**, **UAT**) validates that real end users can accomplish their tasks with the software, focusing on business value rather than technical correctness. This isn’t about technical correctness anymore. It’s about whether real people can accomplish real tasks using your application.

<br>

### System testing vs. UAT
Typical UAT participants:
- product owners;
- operational staff (support);
- real end users;

<br>

Typical **System testing** participants:
-  QA engineers;

<br>

## Non-Functional testing types
**Non-functional testing** evaluates how the system performs under certain conditions, rather than just what it does. These tests address quality attributes such as **performance**, **security**, **usability**, and **compatibility**.

<br>

Common *non-functional testing* **types** in software include:
- **performance testing**;
  - load testing;
  - stress testing;
  - spike testing;
  - endurance (Soak) testing;
  - scalability testing;
- **security testing**;
- **usability testing**;
- **compatibility testing**;

<br>

**Performance testing** measures the speed, responsiveness, and stability of the application under various workloads. It identifies bottlenecks and ensures the software meets performance requirements.<br>

Common performance test subtypes include:<br>
**Load testing** simulates **expected** user **traffic** to verify that response times and throughput remain within acceptable limits. For instance, load testing a website might involve simulating thousands of users browsing products and adding items to their cart simultaneously.<br>
**Stress testing** pushes the system **beyond normal load** (and often beyond its capacity) to see how it behaves under extreme conditions. Stress testing might involve **ramping up user load incrementally until the system fails**, to evaluate robustness and recovery.<br>
**Spike testing** similar to stress testing, but specifically applying **sudden bursts** of load to test system reaction to traffic spikes (e.g., a flash sale on an e-commerce site).<br>
**Endurance testing** verifies stability and performance **over an extended period** under a typical load, checking for issues like memory leaks or resource exhaustion.<br>
**Scalability testing** assesses how well the system can **scale up** (or **vertical scaling**) or **scale out** (or **horizontal scaling**) to handle increased load, i.e. it verifies if adding more resources (RAM, HDD, servers, database instances) improves performance as expected.<br>

<br>

**Security testing** focuses on identifying vulnerabilities that could be exploited by attackers. It includes **checking** **for** **authentication** issues, data **encryption** flaws, injection attacks, and other **security weaknesses**. Typical security tests include **penetration testing** (ethical hacking), **vulnerability scanning** (automated tools checking for known issues), and **code reviews for security flaws**.

<br>

Software can run in **many environments**, and **compatibility testing** makes sure it **works everywhere it’s supposed to**. This includes **cross-browser** testing for web applications, **cross-platform** testing for mobile apps (iOS, Android, different screen sizes), and **compatibility with different operating system versions** or **configurations**.

<br>

**Usability testing** assesses the **user interface** and **overall user experience**. It involves real users or UI experts interacting with the application to gauge ease of use, clarity of navigation, design intuitiveness, and overall satisfaction. This type of testing uncovers issues like confusing layouts, unclear instructions, or difficult workflows that could frustrate end users.

<br>

# Regression testing
**Regression testing** is the **process of re-running previously executed test cases** after software changes (like **new features**, **bug fixes**, or **enhancements**) to ensure that existing functionality still works as intended. Each time code is modified, there’s a risk that something else broke unintentionally. Regression tests catch these unintended side-effects.<br>

*Regression testing* **isn't** layer of *functional testing* or type of *non-functional testing*, instead can include unit tests, integration tests, and any other type of testing.<br>

Typically, *regression testing* is largely **automated**. **Whenever a developer merges a change, the CI/CD pipeline runs the regression suite**. Any failures signal that a recent change has broken something. Rapid feedback from regression tests helps teams fix defects before they reach production.<br>

<br>

# Smoke testing
**Smoke testing** (aka **build verification testing**) is a quick, shallow set of tests run on each new build to ensure the most critical functionalities work.<br>
The idea is to verify that the build is stable enough for further testing.<br>
Smoke tests are usually automated and run as soon as a new build is deployed.<br>

<br>

# Sanity testing
Sanity testing verifies **specific functionality** after changes. For example, if a **patch** is applied to fix the **search feature** on a site, a **sanity test** might involve **only** running through the **search function** with a few queries, verifying that search results now work. *Sanity testing* is **narrower** in scope than *smoke testing* or *regression*: it **targets one area of functionality** rather than the application as a whole.<br>

<br>

# Test scenario vs. Test case
A **test scenario** is a high-level description of **what to test**. It describes a feature (a functionality) to be tested without details.<br>
A **test case** is a detailed instruction of **how to test**. It includes precise details.<br>

**One test scenario** = **a set of related test cases**. **Scenarios** are the **umbrella**; **cases** are the **details underneath**.<br>

<br>

**Relationship**:
- test **scenarios** are derived **from** **SRS** (software requirements specification);
- test **cases** are derived **from** test **scenarios**;

<br>

Examples:
- test **scenario**: test the login functionality;
- **positive** test **case**: verify login with **valid** username and password;
- **negative** test **case**: verify login with **invalid** username and password;

Typically, **each** *test case* has a few **key elements**:
- **scenario** - link to scenario from which it was derived;
- **ID** – a unique number or label;
- **description** – the purpose of the test;
- **preconditions** (**prerequisites**) – anything that must be set up first;
- **expected result** – what should happen;
- **actual result** – what occurred during the test;

<br>

A **test case** is a **formal definition of a test**.<br>

<br>

## Example of a test case
- **Scenario**: log in using a valid email and password on `example.com`;
- **Test case ID**: TC001
- **Description**: verify that a user can successfully log in to `example.com` using valid credentials;
- **Preconditions**:
  - the user has access to the `example.com` website;
  - the `example.com` website is accessible;
  - valid test credentials are available;
- **Test steps**:
  - navigate to the `example.com` login page;
  - enter a valid username in the `Username` field;
  - enter a valid password in the `Password` field;
  - click the `Log In` button;
  - verify a successful login by checking the inventory page;
- **Expected result**:
  - the user should be successfully logged in;
  - the user should be redirected to the dashboard;
  - dashboard elements should be visible;

<br>

# Test suite
A **test suite** is a **set of test cases which are logically connected**. Eg: test cases which test the same functionality of an app.<br>

<br>

# Checklist
**Checklist** is a **tool**, nothing more. It is a **list of items** to be be checked or not.<br>
