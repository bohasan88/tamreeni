# تمريني

## النسخ التلقائي / Automatic backup

أول سكربت في `index.html` (`data-app="tamreeni"`) يحفظ بيانات التطبيق مشفّرة في gist سري بحساب صاحبها ويرجعها على جهاز جديد. لا تشيله مع أي تحديث.
Keep it in every update: the inline script with `data-app="tamreeni" data-key="liftlog.v1"` must stay before the app's own script in `index.html`. Settings show its state in `<div data-autobk></div>`. The same code is used by su3rati, tamreeni and mushaf-alhifz.
