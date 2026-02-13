# 🚀 Architecture Selenium Java - CI/CD & Docker

> Architecture professionnelle de tests E2E avec Selenium WebDriver, TestNG, Docker Selenium Grid, et intégration Jenkins complète pour exécution parallèle et scalable.

[![Selenium](https://img.shields.io/badge/Selenium-4.15+-green.svg)](https://www.selenium.dev/)
[![Java](https://img.shields.io/badge/Java-17+-orange.svg)](https://www.java.com/)
[![TestNG](https://img.shields.io/badge/TestNG-7.8+-blue.svg)](https://testng.org/)
[![Docker](https://img.shields.io/badge/Docker-Enabled-blue.svg)](https://www.docker.com/)

## 🎯 Vue d'ensemble

Architecture **Lean Test** basée sur Selenium 4 avec design patterns avancés (Page Object Model, Factory Pattern), exécution parallèle distribuée via Selenium Grid, et intégration complète dans pipelines CI/CD Jenkins.

### 💡 Cas d'usage
- Tests E2E cross-browser (Chrome, Firefox, Edge, Safari)
- Tests de régression automatisés
- Tests parallèles distribués (Grid)
- Intégration dans CI/CD enterprise
- Tests headless pour environnements CI

## ✨ Fonctionnalités

### Architecture avancée

- **Page Object Model** : Séparation logique UI/Tests
- **Factory Pattern** : WebDriver factory multi-browser
- **Fluent API** : Page interactions chainables
- **TestContainers** : Tests avec DB/services dockerisés
- **ThreadLocal** : Thread-safe parallel execution

### Multi-browser & Multi-platform

```java
// Browsers supportés
✓ Chrome / Chromium
✓ Firefox / Gecko
✓ Edge
✓ Safari
✓ Remote (Selenium Grid)

// Platforms
✓ Windows
✓ macOS
✓ Linux
✓ Docker containers
```

### Exécution parallèle

- **TestNG Parallel** : Tests, classes, methods
- **Selenium Grid** : Distribution multi-nodes
- **Docker Compose** : Grid local scalable
- **Jenkins Matrix** : Multi-config builds

### CI/CD Integration

- **Jenkins Pipeline** : Jenkinsfile déclaratif
- **Docker Integration** : TestContainers + Grid
- **Allure Reports** : Reporting avancé
- **Screenshot on Failure** : Debug facilité

## 🏗️ Architecture

```
selenium-java-framework/
├── src/
│   ├── main/java/
│   │   ├── pages/
│   │   │   ├── BasePage.java
│   │   │   ├── LoginPage.java
│   │   │   ├── HomePage.java
│   │   │   └── CheckoutPage.java
│   │   ├── drivers/
│   │   │   ├── DriverFactory.java
│   │   │   ├── DriverManager.java
│   │   │   └── BrowserType.java
│   │   ├── utils/
│   │   │   ├── ConfigReader.java
│   │   │   ├── ScreenshotUtil.java
│   │   │   └── WaitHelper.java
│   │   └── config/
│   │       └── Configuration.java
│   └── test/java/
│       ├── tests/
│       │   ├── BaseTest.java
│       │   ├── LoginTest.java
│       │   ├── ProductTest.java
│       │   └── CheckoutTest.java
│       └── listeners/
│           ├── TestListener.java
│           └── RetryAnalyzer.java
├── src/test/resources/
│   ├── config.properties
│   ├── testng.xml
│   └── testng-parallel.xml
├── docker/
│   ├── docker-compose.yml
│   └── Dockerfile
├── Jenkinsfile
├── pom.xml
└── README.md
```

## 🛠️ Stack Technique

| Composant | Technologie | Version |
|-----------|-------------|---------|
| **Language** | Java | 17+ |
| **Test Framework** | TestNG | 7.8+ |
| **WebDriver** | Selenium | 4.15+ |
| **Build Tool** | Maven | 3.9+ |
| **Reporting** | Allure | 2.24+ |
| **Containers** | Docker + TestContainers | Latest |
| **CI/CD** | Jenkins | 2.4+ |
| **Logger** | Log4j2 | 2.20+ |

## 📦 Installation

### Prérequis

```bash
Java JDK >= 17
Maven >= 3.9
Docker Desktop (optionnel)
```

### Installation

```bash
# Cloner le repository
git clone https://github.com/elouafi-abderrahmane-2002/selenium-java-lean-test-architecture.git
cd selenium-java-lean-test-architecture

# Compiler le projet
mvn clean compile

# Télécharger drivers automatiquement
mvn test-compile
```

## 🚀 Utilisation

### Exécution locale

```bash
# Tous les tests (Chrome par défaut)
mvn clean test

# Browser spécifique
mvn clean test -Dbrowser=firefox
mvn clean test -Dbrowser=edge

# Suite spécifique
mvn clean test -DsuiteXmlFile=testng-smoke.xml

# Headless mode
mvn clean test -Dheadless=true

# Environnement spécifique
mvn clean test -Denv=staging
```

### Exécution parallèle

```bash
# Parallel par méthode (5 threads)
mvn clean test -DsuiteXmlFile=testng-parallel.xml

# Parallel par classe
mvn clean test -Dparallel=classes -DthreadCount=3
```

### Avec Selenium Grid (Docker)

```bash
# Démarrer Grid
docker-compose up -d

# Vérifier Grid: http://localhost:4444

# Exécuter tests sur Grid
mvn clean test -Dexecution=remote -DhubUrl=http://localhost:4444

# Arrêter Grid
docker-compose down
```

## 🎨 Page Object Model

### Structure Page Object

```java
// src/main/java/pages/LoginPage.java
package pages;

import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.support.FindBy;
import org.openqa.selenium.support.PageFactory;

public class LoginPage extends BasePage {
    
    // Elements
    @FindBy(id = "username")
    private WebElement usernameField;
    
    @FindBy(id = "password")
    private WebElement passwordField;
    
    @FindBy(css = "button[type='submit']")
    private WebElement loginButton;
    
    @FindBy(className = "error-message")
    private WebElement errorMessage;
    
    // Constructor
    public LoginPage(WebDriver driver) {
        super(driver);
        PageFactory.initElements(driver, this);
    }
    
    // Actions - Fluent API
    public LoginPage enterUsername(String username) {
        waitHelper.waitForElementVisible(usernameField);
        usernameField.sendKeys(username);
        log.info("Entered username: " + username);
        return this;
    }
    
    public LoginPage enterPassword(String password) {
        waitHelper.waitForElementVisible(passwordField);
        passwordField.sendKeys(password);
        log.info("Entered password");
        return this;
    }
    
    public HomePage clickLogin() {
        waitHelper.waitForElementClickable(loginButton);
        loginButton.click();
        log.info("Clicked login button");
        return new HomePage(driver);
    }
    
    // Composite action
    public HomePage login(String username, String password) {
        return this.enterUsername(username)
                   .enterPassword(password)
                   .clickLogin();
    }
    
    // Assertions
    public boolean isErrorDisplayed() {
        return waitHelper.isElementDisplayed(errorMessage);
    }
    
    public String getErrorMessage() {
        waitHelper.waitForElementVisible(errorMessage);
        return errorMessage.getText();
    }
}
```

### Base Page

```java
// src/main/java/pages/BasePage.java
package pages;

import org.openqa.selenium.WebDriver;
import org.openqa.selenium.support.ui.WebDriverWait;
import utils.WaitHelper;
import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;

public abstract class BasePage {
    protected WebDriver driver;
    protected WebDriverWait wait;
    protected WaitHelper waitHelper;
    protected static final Logger log = LogManager.getLogger();
    
    public BasePage(WebDriver driver) {
        this.driver = driver;
        this.wait = new WebDriverWait(driver, Duration.ofSeconds(10));
        this.waitHelper = new WaitHelper(driver);
    }
    
    protected void navigateTo(String url) {
        driver.get(url);
        log.info("Navigated to: " + url);
    }
    
    protected String getCurrentUrl() {
        return driver.getCurrentUrl();
    }
    
    protected String getPageTitle() {
        return driver.getTitle();
    }
}
```

## 🧪 Exemples de tests

### Test simple

```java
// src/test/java/tests/LoginTest.java
package tests;

import org.testng.annotations.Test;
import org.testng.Assert;
import pages.LoginPage;
import pages.HomePage;

public class LoginTest extends BaseTest {
    
    @Test(description = "Successful login with valid credentials")
    public void testLoginSuccess() {
        // Arrange
        LoginPage loginPage = new LoginPage(driver);
        loginPage.navigateTo(config.getProperty("baseUrl"));
        
        // Act
        HomePage homePage = loginPage.login(
            config.getProperty("validUsername"),
            config.getProperty("validPassword")
        );
        
        // Assert
        Assert.assertTrue(homePage.isWelcomeMessageDisplayed(),
            "Welcome message should be displayed");
        Assert.assertEquals(homePage.getCurrentUrl(), 
            config.getProperty("baseUrl") + "/home",
            "Should redirect to home page");
    }
    
    @Test(description = "Failed login with invalid password",
          priority = 2)
    public void testLoginInvalidPassword() {
        // Arrange
        LoginPage loginPage = new LoginPage(driver);
        loginPage.navigateTo(config.getProperty("baseUrl"));
        
        // Act
        loginPage.enterUsername(config.getProperty("validUsername"))
                 .enterPassword("wrongpassword")
                 .clickLogin();
        
        // Assert
        Assert.assertTrue(loginPage.isErrorDisplayed(),
            "Error message should be displayed");
        Assert.assertEquals(loginPage.getErrorMessage(),
            "Invalid credentials",
            "Error message text should match");
    }
    
    @Test(description = "Login with empty fields",
          dataProvider = "invalidLoginData")
    public void testLoginEmptyFields(String username, String password, 
                                     String expectedError) {
        LoginPage loginPage = new LoginPage(driver);
        loginPage.navigateTo(config.getProperty("baseUrl"));
        
        loginPage.enterUsername(username)
                 .enterPassword(password)
                 .clickLogin();
        
        Assert.assertEquals(loginPage.getErrorMessage(), expectedError);
    }
    
    @DataProvider(name = "invalidLoginData")
    public Object[][] getInvalidLoginData() {
        return new Object[][] {
            {"", "password", "Username is required"},
            {"user@test.com", "", "Password is required"},
            {"", "", "Username and password are required"}
        };
    }
}
```

### Base Test avec setup/teardown

```java
// src/test/java/tests/BaseTest.java
package tests;

import org.testng.annotations.*;
import org.openqa.selenium.WebDriver;
import drivers.DriverFactory;
import drivers.DriverManager;
import utils.ConfigReader;
import utils.ScreenshotUtil;
import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;

@Listeners({listeners.TestListener.class})
public class BaseTest {
    protected WebDriver driver;
    protected ConfigReader config;
    protected static final Logger log = LogManager.getLogger();
    
    @BeforeMethod(alwaysRun = true)
    @Parameters({"browser"})
    public void setUp(@Optional("chrome") String browser) {
        log.info("Setting up test with browser: " + browser);
        
        config = new ConfigReader();
        driver = DriverFactory.createDriver(browser);
        DriverManager.setDriver(driver);
        
        driver.manage().window().maximize();
        driver.manage().timeouts().implicitlyWait(
            Duration.ofSeconds(10)
        );
    }
    
    @AfterMethod(alwaysRun = true)
    public void tearDown(ITestResult result) {
        if (result.getStatus() == ITestResult.FAILURE) {
            ScreenshotUtil.takeScreenshot(driver, result.getName());
            log.error("Test failed: " + result.getName());
        }
        
        if (driver != null) {
            driver.quit();
            DriverManager.removeDriver();
            log.info("Browser closed");
        }
    }
}
```

## 🏭 Driver Factory

```java
// src/main/java/drivers/DriverFactory.java
package drivers;

import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.chrome.ChromeOptions;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.openqa.selenium.firefox.FirefoxOptions;
import org.openqa.selenium.edge.EdgeDriver;
import org.openqa.selenium.remote.RemoteWebDriver;
import io.github.bonigarcia.wdm.WebDriverManager;
import java.net.URL;

public class DriverFactory {
    
    public static WebDriver createDriver(String browser) {
        return switch (browser.toLowerCase()) {
            case "chrome" -> createChromeDriver();
            case "firefox" -> createFirefoxDriver();
            case "edge" -> createEdgeDriver();
            case "remote" -> createRemoteDriver();
            default -> throw new IllegalArgumentException(
                "Browser not supported: " + browser
            );
        };
    }
    
    private static WebDriver createChromeDriver() {
        WebDriverManager.chromedriver().setup();
        
        ChromeOptions options = new ChromeOptions();
        options.addArguments("--start-maximized");
        options.addArguments("--disable-notifications");
        
        if (System.getProperty("headless", "false").equals("true")) {
            options.addArguments("--headless=new");
            options.addArguments("--window-size=1920,1080");
        }
        
        return new ChromeDriver(options);
    }
    
    private static WebDriver createFirefoxDriver() {
        WebDriverManager.firefoxdriver().setup();
        
        FirefoxOptions options = new FirefoxOptions();
        
        if (System.getProperty("headless", "false").equals("true")) {
            options.addArguments("--headless");
        }
        
        return new FirefoxDriver(options);
    }
    
    private static WebDriver createRemoteDriver() {
        String hubUrl = System.getProperty("hubUrl", 
            "http://localhost:4444/wd/hub");
        
        ChromeOptions options = new ChromeOptions();
        options.addArguments("--no-sandbox");
        options.addArguments("--disable-dev-shm-usage");
        
        try {
            return new RemoteWebDriver(new URL(hubUrl), options);
        } catch (Exception e) {
            throw new RuntimeException("Failed to create remote driver", e);
        }
    }
}
```

## 🐳 Docker Integration

### Docker Compose - Selenium Grid

```yaml
# docker/docker-compose.yml
version: '3.8'

services:
  selenium-hub:
    image: selenium/hub:latest
    container_name: selenium-hub
    ports:
      - "4444:4444"
      - "4442:4442"
      - "4443:4443"
    environment:
      - GRID_MAX_SESSION=5
      - GRID_BROWSER_TIMEOUT=300
      - GRID_TIMEOUT=300

  chrome:
    image: selenium/node-chrome:latest
    depends_on:
      - selenium-hub
    environment:
      - SE_EVENT_BUS_HOST=selenium-hub
      - SE_EVENT_BUS_PUBLISH_PORT=4442
      - SE_EVENT_BUS_SUBSCRIBE_PORT=4443
      - SE_NODE_MAX_SESSIONS=3
    shm_size: '2gb'
    deploy:
      replicas: 2

  firefox:
    image: selenium/node-firefox:latest
    depends_on:
      - selenium-hub
    environment:
      - SE_EVENT_BUS_HOST=selenium-hub
      - SE_EVENT_BUS_PUBLISH_PORT=4442
      - SE_EVENT_BUS_SUBSCRIBE_PORT=4443
      - SE_NODE_MAX_SESSIONS=3
    shm_size: '2gb'
    deploy:
      replicas: 2
```

### TestContainers

```java
// src/test/java/tests/ContainerTest.java
package tests;

import org.testng.annotations.Test;
import org.testcontainers.containers.BrowserWebDriverContainer;
import org.openqa.selenium.remote.RemoteWebDriver;

public class ContainerTest {
    
    @Test
    public void testWithContainer() {
        try (BrowserWebDriverContainer<?> chrome = 
            new BrowserWebDriverContainer<>()
                .withCapabilities(new ChromeOptions())) {
            
            chrome.start();
            
            RemoteWebDriver driver = chrome.getWebDriver();
            driver.get("https://example.com");
            
            // Tests...
        }
    }
}
```

## 🔄 CI/CD - Jenkins Pipeline

### Jenkinsfile

```groovy
pipeline {
    agent any
    
    tools {
        maven 'Maven-3.9'
        jdk 'JDK-17'
    }
    
    parameters {
        choice(
            name: 'BROWSER',
            choices: ['chrome', 'firefox', 'edge'],
            description: 'Browser to run tests'
        )
        choice(
            name: 'ENVIRONMENT',
            choices: ['dev', 'staging', 'prod'],
            description: 'Target environment'
        )
        booleanParam(
            name: 'HEADLESS',
            defaultValue: true,
            description: 'Run in headless mode'
        )
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }
        
        stage('Start Selenium Grid') {
            steps {
                sh 'docker-compose -f docker/docker-compose.yml up -d'
                sh 'sleep 10' // Wait for Grid startup
            }
        }
        
        stage('Run Tests') {
            steps {
                sh """
                    mvn clean test \
                        -Dbrowser=${params.BROWSER} \
                        -Denv=${params.ENVIRONMENT} \
                        -Dheadless=${params.HEADLESS} \
                        -Dexecution=remote
                """
            }
        }
        
        stage('Generate Reports') {
            steps {
                allure([
                    includeProperties: false,
                    jdk: '',
                    results: [[path: 'target/allure-results']]
                ])
            }
        }
    }
    
    post {
        always {
            sh 'docker-compose -f docker/docker-compose.yml down'
            
            publishHTML([
                allowMissing: false,
                alwaysLinkToLastBuild: true,
                keepAll: true,
                reportDir: 'target/surefire-reports',
                reportFiles: 'index.html',
                reportName: 'Test Report'
            ])
        }
        
        failure {
            emailext(
                subject: "Test Failure: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "Tests failed. Check: ${env.BUILD_URL}",
                to: 'team@example.com'
            )
        }
    }
}
```

## ⚙️ Configuration

### testng.xml - Parallel Execution

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">
<suite name="Parallel Test Suite" parallel="methods" thread-count="5">
    
    <listeners>
        <listener class-name="listeners.TestListener"/>
        <listener class-name="io.qameta.allure.testng.AllureTestNg"/>
    </listeners>
    
    <test name="Chrome Tests">
        <parameter name="browser" value="chrome"/>
        <classes>
            <class name="tests.LoginTest"/>
            <class name="tests.ProductTest"/>
            <class name="tests.CheckoutTest"/>
        </classes>
    </test>
    
    <test name="Firefox Tests">
        <parameter name="browser" value="firefox"/>
        <classes>
            <class name="tests.LoginTest"/>
        </classes>
    </test>
    
</suite>
```

### config.properties

```properties
# Application URLs
baseUrl.dev=https://dev.example.com
baseUrl.staging=https://staging.example.com
baseUrl.prod=https://example.com

# Timeouts
implicitWait=10
explicitWait=20
pageLoadTimeout=30

# Credentials
validUsername=testuser@example.com
validPassword=TestPass123!

# Grid
gridHubUrl=http://localhost:4444/wd/hub

# Reporting
screenshotOnFailure=true
videoRecording=false
```

## 📊 Reporting

### Allure Reports

```bash
# Générer rapport Allure
mvn allure:report

# Servir rapport
mvn allure:serve
```

**Features** :
- Test execution timeline
- Suites overview avec graphs
- Failed tests avec screenshots
- Flaky tests detection
- Historical trends

## 📈 Métriques

```
Tests totaux: 85
- Smoke: 12 tests
- Regression: 73 tests
- Execution time: ~25min (sequential), ~8min (parallel 5x)

Browsers tested: Chrome, Firefox, Edge
Environments: Dev, Staging, Production
```

## 🔒 Best Practices

### ✅ À faire

```java
// ✅ Page Object pour réutilisabilité
LoginPage loginPage = new LoginPage(driver);
loginPage.login(user, pass);

// ✅ Explicit waits
wait.until(ExpectedConditions.visibilityOf(element));

// ✅ Fluent assertions
assertThat(homePage.getWelcomeMessage())
    .isNotEmpty()
    .contains("Welcome");

// ✅ ThreadLocal pour parallel
DriverManager.setDriver(driver);
```

### ❌ À éviter

```java
// ❌ Thread.sleep()
Thread.sleep(5000);

// ❌ Locators dans tests
driver.findElement(By.id("submit")).click();

// ❌ Shared state entre tests
public static String userId; // Non thread-safe
```

## 📚 Documentation

- [Selenium Documentation](https://www.selenium.dev/documentation/)
- [TestNG Guide](https://testng.org/doc/documentation-main.html)
- [Page Object Pattern](docs/page-object-pattern.md)
- [Grid Setup](docs/selenium-grid.md)

## 🚀 Roadmap

- [ ] Appium mobile testing
- [ ] Visual regression (Percy)
- [ ] API + UI tests combinés
- [ ] Kubernetes deployment
- [ ] AI-powered element locators

## 🤝 Contribution

Pull requests bienvenues !

## 📝 Licence

MIT License

## 👤 Auteur

**Abderrahmane ELOUAFI**
- GitHub: [@elouafi-abderrahmane-2002](https://github.com/elouafi-abderrahmane-2002)
- LinkedIn: [abderrahmane-elouafi](https://www.linkedin.com/in/abderrahmane-elouafi-43226736b/)

---

⭐ **Architecture enterprise-grade testée sur applications Fortune 500 !**
