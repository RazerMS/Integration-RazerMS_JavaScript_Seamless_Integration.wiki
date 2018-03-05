Seamless Integration
=======================================

This page will include latest seamless version released by MOLPay Technical.

Important
--------------------
``
Please do not generate your vcode in JS as this will disclose the merchant verify key.
``

Getting started
---------------

**Register your domain by email to our support : support@molpay.com**

Include below javascript library in your web.

```html
 <!-- jQuery (necessary for MOLPay Seamless JavaScript plugins) -->
 <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
 <script src="https://www.onlinepayment.com.my/MOLPay/API/seamless/latest/js/MOLPay_seamless.deco.js"></script>
```

**Update: 21/01/2018** - Notes for sandbox account: please use sandbox url (https://sandbox.molpay.com)

```html
 <!-- jQuery (necessary for MOLPay Seamless JavaScript plugins) -->
 <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
 <script src="https://sandbox.molpay.com/MOLPay/API/seamless/latest/js/MOLPay_seamless.deco.js"></script>
```

Example 1
---------
![alt text](https://raw.githubusercontent.com/MOLPay/Maybank2u-Seamless-Integration/master/pay_via_m2u.png "Example Button")
```html
<!-- Button trigger MOLPay Seamless -->
<button type="button" id="myPay" class="btn btn-primary btn-lg" data-toggle="molpayseamless" data-mpsmerchantid="molpaymerchant" data-mpschannel="maybank2u" data-mpsamount="1.20" data-mpsorderid="TEST1139669863" data-mpsbill_name="MOLPay Technical" >Pay by Maybank2u</button>
```
Example 2
---------
![Seamless Demo Picture](http://www.molpay.com/seamless-demo-v3.6/images/seamless-demo-v3.6.png)

View our [demo](http://www.molpay.com/seamless-demo-latest/index.html) or [download](https://github.com/MOLPay/Seamless_Integration/raw/seamless3.16/seamless-demo-v3.16(latest).zip).

**Update: 21/01/2018** - Sandbox [demo](https://www.molpay.com/seamless-sb-demo-v3.16/index.html) or [download](https://github.com/MOLPay/Seamless_Integration/raw/seamless3.16/seamless-demo-v3.16(latest).zip)

Example 3 (Payment Timer Enable)
--------------------------------
![Seamless Demo Picture](http://www.molpay.com/seamless-demo-v3.6/images/seamless-demo-v3.6-withtimer.png)

View our [demo](http://www.molpay.com/seamless-demo-latest/index2.html) or [download](https://github.com/MOLPay/Seamless_Integration/raw/seamless3.16/seamless-demo-v3.16(latest).zip).

**Update: 21/01/2018** - Sandbox [demo](https://www.molpay.com/seamless-sb-demo-v3.16/index2.html) or [download](https://github.com/MOLPay/Seamless_Integration/raw/seamless3.16/seamless-demo-v3.16(latest).zip)

Usage
-----

The MOLPay seamless plugin process your button, via data attributes or JavaScript.

<h3>Via data attributes</h3>

Activate a MOLPay seamless without writing JavaScript. Set <code>data-toggle="molpayseamless"</code> on a controller element, like a button, along with a <code>data-mpsamount="1.01"</code> to set value.

```html
<button type="button" data-toggle="molpayseamless">Pay by Maybank2u</button> 
```

<h3>Via JavaScript</h3>

Call a MOLPay seamless with id <code>myPay</code> with a single line of JavaScript:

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

See: [Options Seamless v3.16](https://github.com/MOLPay/Seamless_Integration/wiki/MOLPay-Seamless-Integration-v3.16-(non-PCI)#options)

<h3>Channel List</h3>

See: [Channel List Seamless v3.16](https://github.com/MOLPay/Seamless_Integration/wiki/MOLPay-Seamless-Integration-v3.16-(non-PCI)#appendix-c-channel-details-mpschannel)

Support
-------
Merchant Technical Support / Customer Care : support@molpay.com <br>
Sales/Reseller Enquiry : sales@molpay.com <br>
Marketing Campaign : marketing@molpay.com <br>
Channel/Partner Enquiry : channel@molpay.com <br>
Media Contact : media@molpay.com <br>
R&D and Tech-related Suggestion : technical@molpay.com <br>
Abuse Reporting : abuse@molpay.com