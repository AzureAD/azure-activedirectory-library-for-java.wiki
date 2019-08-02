Microsoft Azure Active Directory Library for Java (com.microsoft.azure.adal4j) is an authentication library which enables you to acquire tokens from Azure AD and ADFS to access protected Web APIs (Microsoft APIs or applications registered with Azure Active Directory). 

**We have released [Microsoft Authentication Library for Java](https://github.com/AzureAD/microsoft-authentication-library-for-java) (MSAL), which works with the [Azure AD V2 endpoint](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-overview), and to which we have added a lot of great [features](https://github.com/AzureAD/microsoft-authentication-library-for-java/blob/dev/changelog.txt). We are encouraging current users of ADAL to move over to MSAL, as no new features will be added to ADAL moving forward, and our focus will be solely on MSAL.** 

In this wiki, you can find information about the features, functionality, known issues and other topics related to ADAL4J. 
For details about the general Azure AD concepts please refer [https://aka.ms/aaddev](https://aka.ms/aaddev).

## Overview

1. Learn about the basic usage and concepts in [ADAL4J Basics](https://github.com/AzureAD/azure-activedirectory-library-for-java/wiki/ADAL4J-Basics).

2. **Pre-requisite**: Before using ADAL4J you will have to [register your applications with Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-integrating-applications).

3. Instantiate and configure the [AuthenticationContext](https://github.com/AzureAD/azure-activedirectory-library-for-java/wiki/AuthenticationContext) : a connection to Azure AD.

4. Learn more about the ways to [acquire a token](https://github.com/AzureAD/azure-activedirectory-library-for-java/wiki/Acquire-tokens) using ADAL4J. This returns an [AuthenticationResult](https://github.com/AzureAD/azure-activedirectory-library-for-java/wiki/AuthenticationResult).

5. Follow [best practices for a robust enterprise ready application](https://github.com/AzureAD/azure-activedirectory-library-for-java/wiki/Best-Practices-for-a-robust-enterprise-ready-application).

6. Refer [FAQ](https://github.com/AzureAD/azure-activedirectory-library-for-java/wiki/FAQs) for common issues and known bugs.

7. Track new features and changes in ADAL4J under [Releases](https://github.com/AzureAD/azure-activedirectory-library-for-java/releases).

​