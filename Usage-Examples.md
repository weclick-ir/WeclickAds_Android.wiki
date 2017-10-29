<div dir="rtl">

<h3>
نحوه ی ایجاد تبلیغ توسط SDK وی کلیک
</h3>

<p> فرآیند کلی ایجاد و نمایش تبلیغ برای همه ی انواع مختلف تبلیغ تقریبا مشابه است. برای ایحاد تبلیغ ابتدا نیاز داریم یک درخواست تبلیغ با استفاده از کلاس
<code>WeclickAdRequest</code>ایجاد کنیم:</p>


<div dir ="ltr">

```java

WeclickAdRequest request=new WeclickAdRequest.Builder()
.setAdFormat(...)
.setAdSize(...)
.build();

```

</div>

پس از ایجاد درخواست با پارامتر های متناسب نیاز به ست کردن درخواست بر روی ویوی تبلیغ است:

* [تبلیغ بنری(Banner)](#banner-ad-view)
* [تبلیغ تعاملی(HTML)](#html-ad-view)
* [تبلیغ دیوار پیشنهادات(Offerwall)](#offerwall-ad)
* [تبلیغ همسان(Native)](#native-ad)



<div dir="ltr">

### Banner Ad View
***


</div>


ابتدا ویو تبلیغ رادر 
<code>
layout
</code>
اضافه کنید:

<div dir ="ltr">

```xml

<ir.weclick.weclickads.WeclickAdView
        android:id="@+id/weclick_ad"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:layout_centerHorizontal="true"
        android:elevation="20dp"
        app:adSize="FULL_BANNER"
        app:detachable="true">
</ir.weclick.weclickads.WeclickAdView>

```

</div>

سپس در بخش کد ویو تبلیغ را پیدا کرده و درخواست را روی آن ست کنید:

<div dir="ltr">

```java
private WeclickAdView adView;

adView= (WeclickAdView) findViewById(R.id.weclick_ad);

WeclickAdRequest request=new WeclickAdRequest.Builder()
                .setAdFormat(WeclickAdFormat.BANNER)
                .setAdSize(WeclickAdSize.FULL_BANNER)
                .setAge(19)
                .setGender(1).build();

```
</div>


* <div dir="ltr"> <code> setAdFormat(WeclickAdFormat adFormat) </code> </div>

  * مشخص کننده نوع تبلیغ درخواستی
  * **اجباری**

* <div dir="ltr"> <code> setAdSize(WeclickAdSize adSize) </code> </div>

  * مشخص کننده سایز تبلیغ درخواستی
  * **اجباری**
  * مقدار های مجاز برای پارامتر `adSize` تبلیغ بنری(و تعاملی):
    * <code>BANNER</code>
    * <code>LARGE_BANNER</code>
    * <code>MEDIUM_RECTANGLE</code>
    * <code>FULL_BANNER</code>
    * <code>LEADERBOARD</code>

* <div dir="ltr"> <code> setAge(int age) </code> </div>

  * مناسب هدفمند سازی تبلیغ نمایشی برای کاربر نهایی
  * **اختیاری**

* <div dir="ltr"> <code> setGender(int g) </code> </div>

  * مناسب هدفمند سازی تبلیغ نمایشی برای کاربر نهایی
  * مقدار `1` برای مرد و مقدار `0` برای زن
  * **اختیاری**


* <div dir="ltr"> <code> build() </code> </div>
  
  * اعمال پارامتر های انتخاب شده و ایجاد درخواست

پس از ایجاد درخواست با فراخوانی متد `setRequest` تبلیلغ از سرور دریافت و نمایش داده می‌شود.

<div dir="ltr">
<code>
adView.setRequest(request);
</code>
</div>

<div dir="ltr">

### HTML Ad View

***



</div>

 فرایند ایجاد تبلیغ از نوع تعاملی کاملا مشابه ایجاد تبلیغ بنری است.تنها مورد انتخاب فرمت تبلیغ `WeclickAdFormat.HTML` است

* [تبلیغ بنری(Banner)](#banner-ad-view)


<div dir="ltr">

### Offerwall Ad

***

</div>

برای نمایش دیوار پیشنهادات پس از ایجاد درخواست متناسب با استفاده از کلاس `Offerwall` برای ایجاد ویو مورد نظر اقدام کنید

<div dir="ltr">


```java

weclickAdRequest request=new WeclickAdRequest.Builder()
                .setAdFormat(WeclickAdFormat.OFFERWALL)
                .setAdSize(WeclickAdSize.OFFERWALL)
                .setCount(5)
                .setAge(19)
                .setGender(0).build();

```

<div dir="rtl">

دیوار پیشنهادات امکان ایجاد ۳ ویو مختلف را برای شما فراهم کرده:

* نمایش دیالوگ



</div>

```java
WeclickOfferwall.getInstance(getContext())
        .vertical()
        .showDialog(getContext(),request);
```

<div dir="rtl">

* نمایش اکتیویتی

</div>

```java
WeclickOfferwall.getInstance(getContext())
        .vertical()
        .startActivity(request);
```

</div>


* نمایش ویو



</div>

```java
View wOfferwallView = WeclickOfferwall.getInstance(this)
        .vertical()
        .getView(request);
//parent view       
wOfferwallContainer.addView(wOfferwallView);
```

</div>


<div dir="ltr">

### Native Ad

***
</div>

<div dir="rtl">
برای ایجاد تبلیغ همسان کافیست درخواست  این نوع تبلیغ را ایجاد کرده و با استفاده از کلاس `WeclickNative` دیتای خام تبلیغ را در کالبک `OnNativeAdLoadListener` دریافت کنید!
</div>

<div dir="ltr">

```java

 WeclickAdRequest weclickAdRequest=new WeclickAdRequest.Builder()
                .setAdFormat(WeclickAdFormat.NATIVE)
                .setAdSize(WeclickAdSize.NATIVE)
                .setCount(count)
                .build();

WeclickNative.getInstance(this).getNativeAd(weclickAdRequest, new OnNativeAdLoadListener() {
            @Override
            public void loadComplete(ArrayList<WNativeAd> arrayList) {
                Toast.makeText(NativeActivity.this,"Native add loaded size = "+arrayList.size(),Toast.LENGTH_SHORT).show();
                adapter=new SimpleRVAdapter(arrayList);
                rvNative.setLayoutManager(new LinearLayoutManager(NativeActivity.this,LinearLayoutManager.VERTICAL,false));
                rvNative.setAdapter(adapter);
            }
        });

```

</div>

<div dir="rtl">

کالبک OnNativeAdLoadListener شامال متد loadComplete است ک پس ازلود شدن تبلیغ فراخوانی میشود و لیستی از تبلیغ را بصورت دیتای خام در اختیار برنامه نویس قرار می‌دهد!

اطلاعاتی ک برای هر تبلیغ `WNativeAd` در اختیار برنامه نویس قرار می‌گیرد:

* `getTitle()` : تیتر تبلیغ
* `getText()` :  متن توضیحات تبلیغ
* `getActionButtonText()` : متن دکمه  تبلیغ
* `getFileSize()` : حجم فایل دانلودی
  *‌در صورتی ک تبلیغ فایل قابل دانلود باشد 
* `getIconUrl()`: عکس کوچک تبلیغ
* `getLargImageUrl()` : عکس بزگ تبلیغ
  * این پارامتر ممکن است مقدار `null` برگرداند
* `getCallback()` : `OnClickListener` هر تبلیغ ک تعیین می‌کند پس از کلیک بر روی تبلیغ چ اتفاقی رخ دهد!

</div>

</div>