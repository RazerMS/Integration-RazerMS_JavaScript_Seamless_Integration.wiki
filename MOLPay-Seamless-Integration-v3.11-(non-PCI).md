Seamless Integration
=======================================

Latest update: 2016/11/10 

- Add new Payment Channel (VTC-Pay channels): 
   - vtcpay-ewallet
   - vtcpay-bank
   - vtcpay-credit
   - vtcpay-ewalletbank
   - vtcpay-ewalletcredit
   - vtcpay-bankcredit
   - vtcpay-vietcombank
   - vtcpay-techcombank
   - vtcpay-mb
   - vtcpay-vietinbank
   - vtcpay-agribank
   - vtcpay-dongabank
   - vtcpay-oceanbank
   - vtcpay-bidv
   - vtcpay-shb
   - vtcpay-vib
   - vtcpay-maritimebank
   - vtcpay-eximbank
   - vtcpay-acb
   - vtcpay-hdbank
   - vtcpay-namabank
   - vtcpay-saigonbank
   - vtcpay-sacombank
   - vtcpay-vietabank
   - vtcpay-vpbank
   - vtcpay-tienphongbank
   - vtcpay-seaabank
   - vtcpay-pgbank
   - vtcpay-navibank
   - vtcpay-gpbank
   - vtcpay-bacabank
   - vtcpay-phuongdong
   - vtcpay-abbank
   - vtcpay-lienvietpostbank
   - vtcpay-bvb
   - Cash-SAM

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
 <script src="https://www.onlinepayment.com.my/MOLPay/API/seamless/3.11/js/MOLPay_seamless.deco.js"></script>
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

View our [demo](http://www.molpay.com/seamless-demo-v3.11/index.html) or [download](http://www.molpay.com/seamless-demo-v3.11/download/seamless-demo-v3.11.zip).

Example 3 (Payment Timer Enable)
--------------------------------
![Seamless Demo Picture](http://www.molpay.com/seamless-demo-v3.6/images/seamless-demo-v3.6-withtimer.png)

View our [demo](http://www.molpay.com/seamless-demo-v3.11/index2.html) or [download](http://www.molpay.com/seamless-demo-v3.11/download/seamless-demo-v3.11.zip).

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

| Nama | Data Type (size) | M/O | Description |
| ------------- |:-------------:|:-------------|:-------------|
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
| mpstokenstatus | n[0/1] | *O* | To tokenized the transaction.  |
| mpscash_waittime | n[0..48] | *O* | Hour before cash payment is expired |
| mpstcctype | a{4} | *O* | Available value is SALS = Capture Transaction (Default), AUTH = Authorize Transaction |
| mpsextra |	a{8..65535} |	*O* | Format: <br/>NumOfMer#merA : amtA &#124; merB : amtB &#124; merC : amtC (without space) E.g:3#samsung:30.10&#124;doorstep:120.00&#124;senQ:15.99 |


Appendix A: Data Type Details
--------------------------------
No | Code | Description
----|------|----
| 1. | a | Letters, A-Za-z |
| 2. | n | Numbers, 0-9 |
| 3. | s | Symbols, .:|?*,!&_- |
| 4. | {x} | Fixed length x |
| 5. | {y..x} | Length range: y – x |
| 6. | {y,x} | Number range: 0-9. 0-9 |

Appendix B: M/O Details
--------------------------------
No | Code | Description
----|------|----
| 1. | M | Mandatory field.  |
| 2. | O | Optional field, value can be empty. |
| 3. | C | Conditional |

Appendix C: Channel details (mpschannel)
--------------------------------
No | Code | Description
----|------|----
| 1. | affinonline | Affin Bank(Affin Online) | Online Banking
| 2. | amb  | Am Bank (Am Online) | Online Banking
| 3. | bankislam | Bank Islam | Online Banking
| 4. | cimbclicks | CIMB Bank(CIMB Clicks) | Online Banking
| 5. | hlb  | Hong Leong Bank(HLB Connect) | Online Banking
| 6. | maybank2u | Maybank(Maybank2u) | Online Banking
| 7. | pbb  | PublicBank (PBB Online) | Online Banking
| 8. | rhb  | RHB Bank(RHB Now) | Online Banking
| 9. | fpx  | MyClear FPX B2C (Maybank2u, CIMB Clicks, HLB Connect, RHB Now, PBB Online, Bank Islam.biz, etc.) | Online Banking
| 10. | fpx_amb  | FPX Am Bank (Am Online) | Online Banking
| 11. | fpx_bimb | FPX Bank Islam | Online Banking
| 12. | fpx_cimbclicks | FPX CIMB Bank(CIMB Clicks) | Online Banking
| 13. | fpx_hlb  | FPX Hong Leong Bank(HLB Connect) | Online Banking
| 14. | fpx_mb2u | FPX Maybank(Maybank2u) | Online Banking
| 15. | fpx_pbb  | FPX PublicBank (PBB Online) | Online Banking
| 16. | fpx_rhb  | FPX RHB Bank(RHB Now) | Online Banking
| 17. | FPX_OCBC| FPX OCBC Bank| Online Banking
| 18. | FPX_SCB| FPX Standard Chartered Bank | Online Banking
| 19. | FPX_ABB| FPX Affin Bank Berhad| Online Banking
| 20. | FPX_BKRM| FPX Bank Kerjasama Rakyat Malaysia Berhad| Online Banking
| 21. | FPX_BMMB| FPX Bank Muamalat | Online Banking
| 22. | FPX_KFH| FPX Kuwait Finance House | Online Banking
| 23. | FPX_BSN| FPX Bank Simpanan Nasional | Online Banking
| 24. | FPX_ABMB| FPX Alliance Bank Malaysia Berhad | Online Banking
| 25. | FPX_UOB| FPX United Overseas Bank| Online Banking
| 27. | cash-711 | 7-Eleven(MOLPay Cash) | Physical Payment
| 28. | credit | Credit Card/ Debit Card | Credit Card
| 29. | ATMVA | ATM Transfer via Permata Bank | Physical Payment
| 30. | dragonpay | Dragonpay | Indirect Internet Banking and Physical Payment
| 31. | paysbuy | PaysBuy | Indirect Internet Banking and Physical Payment
| 32. | Point-BCard | Bcard points | Wallet (BCard Loyalty Redemption)
| 33. | credit3 | Credit Card/ Debit Card | Multi Currency Credit Card (obsolete)
| 34. | NGANLUONG | NGANLUONG | Indirect Internet Banking and Physical Payment
| 35. | crossborder | Credit Card/ Debit Card | Multi Currency Credit Card
| 36. | paypal | PayPal | Credit Card
| 37. | enetsD | eNETS | Online Banking
| 38. | UPOP | China Union pay | Indirect Internet Banking and Physical Payment
| 39. | alipay | Alipay.com  | Third-party Online Payment Platform
| 40. | polipayment| POLi Payment | Indirect Internet Banking
