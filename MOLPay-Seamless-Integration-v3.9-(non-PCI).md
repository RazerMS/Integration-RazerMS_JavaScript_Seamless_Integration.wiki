Seamless Integration
=======================================

Latest update: 2016/08/23

- Add new Payment Channel: 
   - Paysbuy SCBPN
   - Paysbuy KTBPN
   - Paysbuy BBLPN
   - Paysbuy BAYPN
   - Paysbuy CASH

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
 <script src="https://www.onlinepayment.com.my/MOLPay/API/seamless/3.9/js/MOLPay_seamless.deco.js"></script>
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

View our [demo](http://www.molpay.com/seamless-demo-v3.9/index.html) or [download](http://www.molpay.com/seamless-demo-v3.9/download/seamless-demo-v3.9.zip).

Example 3 (Payment Timer Enable)
--------------------------------
![Seamless Demo Picture](http://www.molpay.com/seamless-demo-v3.6/images/seamless-demo-v3.6-withtimer.png)

View our [demo](http://www.molpay.com/seamless-demo-v3.9/index2.html) or [download](http://www.molpay.com/seamless-demo-v3.9/download/seamless-demo-v3.9.zip).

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

Options can be passed via data attributes or JavaScript. For data attributes, append the option name to <code>data-</code>, as in <code>data-mpsamount=""</code>.

| Name | Data Type (size) | M/O | Description |
| ------------- |:-------------:|:-------------:|-------------| 
| mpsmerchantid |	an{1..32} |	*M*	| Merchant login username provided by MOLPay. |
| mpschannel |	an{3..32} |	*M* | Refer to **Appendix C** for more channel code. |
| mpsamount |	ns{10,2} |	*M* |	The transaction amount in one bill. **Min accepted amount : 1.01** |
| mpsorderid |	an{1..32} |	*M* |	Bill / Invoice no. provided by merchant. |
| mpsbill_name |	a{1..128} |	*M* |	Buyer name. |
| mpsbill_email |	ans{1..128} |	*M* |	Buyer email. |
| mpsbill_mobile |	n{1..128} |	*M* |	Buyer mobile contact number. |
| mpsbill_desc |	an{1..200} |	*M* |	Bill / Description provided by merchant / buyer. |
| mpscountry |	a{2} |	*O* |	Buyer country. |
| mpsvcode |	an{32} |	*C* | This is the data integrity protection hash string provided by merchant. |
| mpscurrency |	a{3} |	*O* | Payment currency, E.g. MYR, SGD, USD & etc. |
| mpslangcode |	a{2} |	*O* |	Default language, E.g. 'en' for default |
| mpsreturnurl |	ans{1..200} |	*O* |	Obsoleted. Used for multiple return URL. All URLs must be registered beforehand with MOLPay. |
| mpstimer | n | *O* | Duration of payment. Value in minutes. Set 0 to disable this feature |
| mpstimerbox | ans | *C* | Element id or class name to show the timer. Mandatory when timer is enable. E.g. #timercounter, .timercounter |
| mpscancelurl | ans{1..200} | *C* | URL to redirect when the payment is time out. Mandatory when timer is enable. All payment request parameter will be return. Merchant is advice to implement requery at this page. |
| mpstokenstatus | n[0/1] | *O* | To tokenized the transaction. |
| mpstcctype | a{4} | *O* | Available value is SALS = Capture Transaction (Default), AUTH = Authorize Transaction |
| mpsextra |	a{8..65535} |	*O* | Format: <br/>NumOfMer#merA : amtA &#124; merB : amtB &#124; merC : amtC (without space) E.g:3#samsung:30.10&#124;doorstep:120.00&#124;senQ:15.99 |


Appendix A: Data Type Details
--------------------------------
| No | Code | Description |
| ----|------|---- |
| 1. | a | Letters, A-Za-z |
| 2. | n | Numbers, 0-9 |
| 3. | s | Symbols, .:|?*,!&_- |
| 4. | {x} | Fixed length x |
| 5. | {y..x} | Length range: y – x |
| 6. | {y,x} | Number range: 0-9. 0-9 |

Appendix B: M/O Details
--------------------------------
| No | Code | Description |
| ----|------|---- |
| 1. | M | Mandatory field. |
| 2. | O | Optional field, value can be empty. |
| 3. | C | Conditional |

Appendix C: Channel details (mpschannel)
--------------------------------
| No | Code | Description| Type |
| ----|------|-----|-------- |
| 1. | affinonline | Affin Bank(Affin Online) | Online Banking |
| 2. | amb  | Am Bank (Am Online) | Online Banking |
| 3. | bankislam | Bank Islam | Online Banking |
| 4. | cimbclicks | CIMB Bank(CIMB Clicks) | Online Banking |
| 5. | hlb  | Hong Leong Bank(HLB Connect) | Online Banking |
| 6. | maybank2u | Maybank(Maybank2u) | Online Banking |
| 7. | pbb  | PublicBank (PBB Online) | Online Banking |
| 8. | rhb  | RHB Bank(RHB Now) | Online Banking |
| 9. | fpx  | MyClear FPX (Maybank2u, CIMB Clicks, HLB Connect, RHB Now, PBB Online, Bank Islam | Online Banking |
| 10. | fpx_amb  | FPX Am Bank (Am Online) | Online Banking |
| 11. | fpx_bimb | FPX Bank Islam | Online Banking |
| 12. | fpx_cimbclicks | FPX CIMB Bank(CIMB Clicks) | Online Banking |
| 13. | fpx_hlb  | FPX Hong Leong Bank(HLB Connect) | Online Banking |
| 14. | fpx_mb2u | FPX Maybank(Maybank2u) | Online Banking |
| 15. | fpx_pbb  | FPX PublicBank (PBB Online) | Online Banking |
| 16. | fpx_rhb  | FPX RHB Bank(RHB Now) | Online Banking |
| 17. | molwallet | MOLWallet | Wallet |
| 18. | cash-711 | 7-Eleven(MOLPay Cash) | Physical Payment |
| 19. | credit | Credit Card/ Debit Card | Credit Card |
| 20. | ATMVA | ATM Transfer via Permata Bank | Physical Payment |
| 21. | dragonpay | Dragonpay | Indirect Internet Banking and Physical Payment |
| 22. | paysbuy | PaysBuy | Indirect Internet Banking and Physical Payment |
| 23. | Point-BCard | Bcard points | Wallet (BCard Loyalty Redemption) |
| 24. | credit3 | Credit Card/ Debit Card | Multi Currency Credit Card |
| 25. | NGANLUONG | NGANLUONG | Indirect Internet Banking and Physical Payment |
| 26. | crossborder | Credit Card/ Debit Card | Multi Currency Credit Card |
| 27. | paypal | PayPal | Credit Card |
| 28. | enetsD | eNETS | Online Banking |
| 29. | UPOP | China Union pay | Indirect Internet Banking and Physical Payment |
| 30. | alipay | Alipay.com  | Third-party Online Payment Platform |
| 31. | polipayment| POLi Payment | Indirect Internet Banking |
| 32. | cash-epay| e-pay| Physical Payment |
| 33. | WEBCASH | WEBCASH | WEBCASH |
| 34. | PEXPLUS| PEx+| Direct Internet Banking |
| 35. | jompay| JOMPay| Indirect Internet Banking |
| 36. | Cash-Esapay| Cash Esapay| Physical Payment |
| 37. | TH_PB_SCBPN| Paysbuy SCBPN | Direct Internet Banking |
| 38. | TH_PB_KTBPN| Paysbuy KTBPN | Direct Internet Banking |
| 39. | TH_PB_BBLPN| Paysbuy BBLPN | Direct Internet Banking |
| 40. | TH_PB_BAYPN| Paysbuy BAYPN | Direct Internet Banking |
| 41. | TH_PB_CASH| Paysbuy CASH | Physical Payment |

Data attributes for individual MOLPay seamless
----------------------------------------------
Options for individual MOLPay seamless can alternatively be specified through the use of data attributes, as explained above.

Return Parameters
-----------------
- All return parameters are same as described in MOLPay API for merchant. 
- Merchant can use the same return URL script for this seamless integration.
- Once payment done, existing page will be replaced by the merchant return URL.

Support
-------
Merchant Technical Support / Customer Care : support@molpay.com <br>
Sales/Reseller Enquiry : sales@molpay.com <br>
Marketing Campaign : marketing@molpay.com <br>
Channel/Partner Enquiry : channel@molpay.com <br>
Media Contact : media@molpay.com <br>
R&D and Tech-related Suggestion : technical@molpay.com <br>
Abuse Reporting : abuse@molpay.com