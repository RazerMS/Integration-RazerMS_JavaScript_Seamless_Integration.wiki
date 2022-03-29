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

See: [Options Seamless v3.28](https://github.com/MOLPay/Seamless_Integration/wiki/Razer-Merchant-Services-Seamless-Integration-v3.28-(non-PCI)#options)

<h3>Channel List</h3>

See: [Channel List Seamless v3.28](https://github.com/MOLPay/Seamless_Integration/wiki/Razer-Merchant-Services-Seamless-Integration-v3.28-(non-PCI)#appendix-c-channel-details-mpschannel)

Revision History
----------------
Update 2022/03/29
- Seamless Integration v3.28(non-PCI)

	- Add new Payment Channel: LinePay

Update 2021/12/14
- Seamless Integration v3.28(non-PCI)

	- Add new Payment Channel: AlipayPlus

Update 2021/08/09
- Seamless Integration v3.28(non-PCI)

	- Add new Payment Channel: RPP_DuitNowQR

Update 2021/07/26
- Seamless Integration v3.28(non-PCI)

	- Add new Payment Channel: PayNow

Update 2021/07/01
- Seamless Integration v3.28(non-PCI)

	- Add new Payment Channel: Rely-PW, enetsD_DBS, enetsD_UOB, enetsD_CITIBank, enetsD_OCBC, enetsD_SCB, PN_BT_BPI, PN_BT_UBP, PN_GCASH, PN_COINS, PN_GRABPAY, Crypto_tripleA

Update 2020/10/14
- Seamless Integration v3.26(non-PCI)

	- Add new Payment Channel: Cash-TH
	
Update 2020/04/02
- Seamless Integration v3.23(non-PCI)

	- Add fingerprint
	
Update 2019/11/29
- Seamless Integration v3.21(non-PCI)

	- Add new Payment Channel: ESUN_Cash711, ESUN_CashFamilyMart, ESUN_ATM, ESUN_CashHiLife	
	
Update 2019/10/16
- Seamless Integration v3.21(non-PCI)

	- Add new Payment Channel: RazerPay,GrabPay,Maybank QRPay, Alipay Pre-auth	

Update 2019/01/30
- Seamless Integration v3.20(non-PCI)

	- Add new Payment Channel: KBANK_PayPlus

Update 2018/11/30
- Seamless Integration v3.19(non-PCI)

	- Add new Payment Channel: BigC

Update 2018/07/04
- Seamless Integration v3.18(non-PCI)

	- Add new Payment Channel: BOOST

Update 2018/04/03
- Seamless Integration v3.17(non-PCI)

	- Add new Payment Channel: Artajasa, RHB-MIGS, BAY_IB, creditO
	
Update 2018/01/23
- added sandbox demo URL and example file

Update 2017/06/14
- Seamless Integration v3.16(non-PCI)

	- Add new Payment Channel: FPX_B2B_KFH, FPX_B2B_DEUTSCHE, FPX_B2B_ABMB, FPX_B2B_SCB, FPX_B2B_OCBC, FPX_B2B_BMMB.
	
Update 2017/05/18
- Seamless Integration v3.15(non-PCI)

	- Add new Payment Channel: FPX_HSBC.
	
Update 2017/05/16
- Seamless Integration v3.14(non-PCI)

	- Add new Payment Channel: CIMB-VA.
	
Update 2017/05/10
- Seamless Integration v3.13(non-PCI)

	- Add new Payment Channel: mbbezpay, Maybank EZ Pay, NL_VCB_ATM, NL_VCB_IB, NL_DAB_ATM, NL_DAB_IB, NL_TCB_ATM, NL_TCB_IB, NL_MB_ATM, NL_VIB_ATM, NL_ICB_ATM, NL_EXB_ATM, NL_ACB_ATM, NL_HDB_ATM, NL_MSB_ATM, NL_NVB_ATM, NL_VAB_ATM, NL_VPB_ATM, NL_SCB_ATM, NL_GPB_ATM, NL_AGB_ATM, NL_BIDV_ATM, NL_BIDV_IB, NL_OJB_ATM, NL_PGB_ATM, NL_SHB_ATM, NL_TPB_ATM, NL_NAB_ATM, NL_SGB_ATM.
	
Update 2017/03/06
- Seamless Integration v3.12(non-PCI)

	- Add new Payment Channel: MyClear FPX B2B, FPX_B2B_ABB, FPX_B2B_AMB, FPX_B2B_BIMB, FPX_B2B_CIMB, FPX_B2B_HLB, FPX_B2B_HSBC, FPX_B2B_PBB, FPX_B2B_RHB, FPX_B2B_UOB, FPX_M2E, fpx_bsn, fpx_abmb, fpx_uob, fpx_bsn
	- Implement fix to resolve blank page on social media in-app browser (IAB) when redirect to bank page.
	
Update 2016/11/10
- Seamless Integration v3.11(non-PCI)

	- Add new Payment Channel: VTC-Bank related channel, CASH-SAM

Update 2016/09/21
- Seamless Integration v3.10(non-PCI)

	- Add new Payment Channel: FPX_OCBC, FPX_SCB, FPX_ABB

Update 2016/08/16
- Seamless Integration v3.9(non-PCI)

	- Add new Payment Channel: Paysbuy SCBPN, Paysbuy KTBPN, Paysbuy BBLPN, Paysbuy BAYPN, Paysbuy CASH
	
Update 2016/08/11
- Seamless Integration v3.8(non-PCI)

	- Add new Payment Channel: JOMPay & Cash-Esapay
	
Update 2016/06/17
- Seamless Integration v3.7(non-PCI)

	- Add new Payment Channel: PEx+
	
Update 2016/04/01
- Seamless Integration v3.6(non-PCI)

	- Add new Payment Channel: China Union Pay
	- Add new credit card payment with VisaCheckout

Update 2015/11/25
- Seamless Integration v3.5(non-PCI)

	- Implement Payment Timer.
	- Fix popup issue on iOS 9.*

Update 2015/11/09
- Seamless Integration v3.4(non-PCI)

  - New supporting channel (``enetsD``).

Update 2015/10/29
- Seamless Integration v3.3(non-PCI)

  - New supporting channel (``paypal``).

Update 2015/08/21

- Seamless Integration v3.3(non-PCI)
  
  - Fix popup blocker issue for channel CIMB-Clicks.
  - Changing overlay plugin from loadmask to blockUI.
  - New supporting channel (crossborder).

Update 2015/07/29

- Seamless Integration v3.2(non-PCI)
  
  - New supporting channel (ATMVA, NGANLUONG, dragonpay, and paysbuy, Point-BCard).

Update 2015/06/04

- Seamless Integration v3.1(non-PCI)
  - Fix popup blocker issue.

Update 2014/12/08

- Seamless Integration v3.0(PCI)

  - New supporting channel (credit card) without normal tokenization or 1-click but do support MasterPass.

Update 2014/12/02

- Seamless Integration v3.0(non-PCI)

  - New supporting channel (credit card) without normal tokenization or 1-click but do support MasterPass.

Previous version:
- [Version 3.26](https://github.com/RazerMS/Seamless_Integration/wiki/Razer-Merchant-Services-Seamless-Integration-v3.26-(non-PCI))
- [Version 3.23](https://github.com/RazerMS/Seamless_Integration/wiki/Razer-Merchant-Services-Seamless-Integration-v3.23-(non-PCI))
- [Version 3.21](https://github.com/RazerMS/Seamless_Integration/wiki/Razer-Merchant-Services-Seamless-Integration-v3.21-(non-PCI))
- [Version 3.20](https://github.com/RazerMS/Seamless_Integration/wiki/Razer-Merchant-Services-Seamless-Integration-v3.20-(non-PCI))
- [Version 3.19](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.19-(non-PCI))
- [Version 3.18](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.18-(non-PCI))
- [Version 3.17](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.17-(non-PCI))
- [Version 3.16](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.16-(non-PCI))
- [Version 3.15](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.15-(non-PCI))
- [Version 3.14](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.14-(non-PCI))
- [Version 3.13](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.13-(non-PCI))
- [Version 3.12](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.12-(non-PCI))
- [Version 3.11](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.11-(non-PCI))
- [Version 3.10](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.10-(non-PCI))
- [Version 3.9](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.9-(non-PCI))
- [Version 3.8](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.8-(non-PCI))
- [Version 3.7](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.7-(non-PCI))
- [Version 3.6](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.6-(non-PCI))
- [Version 3.5](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.5-(non-PCI))
- [Version 3.4](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.4-(non-PCI))
- [Version 3.3](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.3-(non-PCI))
- [Version 3.2](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.2-(non-PCI))
- [Version 3.1](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.1%28non-PCI%29)
- [Version 3.0](https://github.com/RazerMS/Seamless_Integration/wiki/RazerMS-Seamless-Integration-v3.0%28non-PCI%29)


Support
-------
Merchant Technical Support / Customer Care : support-sa@razer.com <br>
Sales/Reseller Enquiry : sales-sa@razer.com <br>
Marketing Campaign : marketing-sa@razer.com <br>
Channel/Partner Enquiry : channel-sa@razer.com <br>
Media Contact : media-sa@razer.com <br>
R&D and Tech-related Suggestion : technical-sa@razer.com <br>
Abuse Reporting : abuse-sa@razer.com