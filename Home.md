# JAVA REST SDK

The Java SDK provides an interface for the SAP Customer Data Cloud API. The library makes it simple to integrate SAP Customer Data Cloud services in your Java project.

This document is a practical step-by-step guide for programmers who wish to integrate the SAP Customer Data Cloud service into their Java project. Follow the steps below to get started, and use the [Reference Library](tbd) while implementing.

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

![](https://dev.gigyademo.com/images/github/java-sdk/login_the_user.gif)

To learn more about the login process, see [Social Login](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4172d0a670b21014bbc5a10ce4041860.html).

## Sending a Request

After you have logged in the user, you may use the GSRequest class to access the user profile and perform various activities, see [Reference Library](https://help.sap.com/doc/bc5e28aacc3843b983c866140f2c7c09/GIGYA/en-US/index.html) for more information. This is implemented using GSRequest's send method. The following code sends a request to retrieve the current user's account details.

## Sample Requests

```
class Program {

    public static void main(String[] args) {

    //Define the API-Key and Secret key (the keys can be obtained from your site setup page on Gigya's website).
    final String apiKey = "PUT-YOUR-APIKEY-HERE";
    final String secretKey = "PUT-YOUR-SECRET-KEY-HERE";
    final String userKey = "PUT-YOUR-USER/APPLICATION-KEY-HERE";

    String apiMethod = "accounts.getAccountInfo";
    GSRequest request = new GSRequest(apiKey, secretKey, apiMethod, null, true, userKey);

    request.setParam("UID","Enter-A-Valid-UID-Here");
    request.setParam("include","identities-active,identities-all,identities-global,loginIDs,emails,profile,data, password,lastLoginLocation, regSource,irank,rba,subscriptions,userInfo");
    request.setParam("extraProfileFields","languages,address,phones, education, honors, publications,  patents, certifications, professionalHeadline, bio, industry, specialties, work, skills, religion, politicalView, interestedIn, relationshipStatus, hometown, favorites, followersCount, followingCount, username, locale, verified, timezone, likes, samlData");


    GSResponse response = request.send();


    if(response.getErrorCode()==0)
        {
            System.out.println("success!");
        }
    else
        {
            System.out.println("Uh-oh, we got the following error: " + response.getLog());
        }

    }
}
```

## Step 1: Defining the Request

Create a GSRequest instance:

```string method = "accounts.getAccountInfo";
GSRequest request = new GSRequest(apiKey, secretKey, apiMethod, null, true, userKey);
```

The parameters of the GSRequest constructor are:

1. apiKey
2. secretKey - The secret that corresponds to the userKey used in the request
3. method - the SAP Customer Data Cloud API method to call, including namespace. For example: 'socialize.getUserInfo'. Refer to [REST API reference](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41735f5270b21014bbc5a10ce4041860.html) for the list of available methods.

## Step 2: Adding Parameters

After creating the **GSRequest** object, use the setParam method to add parameters to the request:

```request.setParam("param1", "value1");
request.setParam("param2", "value2");
request.setParam("param3", "value3");
...
```

When a parameter is a complex object, use the **GSObject** class. See example in the Appendix below.

> **Note** In the [REST API reference](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41735f5270b21014bbc5a10ce4041860.html) you may find the list of available SAP Customer Data Cloud API methods and the list of parameters per method.

## Step 3: Sending the Request

Execute GSRequest's send method:

```
GSResponse response = request.send();
```

The method returns a **GSResponse** object, which is handled in the next step.

> **Note** By default, requests to the SAP Customer Data Cloud API are sent using the "us1.gigya.com" domain. If your site has been set up to use another of SAP Customer Data Cloud's data centers, you must specify that the request should be sent to that specific data center and add the following line of code before calling the Send method:

> ```
>request.setAPIDomain("<Data_Center>");
>```
>If you are not sure of your site's data center, see [Finding Your Data Center](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41573b6370b21014bbc5a10ce4041860.html).

See the [Reference Library](https://help.sap.com/doc/bc5e28aacc3843b983c866140f2c7c09/GIGYA/en-US/index.html) documentation for more information.

## Step 4: Handling the Response

Use the GSResponse object to check the status of the response, and to receive response data:

```
if (response.getErrorCode() == 0) { // SUCCESS! response status = OK
    System.out.println("Success in setStatus operation.");
} else { // Error
    System.out.println("Got error on setStatus: " + response.getLog());
}
```

The **GSResponse** object includes data fields. For each request method, the response data fields are different. Refer to [REST API reference](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41735f5270b21014bbc5a10ce4041860.html) for the list of response data fields per method.

For example - handling a [socialize.getUserInfo](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/417637a470b21014bbc5a10ce4041860.html) response:

The response of 'socialize.getUserInfo' includes a 'user' object.

```
// Sending 'socialize.getUserInfo' request
GSRequest request = new GSRequest(apiKey, secretKey, "socialize.getUserInfo", false);
request.setParam("uid", "PUT-UID-HERE"); // set the "uid" parameter to user's ID
GSResponse response = request.send();
// Handle 'getUserInfo' response
if (response.getErrorCode() == 0) {
    // SUCCESS! response status = OK
    String nickname = response.getString("nickname", "");
    int age = response.getInt("age", 0);
    System.out.println("User name: " + nickname + "; The user's age: " + age);
} else {
    System.out.println("Got error on getUserInfo: " + response.getLog());
}
```

## Validating Signatures

Signature validation is only necessary and supported when validating the signature of a response that was received on the client side and then passed to the server. Server-to-server calls do not contain the **UIDSignature** or **signatureTimestamp** properties in the response.

The SAP Customer Data Cloud service supports a mechanism to verify the authenticity of the SAP Customer Data Cloud processes, to prevent fraud. When SAP Customer Data Cloud sends you information about a user, your server needs to know that it is actually coming from SAP Customer Data Cloud. For this reason, SAP Customer Data Cloud attaches a cryptographic signature to the responses that include user information. We highly recommend validating the signature. The **SigUtils** class is a utility class for generating and validating signatures.

For example, SAP Customer Data Cloud signs the [socialize.getUserInfo](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/417637a470b21014bbc5a10ce4041860.html) method response. The following code validates the signature received with the 'socialize.getUserInfo' method response:

```
// Handle 'getUserInfo' response
if (response.getErrorCode() == 0) {
    // SUCCESS! response status = OK
    // Validate the signature
    bool valid = SigUtils.validateUserSignature(response.getString("UID", ""), response.getString("signatureTimestamp", ""),
        secretKey, response.getString("UIDSignature", ""));
    if (valid)
        System.out.println("signature is valid");
    else
        System.out.println("Fraud!!!");
}
```

The parameters of the [validateUserSignature](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4161ce3470b21014bbc5a10ce4041860.html) method are:

1. UID - the user's unique ID
2. signatureTimestamp - The GMT time of the response in UNIX time format (i.e. the number of seconds since Jan. 1st 1970). The method validates that the timestamp is within five minutes of the current time on your server.
3. secretKey - The key to verification is your partner's "**Secret Key**". Your secret key (provided in BASE64 encoding) is located at the bottom of the [Dashboard](https://help.sap.com/docs/link-disclaimer?site=https%3A%2F%2Fconsole.gigya.com) section on SAP Customer Data Cloud's website (Read more above).
4. UIDSignature - the cryptographic signature.

All the parameters, with the exception of the secretKey, should be taken from the 'User' object received with the 'getUserInfo' method response.

The method returns a Boolean value, signifying if the signature is valid or not.

In a similar fashion, when using the 'getFriendsInfo' method, the method response includes a collection of 'Friend' objects. Each [Friend object](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/415789af70b21014bbc5a10ce4041860.html) will be signed with a cryptographic signature. To verify the signature of a friend object, use the [validateFriendSignature](https://help.sap.com/docs/link-disclaimer?site=http%3A%2F%2Fwikifiles.gigya.com%2FSDKs%2FJava%2Fdoc%2Fcom%2Fgigya%2Fsocialize%2FSigUtils.html%23validateFriendSignature%28java.lang.String%2C%2520java.lang.String%2C%2520java.lang.String%2C%2520java.lang.String%2C%2520java.lang.String%29) method.

## Sending Requests over HTTPS

To send requests to the SAP Customer Data Cloud service using SSL, set the request to use HTTPS:

When creating a **GSRequest** object, set the useHTTPS Boolean parameter to be true.

```
boolean useHTTPS = true; // send the request over HTTPS
GSRequest request = new GSRequest(apiKey, secretKey, method, useHTTPS);
```