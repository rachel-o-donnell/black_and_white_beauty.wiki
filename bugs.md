bugs 1: checkout.css not connecting due to typo in checkout.html {% load extra_css %} -> {% load extracss %}
bug 2 stripe js
 needs to be loaded before other js in base.html https://stackoverflow.com/questions/43172843/uncaught-referenceerror-stripe-is-not-defined-stripe-error
bug 3 profiles/profile filepath incorrect
Fix bug 4 Checkout models regarding profiles
bug 5 issue #50 Forgot to import Lower function in views so items were not showing in Category search just in All Items search

imported and called User instead of UserProfile.
USers orders can now been seen

Resolve issue https://github.com/rachel-o-donnell/black_and_white_beauty/issues/56 Commission not showing in admin
Imported Commissions model and registered new class

Resolve #58: Bug - NoReverseMatch 'commissions' Changed name and url path of from all_commissions -> commissions
Found when trying to link up commissions_detail.html

#64 bug: image file name not showing in forms - missing javascript in contact form