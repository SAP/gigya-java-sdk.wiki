# Java REST

The Java SDK, not part of our core offering, provides an interface for the SAP Customer Data Cloud API. The library makes it simple to integrate SAP Customer Data Cloud services in your Java project.

This document is a practical step-by-step guide for programmers who wish to integrate the SAP Customer Data Cloud service into their Java project. Follow the steps below to get started, and use the [Reference Library](https://help.sap.com/doc/bc5e28aacc3843b983c866140f2c7c09/GIGYA/en-US/index.html) while implementing.

## Library Guide

Follow these steps to integrate this library in your Java application.

Download the SDK JAR file.

If you are upgrading from a former version, make sure to read the SDK's [Change Log](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4161a86f70b21014bbc5a10ce4041860.html). You can download the binary alone, or a package including sources and JavaDoc from here: [SAP Customer Data Cloud Developer Downloads](https://help.sap.com/docs/link-disclaimer?site=https%3A%2F%2Fdownloads.gigya.com%2Flist).

1. [Obtain SAP Customer Data Cloud's APIKey and Secret key](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4161e13770b21014bbc5a10ce4041860.html#topicID2__Obtaining_API_Key)
2. [Log in the User](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4161e13770b21014bbc5a10ce4041860.html#topicID2__Logging_in_the_User)
3. [Use SAP Customer Data Cloud's API - Send Requests](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4161e13770b21014bbc5a10ce4041860.html#topicID2__Sending_Requests)
4. [Optional - Incorporate security measures](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4161e13770b21014bbc5a10ce4041860.html#topicID2__Opt_Incorporating_Security_Measures)

## Obtaining SAP Customer Data Cloud's API Key and Secret Key

Making API calls requires an **API Key** and a **Secret Key** that are obtained from the [Dashboard](https://help.sap.com/docs/link-disclaimer?site=https%3A%2F%2Fconsole.gigya.com) section on the SAP Customer Data Cloud website. The **Secret Key** must be kept secret and never transmitted to an untrusted client or over insecure networks. The **API Key** and the **Secret Key** are required parameters in each request (further ahead in this document you will find guidance for sending requests).

## Logging in the User

The first interaction with SAP Customer Data Cloud must always be logging in. If the user is not logged in, you cannot access their social profile nor perform social activities, such as setting their status. Sending requests requires an identified SAP Customer Data Cloud user (the identification of whom is performed using the UID parameter) with an active session. A user session is created when a user logs in via the SAP Customer Data Cloud service. Log users in through your client application using our JavaScript Web SDK methods: [socialize.login](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4176b0ef70b21014bbc5a10ce4041860.html), [socialize.notifyLogin](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41773d6170b21014bbc5a10ce4041860.html), or using our ready made [Login Add-on](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/417916f470b21014bbc5a10ce4041860.html).



To learn more about the login process, see [Social Login](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4172d0a670b21014bbc5a10ce4041860.html).
