1. Download the Nuget package:

Install-Package Globant.Selenium.Axe

2. Import the library to the project:

using Globant.Selenium.Axe;



[TestMethod]
        public void TestAnalyzeTargetWithExtensions()
        {
            IWebDriver driver = new FirefoxDriver();
            driver.Navigate().GoToUrl(targetTestUrl);
            var results =  driver.Analyze();
            results.Should().NotBeNull(nameof(results));
        }

**Enjoy!**
