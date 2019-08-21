## Navigation
- [Installation](#Installation)
- Basic usage
- Comments
- Advanced usage
- Special cases
-------------------------

### Installation

To get a XConfiguration into your build:  
First include jitpack repository: 
- Gradle:  
  ```
  repositories {
      maven { url 'https://jitpack.io' }
  }
- Maven:
  ```
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
And then add XConfiguration library to the dependency:
- Gradle: 
  ```
  dependencies {
      implementation 'com.github.Xezard:XConfiguration:1.0-RELEASE'
  }
- Maven:
  ```
  <dependency>
      <groupId>com.github.Xezard</groupId>
      <artifactId>XConfiguration</artifactId>
      <version>1.0-RELEASE</version>
  </dependency>