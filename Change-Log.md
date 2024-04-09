## Version 3.2.6 - 10 Jul 2022

* Bug fixes

## Version 3.2.4 - 16 Apr 2020

* Update - The validateUserSignature method now includes an overload that accepts expiration: number.

## Version 3.2.3 - 1 Jan 2020

* Updated to support new Auth library.
* Released new [Authentication Library v1.0.0](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4161958a70b21014bbc5a10ce4041860.html)

## Version 3.2.2 - 24 Jan 2019

* Bug fix: Fixed HTTP errors which caused connections to remain open.
* Added “getDynamicSessionSignatureUserSigned” function to SigUtils.class to enable generation of [Dynamic Session Expiration](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/416ffb2e70b21014bbc5a10ce4041860.html) cookies using an application key and secret pair, instead of the partner secret.

## Version 3.2.1 - 22 Mar 2016

* Fixed bug related to resending requests

## Version 3.2.0 - 01 Nov 2015

* NULL values are now allowed in GSObject, GSArray and GSRequest parameters.

## Version 3.1.3 - 08 Jun 2015

* Minor bug fixes

## Version 3.1.2 - 28 Apr 2015

* Fixed bug regarding URL encoding

## Version 3.1.1 - 25 Nov 2014

* Minor bug fixes

## Version 2.15.5 - 10 Nov 2013

* Minor bug fixes

## Version 2.15.4 - 09 Sep 2013

* _userKey_ - A new optional parameter in [GSRequest](https://help.sap.com/docs/link-disclaimer?site=http%3A%2F%2Fwikifiles.gigya.com%2FSDKs%2FJava%2Fdoc%2Fcom%2Fgigya%2Fsocialize%2FGSRequest.html) constructor. A key of an admin user with extra permissions.
* Bug fixes.

## Version 2.15.3 - 22 Apr 2013

* [GSRequest.setProxy](https://help.sap.com/docs/link-disclaimer?site=http%3A%2F%2Fwikifiles.gigya.com%2FSDKs%2FJava%2Fdoc%2Fcom%2Fgigya%2Fsocialize%2FGSRequest.html%23setProxy%28java.net.Proxy%29) - a new method for setting a proxy.
* [GSRequest.getLogger](https://help.sap.com/docs/link-disclaimer?site=http%3A%2F%2Fwikifiles.gigya.com%2FSDKs%2FJava%2Fdoc%2Fcom%2Fgigya%2Fsocialize%2FGSRequest.html%23getLogger%28%29) - a new method for retrieving the logger object.
* [GSResponse.hasData](https://help.sap.com/docs/link-disclaimer?site=http%3A%2F%2Fwikifiles.gigya.com%2FSDKs%2FJava%2Fdoc%2Fcom%2Fgigya%2Fsocialize%2FGSResponse.html%23hasData%28%29) - a new method for checking whether this response includes data.

## Version 2.15.2 - 06 Nov 2012

[GSRequest.setAPIDomain](https://help.sap.com/docs/link-disclaimer?site=http%3A%2F%2Fwikifiles.gigya.com%2FSDKs%2FJava%2Fdoc%2Fcom%2Fgigya%2Fsocialize%2FGSRequest.html%23setAPIDomain%28java.lang.String%29) - new method that provides the option to specify a data center to be used for making API calls. For example: "eu1.gigya.com" for Europe data center.

## Version 2.15.1 - 28 Aug 2012

* Resolved a runtime error, when calling socialize.exportUsers(deprecated) using the SDK. Bug fix for handling non GZIP compressed input streams.
* [GSRequest](https://help.sap.com/docs/link-disclaimer?site=http%3A%2F%2Fwikifiles.gigya.com%2FSDKs%2FJava%2Fdoc%2Fcom%2Fgigya%2Fsocialize%2FGSRequest.html)'s setMethod is removed, since it doesn't make sense to change the method after initialization.

## Version 2.15 - 17 Apr 2012

* [SigUtils.getDynamicSessionSignature](https://help.sap.com/docs/link-disclaimer?site=http%3A%2F%2Fwikifiles.gigya.com%2FSDKs%2FJava%2Fdoc%2Fcom%2Fgigya%2Fsocialize%2FSigUtils.html) - a new method for implementing dynamic control over login session expiration. Learn more in the [Control Session Expiration](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/416ffb2e70b21014bbc5a10ce4041860.html) guide.
* [GSRequest.send](https://help.sap.com/docs/link-disclaimer?site=http%3A%2F%2Fwikifiles.gigya.com%2FSDKs%2FJava%2Fdoc%2Fcom%2Fgigya%2Fsocialize%2FGSRequest.html%23send%28int%29)(int timeoutMS) - a new method (overriding [GSRequest.send](https://help.sap.com/docs/link-disclaimer?site=http%3A%2F%2Fwikifiles.gigya.com%2FSDKs%2FJava%2Fdoc%2Fcom%2Fgigya%2Fsocialize%2FGSRequest.html%23send%28com.gigya.socialize.GSResponseListener%29)()) that receives a timeout parameter. This parameter gives the option to set a response timeout.
* [GSRequest.send](https://help.sap.com/docs/link-disclaimer?site=http%3A%2F%2Fwikifiles.gigya.com%2FSDKs%2FJava%2Fdoc%2Fcom%2Fgigya%2Fsocialize%2FGSRequest.html%23send%28com.gigya.socialize.GSResponseListener%29)([GSResponseListener](https://help.sap.com/docs/link-disclaimer?site=http%3A%2F%2Fwikifiles.gigya.com%2FSDKs%2FJava%2Fdoc%2Fcom%2Fgigya%2Fsocialize%2FGSResponseListener.html) listener), [GSRequest.send](https://help.sap.com/docs/link-disclaimer?site=http%3A%2F%2Fwikifiles.gigya.com%2FSDKs%2FJava%2Fdoc%2Fcom%2Fgigya%2Fsocialize%2FGSRequest.html%23send%28com.gigya.socialize.GSResponseListener%29)([GSResponseListener](https://help.sap.com/docs/link-disclaimer?site=http%3A%2F%2Fwikifiles.gigya.com%2FSDKs%2FJava%2Fdoc%2Fcom%2Fgigya%2Fsocialize%2FGSResponseListener.html) listener, java.lang.Object context) - new methods (overriding GSRequest.send()) for sending a request asynchronously.

## Version 2.14.1 - 17 Oct 2011

Enabled GZIP compression.

## Version 2.13.4.1 - 28 Aug 2011

* Fixed Facebook Single Sign-on permission bug.
* Improved nonce generator to handle rare case of subsequent calls generating same nonce.

## Version 2.13.4 - 9 Aug 2011
>Note: