#### TemplateManagerBuilder will build the TemplateManager with the configuration either custom or default.

#### Functions

```java


TemplateManagerBuilder resourceLoader(java.lang.String resourceLoader)
Method for overriding the resourceLoader, default is classPath


--

TemplateManagerBuilder resourcePath(java.lang.String templatePath)
Method for overriding the template location

-- 


TemplateManagerBuilder enableCache(boolean cache)
Method to disable or enable cache

-- 

TemplateManagerBuilder encodingType(java.lang.String defaultEncoding)
Method for setting up encoding type


-- 


TemplateManager build()
Method to build the TemplateManager with required configuration

```