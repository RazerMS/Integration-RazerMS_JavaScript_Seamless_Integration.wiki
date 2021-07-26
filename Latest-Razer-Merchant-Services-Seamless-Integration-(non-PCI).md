Seamless Integration
=======================================

This page will include latest seamless version released by Razer Merchant Services Technical.

Important
--------------------
``
Please do not generate your vcode in JS as this will disclose the merchant verify key.
``

Getting started
---------------

**Register your domain by email to our support : support-sa@razer.com**

Include below javascript library in your web.

```html
 <!-- jQuery (necessary for Razer Merchant Services Seamless JavaScript plugins) -->
 <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
 <script src="https://www.onlinepayment.com.my/MOLPay/API/seamless/latest/js/MOLPay_seamless.deco.js"></script>
```

**Update: 21/01/2018** - Notes for sandbox account: please use sandbox url (https://sandbox.merchant.razer.com)

```html
 <!-- jQuery (necessary for Razer Merchant Services Seamless JavaScript plugins) -->
 <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
 <script src="https://sandbox.merchant.razer.com/MOLPay/API/seamless/latest/js/MOLPay_seamless.deco.js"></script>
```

Example 1
---------
![alt text](https://raw.githubusercontent.com/MOLPay/Maybank2u-Seamless-Integration/master/pay_via_m2u.png "Example Button")
```html
<!-- Button trigger Razer Merchant Services Seamless -->
<button type="button" id="myPay" class="btn btn-primary btn-lg" data-toggle="molpayseamless" data-mpsmerchantid="molpaymerchant" data-mpschannel="maybank2u" data-mpsamount="1.20" data-mpsorderid="TEST1139669863" data-mpsbill_name="MOLPay Technical" >Pay by Maybank2u</button>
```
Example 2
---------
New input UI for card payment is available from `latest` version or version `3.28` and above.  

![image](https://user-images.githubusercontent.com/19460508/123080427-7b3c8200-d44f-11eb-9d99-3cbfe34d828d.png)

View our [demo(production)](https://www.molpay.com/seamless-demo-latest/index.html), [demo(sandbox)](https://molpay.com/seamless-sb/v3.16/index.html) or [download](https://github.com/MOLPay/Seamless_Integration/raw/seamless3.17/seamless-demo-v3.17(latest).zip).

Example 3 (Payment Timer Enable)
--------------------------------
New input UI for card payment is available from `latest` version or version `3.28` and above.  

![image](https://user-images.githubusercontent.com/19460508/123081360-73311200-d450-11eb-896e-730e4ec5e6ce.png)

View our [demo(production)](https://www.molpay.com/seamless-demo-latest/index2.html), [demo(sandbox)](https://molpay.com/seamless-sb/v3.16/index.html) or [download](https://github.com/MOLPay/Seamless_Integration/raw/seamless3.17/seamless-demo-v3.17(latest).zip).

Usage
-----

The Razer Merchant Services seamless plugin process your button, via data attributes or JavaScript.

<h3>Via data attributes</h3>

Activate a Razer Merchant Services seamless without writing JavaScript. Set <code>data-toggle="molpayseamless"</code> on a controller element, like a button, along with a <code>data-mpsamount="1.01"</code> to set value.

```html
<button type="button" data-toggle="molpayseamless">Pay by Maybank2u</button> 
```

<h3>Via JavaScript</h3>

Call a Razer Merchant Services seamless with id <code>myPay</code> with a single line of JavaScript:

```javascript
$( document ).ready(function() {
     var options = { 
                    mpsmerchantid:"molpaymerchant",
                    mpschannel:"maybank2u", 
                    mpsamount:"1.20", 
                    mpsorderid:"TEST728638391", 
                    mpsbill_name:"MOLPay Technical", 
                    ...
                   }; 
                    
     $('#myPay').MOLPaySeamless(options)
});
                        
```

<h3>Options</h3>

See: [Options Seamless v3.29](https://github.com/MOLPay/Seamless_Integration/wiki/Razer-Merchant-Services-Seamless-Integration-v3.29-(non-PCI)#options)

<h3>Channel List</h3>

See: [Channel List Seamless v3.29](https://github.com/MOLPay/Seamless_Integration/wiki/Razer-Merchant-Services-Seamless-Integration-v3.29-(non-PCI)#appendix-c-channel-details-mpschannel)

Support
-------
Merchant Technical Support / Customer Care : support-sa@razer.com <br>
Sales/Reseller Enquiry : sales-sa@razer.com <br>
Marketing Campaign : marketing-sa@razer.com <br>
Channel/Partner Enquiry : channel-sa@razer.com <br>
Media Contact : media-sa@razer.com <br>
R&D and Tech-related Suggestion : technical-sa@razer.com <br>
Abuse Reporting : abuse-sa@razer.com