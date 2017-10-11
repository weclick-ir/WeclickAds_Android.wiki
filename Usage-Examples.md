<div dir="rtl">

<h3>
نحوه ی ایجاد تبلیغ توسط SDK تپلیدر
</h3>

<p> فرآیند کلی ایجاد و نمایش تبلیغ برای همه ی انواع مختلف تبلیغ تقریبا مشابه است. برای ایحاد تبلیغ ابتدا نیاز داریم یک درخواست تبلیغ با استفاده از کلاس
</p>

<code>
WeclickAdRequest
</code>

<p>
ایجاد کنیم.
</p>


<div dir ="ltr">

```java

WeclickAdRequest request=new WeclickAdRequest.Builder()
.setAdFormat(...)
.setAdSize(...)
.build();

```

</div>
</div>