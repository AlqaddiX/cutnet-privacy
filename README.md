# سياسة الخصوصية — بوابة النت

**آخر تحديث:** 28 نوفمبر 2026

«بوابة النت» (`com.alqaddi.netgate`) تطبيق أندرويد يتيح لك اختيار التطبيقات التي يُسمح لها باستخدام الإنترنت على هاتفك.

## الخلاصة

التطبيق **لا يجمع أي بيانات شخصية، ولا يرسل أي معلومات إلى أي خادم أو جهة خارجية**. كل شيء يعمل محلياً على هاتفك.

## كيف يستخدم التطبيق ميزة VPN

- يستخدم التطبيق واجهة `VpnService` في أندرويد لإنشاء اتصال VPN **محلي** على الجهاز فقط.
- حركة التطبيقات المحجوبة تُوجَّه إلى هذا الاتصال المحلي ولا تُرسَل إلى أي مكان، فينقطع عنها الإنترنت.
- التطبيقات المسموح لها تُستثنى من الـ VPN وتستخدم شبكتك مباشرة.
- **لا يقرأ التطبيق محتوى حركة الإنترنت ولا يسجّلها ولا يعدّلها**، ولا يتصل بأي خادم VPN خارجي.

## الصلاحيات ولماذا نحتاجها

| الصلاحية | الغرض |
|---|---|
| إنشاء اتصال VPN | حجب الإنترنت عن التطبيقات التي تختارها، محلياً فقط |
| عرض التطبيقات المثبّتة | لتختار من القائمة التطبيقات المسموح لها بالإنترنت |
| الوصول إلى بيانات الاستخدام (اختياري) | لمعرفة التطبيق المفتوح على الشاشة في «التركيز التلقائي»، وترتيب التطبيقات حسب الاستخدام، وعرض استهلاك البيانات لكل تطبيق |
| الإشعارات | إشعار دائم يوضح أن الحجب يعمل، مع زر لإيقافه |
| التشغيل عند بدء الهاتف | إعادة الحجب تلقائياً بعد إعادة التشغيل إذا كان مفعّلاً |

كل المعلومات الناتجة عن هذه الصلاحيات (قائمة التطبيقات، التطبيق المفتوح، استهلاك البيانات) تُعرض لك داخل التطبيق فقط ولا تغادر جهازك.

## البيانات المحفوظة

يحفظ التطبيق إعداداتك على جهازك فقط: التطبيقات المسموحة والمثبّتة، والأوضاع، والمظهر، وخيارات الحجب. تُحذف هذه البيانات عند حذف التطبيق.

## المشاركة مع أطراف أخرى

لا يشارك التطبيق أي بيانات مع أي طرف. لا يحتوي على إعلانات ولا أدوات تحليلات أو تتبّع.

## الأطفال

التطبيق لا يجمع بيانات من أي مستخدم، بمن فيهم الأطفال.

## التغييرات

إذا تغيّرت هذه السياسة سننشر النسخة الجديدة في هذه الصفحة مع تاريخ التحديث.

## التواصل

للاستفسارات: [mohammedalqaddi3@gmail.com](mailto:mohammedalqaddi3@gmail.com)

---

# Privacy Policy — Net Gate

**Last updated:** November 28, 2026

Net Gate (`com.alqaddi.netgate`) is an Android app that lets you choose which apps may use the internet on your phone.

## Summary

The app **does not collect any personal data and does not send any information to any server or third party**. Everything runs locally on your device.

## How the app uses VPN

- The app uses Android's `VpnService` API to create a **local, on-device** VPN interface.
- Traffic from blocked apps is routed into this local interface and goes nowhere, which cuts their internet access.
- Allowed apps are excluded from the VPN and use your network directly.
- The app **does not read, log or modify network traffic**, and does not connect to any remote VPN server.

## Permissions

| Permission | Purpose |
|---|---|
| VPN service | Block internet access for apps you choose, locally only |
| Query installed apps | Show the list of apps so you can pick which ones may go online |
| Usage access (optional) | Detect the app on screen for Auto Focus, sort apps by usage, and show per-app data usage |
| Notifications | Ongoing notification that blocking is active, with a stop button |
| Run at startup | Restore blocking after a reboot if it was on |

Information obtained through these permissions (app list, foreground app, data usage) is only shown to you inside the app and never leaves your device.

## Stored data

The app stores your settings on your device only: allowed and pinned apps, profiles, theme and blocking options. This data is deleted when you uninstall the app.

## Sharing

The app shares no data with anyone. It contains no ads, analytics or tracking SDKs.

## Children

The app collects no data from any user, including children.

## Changes

If this policy changes, the new version will be posted on this page with an updated date.

## Contact

Questions: [mohammedalqaddi3@gmail.com](mailto:mohammedalqaddi3@gmail.com)
