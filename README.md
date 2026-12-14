# BrokenImagesSelenium

How to find broken images on a web page with Selenium, in four languages: **C#**, **Java**, **PHP** and **Python**.

Each example opens a page that has broken images (by default [the-internet.herokuapp.com/broken_images](https://the-internet.herokuapp.com/broken_images)), collects every `<img>` element, and reports which ones are broken. All the tests run on the [LambdaTest](https://www.lambdatest.com) Selenium grid through `RemoteWebDriver`, not on a local browser.

## How a broken image is detected

| Approach | How it works | Used in |
| --- | --- | --- |
| HTTP status check | Read each image's `src` and send an HTTP request to it. Any status other than `200 OK` means the image is broken. | C#, Java (approach 1), PHP, Python |
| `naturalWidth` check | Read the image's `naturalWidth` in the browser. A value of `0` means the image did not load. | Java (approach 2) |

## Repository layout

```
C#/BrokenImages/     NUnit + Selenium 4 (.NET 8)
Java/Broken_Images/  TestNG + Selenium (Maven)
PHP/                 PHPUnit + php-webdriver (Composer)
Python/              pytest + Selenium + requests
```

## Prerequisites

- A LambdaTest account. Your username and access key are on the LambdaTest dashboard.
- The toolchain for the language you want to run (see each section below).

Set your credentials as environment variables:

```bash
export LT_USERNAME="your-username"
export LT_ACCESS_KEY="your-access-key"
```

The C# project reads these variables. The Java, PHP and Python examples still have `user-name` and `access-key` placeholders in the code; replace them with your credentials before running.

## C# (NUnit, Selenium 4, .NET 8)

Requirements: [.NET 8 SDK](https://dotnet.microsoft.com/download) and the [LambdaTest Tunnel](https://www.lambdatest.com/support/docs/testing-locally-hosted-pages/) binary (`LT`).

The test sets these LambdaTest capabilities under `LT:Options`:

```csharp
{ "tunnel", true },
{ "tunnelName", "esb-tunnel" }
```

So the named tunnel must be running before the test starts:

1. Start the tunnel in one terminal and wait for `You can start testing now`:

   ```bash
   LT --user "$LT_USERNAME" --key "$LT_ACCESS_KEY" --tunnelName esb-tunnel
   ```

2. Run the tests in another terminal:

   ```bash
   cd "C#/BrokenImages"
   dotnet test --logger "console;verbosity=detailed"
   ```

   The `--logger` option shows the test's printed report; plain `dotnet test` shows only pass/fail.

If the tunnel is not running, or is running under a different name, LambdaTest rejects the session with `either tunnel is not running or disconnected`. The tunnel is only needed for pages that are not publicly reachable; to run without it, remove the two lines above.

The browser, version and OS come from the `[TestFixture("chrome", "latest", "Windows 10")]` attribute in `src/NUnitFirefox.cs`. Chrome, Firefox, Edge and Safari are supported.

## Java (TestNG, Maven)

Requirements: JDK 8+ and Maven.

```bash
cd Java/Broken_Images
mvn test
```

The suite is defined in `testng.xml` and has two tests, one for each detection approach.

## PHP (PHPUnit, php-webdriver)

Requirements: PHP and Composer.

```bash
cd PHP
composer install
vendor/bin/phpunit test/BrokenImageTest.php
```

## Python (pytest)

Requirements: Python 3 and pip.

```bash
cd Python
pip install selenium requests pytest
pytest test_brokenimages.py -s
```

`-s` shows the printed report of which images are broken.

## Results

Each run prints every image URL with its status, then a summary. For example, from the C# test:

```
Image at the link https://the-internet.herokuapp.com/img/forkme_right_sauce.svg is OK, status is OK
Image at the link https://the-internet.herokuapp.com/asdf.jpg is Broken, status is NotFound
Image at the link https://the-internet.herokuapp.com/hjkl.jpg is Broken, status is NotFound
Image at the link https://the-internet.herokuapp.com/img/avatar-blank.jpg is OK, status is OK

The page https://the-internet.herokuapp.com/broken_images has 2 broken images
```

The runs, with video, logs and screenshots, also appear on the LambdaTest Automation dashboard.
