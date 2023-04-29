bugs 1: checkout.css not connecting due to typo in checkout.html {% load extra_css %} -> {% load extracss %}
bug 2 stripe js
 needs to be loaded before other js in base.html https://stackoverflow.com/questions/43172843/uncaught-referenceerror-stripe-is-not-defined-stripe-error
bug 3 profiles/profile filepath incorrect
Fix bug 4 Checkout models regarding profiles
bug 5 issue #50 Forgot to import Lower function in views so items were not showing in Category search just in All Items search

imported and called User instead of UserProfile.
USers orders can now been seen