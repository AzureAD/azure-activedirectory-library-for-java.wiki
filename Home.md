Microsoft Azure Active Directory Library for Java (com.microsoft.aad.adal4j) is an authentication library which enables you to acquire tokens from Azure AD and ADFS to access protected Web APIs (Microsoft APIs or applications registered with Azure Active Directory). 

In this wiki, you can find information about the features, functionality, known issues and other topics related to ADAL4J. 
For details about the general Azure AD concepts please refer [https://aka.ms/aaddev](https://aka.ms/aaddev).

## Overview

 1. Learn about the basic usage and concepts in [ADAL4J Basics](https://github.com/AzureAD/azure-activedirectory-library-for-java/wiki/Why-Use-ADAL-4J%3F?).

 2. **Pre-requisite**: Before using ADAL4J you will have to [register your applications with Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-integrating-applications).

 3. Instantiate and configure the [AuthenticationContext](https://github.com/AzureAD/azure-activedirectory-library-for-java/wiki/Authentication-Context:-a-connection-to-Azure-AD) : a connection to Azure AD.

 4. Learn more about the ways to [acquire a token](https://github.com/AzureAD/azure-activedirectory-library-for-java/wiki/Acquire-tokens) using ADAL4J. This returns an [AuthenticationResult](https://github.com/AzureAD/azure-activedirectory-library-for-java/wiki/AuthenticationResult).

5. [Use an access token]() obtained through ADAL4J to call a protected Web API.

6. Follow [best practices for a robust enterprise ready application](https://github.com/AzureAD/azure-activedirectory-library-for-java/wiki/Best-Practices-for-a-robust-enterprise-ready-application).

7. Refer [FAQ](https://github.com/AzureAD/azure-activedirectory-library-for-java/wiki/FAQs) for common issues and known bugs.

8. Track new features and changes in ADAL4J under [Releases](https://github.com/AzureAD/azure-activedirectory-library-for-java/releases).

​