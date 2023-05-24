# **Black & White Beauty Testing Results**

![amiresponsive mock-ups of SHOP K-BEAUTY](./documentation/responsiveness/am-i-responsive-new.png)

<br/>

**[Link to the Deployed Site](https://shop-k-beauty-django-joy-zadan.herokuapp.com/)**

---
## TABLE OF CONTENTS

* [Automated Testing and Validation](#automated-testing-and-validation)
    * [HTML Validation](#html-validation)
    * [CSS Validation](#css-validation)
    * [JavaScript Validation](#javascript-validation)
    * [Python Validation](#python-validation)
    * [Lighthouse Report](#lighthouse-report)
        * [Desktop](#desktop)
        * [Mobile](#mobile)
    * [WAVE Web Accessibility Evaluation Tool](#wave-web-accessibility-evaluation-tool)
    * [Django Automated Testing](#django-automated-testing)
        * [Coverage](#coverage)
* [Manual Testing](#manual-testing)
    * [Testing User Stories](#testing-user-stories)
    * [Full Testing](#full-testing)
* [Bugs, Errors & Solutions](#bugs-found-during-testing-and-development-phase)
    * [Solved Bugs](#solved-bugs)
    * [Known Bugs](#known-bugs)
---

## Automated Testing and Validation
### HTML Validation
I used [W3C Markup Validation Service](https://validator.w3.org/) to validate all the HTML files by direct input:
| Page | Result | Validation Details & Screenshots |
| ---- | :-: | -------------------------- |
| 'templates/home/index.html' | 0 error and 0 warning | [Homepage](./documentation/html_validation/homepage-html-validation.png) |
| 'templates/products/products.html' | 0 error and 0 warning | [Products Page - New](./documentation/html_validation/products-page-html-validation-new.png) |
| 'templates/items/add_item.html' | 0 error and 0 warning | [Add a Product Page](./documentation/html_validation/add-product-html-validation-no-error.png) |
| 'templates/products/edit_product.html' | 0 error and 0 warning | [Edit a Product Page](./documentation/html_validation/edit-product-html-validation-no-error.png) |
| 'templates/products/product_detail.html' | 0 error and 0 warning | [Product Detail Page](./documentation/html_validation/product-detail-page-html-validation.png) |
| 'templates/products/brands.html' | 0 error and 0 warning | [Brands Page](./documentation/html_validation/brands-page-html-validation.png) |
| 'templates/products/brand_detail.html' | 0 error and 0 warning | [Brand Detail Page](./documentation/html_validation/brand-detail-page-html-validation.png) |
| 'templates/products/add_brand.html' | 0 error and 0 warning | [Add Brand Page](./documentation/html_validation/add-brand-html-validation-no-error.png) |
| 'templates/products/edit_brand.html' | 0 error and 0 warning | [Edit Brand Page](./documentation/html_validation/edit-brand-html-validation-no-error.png) |
| 'templates/reviews/add_review.html' | 0 error and 0 warning | [Add Review Page](./documentation/html_validation/add-a-review-page-html-validation.png) |
| 'templates/reviews/edit_review.html' | 0 error and 0 warning | [Edit Review Page](./documentation/html_validation/edit-a-review-page-html-validation.png) |
| 'templates/reviews/review_detail.html' | 0 error and 0 warning | [Review Detail Page](./documentation/html_validation/review-detail-page-html-validation.png) |
| 'templates/reviews/reviews.html' | 0 error and 0 warning | [Reviews Page](./documentation/html_validation/reviews-page-html-validation.png) |
| 'templates/bag/bag.html' | 0 error and 0 warning | [Bag Page](./documentation/html_validation/bag-page-html-validation.png) |
| 'templates/checkout/checkout.html' | 0 error and 0 warning | [Checkout Page](./documentation/html_validation/checkout-page-html-validation.png) |
| 'templates/checkout/checkout_success.html' | 0 error and 0 warning | [Checkout Success Page](./documentation/html_validation/checkout-success-page-html-validation.png) |
| 'templates/allauth/account/login.html' | 0 error and 0 warning | [Log In Page](./documentation/html_validation/sign-in-html-validation.png) |
| 'templates/allauth/account/signup.html' | 0 error and 0 warning | [Sign Up Page](./documentation/html_validation/sign-up-html-validation.png) |
| 'templates/profiles/profile.html' | 0 error and 0 warning | [Profile Page](./documentation/html_validation/profile-page-html-validation.png) |
| 'templates/home/privacy_policy.html' | 0 error and 0 warning | [Privacy Policy Page](./documentation/html_validation/privacy-policy-page-html-validation.png) |
| 'templates/home/terms_and_conditions.html' | 0 error and 0 warning | [Terms & Conditions Page](./documentation/html_validation/terms-and-conditions-page-html-validation.png) |
| 'templates/home/return_and_refund_policy.html' | 0 error and 0 warning | [Return & Refund Policy Page](./documentation/html_validation/return-refund-policy-page-html-validation.png) |
| 'templates/home/shipping_policy.html' | 0 error and 0 warning | [Shipping Policy Page](./documentation/html_validation/shipping-policy-page-html-validation.png) |
| 'templates/home/skincare_tips.html' | 0 error and 0 warning | [Skincare Tips Page](./documentation/html_validation/skincare-tips-html-validation-no-error.png) |
| 'templates/wishlist/wishlist.html' | 0 error and 0 warning | [Wishlist Page](./documentation/html_validation/wishlist-html-validation-no-error.png) |
| 404 page | 0 error and 0 warning  | [404 page](./documentation/html_validation/404-page-html-validation.png) |

### CSS Validation
I used [W3C CSS Validation Service](https://jigsaw.w3.org/css-validator/) to validate all CSS files by direct input.
| File | Result | Test Details & Screenshots |
| ---- | :-: | -------------------------- |
| checkout/static/checkout/css/checkout.css | Pass | [checkout.css](./documentation/css_validation/checkout-css.png) |
| profiles/static/profiles/css/profiles.css | Pass | [profile.css](./documentation/css_validation/profile-css.png) |
| reviews/static/reviews/css/reviews.css | Pass | [reviews.css](./documentation/css_validation/reviews-css.png) |
| static/css/base.css | Pass | [base.css](./documentation/css_validation/base-css.png) |

### JavaScript Validation
I used [JSHint](https://jshint.com/) to validate all JavaScript and JQuery files
| Page | Result | Test Details & Screenshots |
| ---- | :-: | -------------------------- |
| bag/templates/bag/includes/scroll_to_top_script.html | 0 errors, <br/>0 warnings | [scrollToTop script](./documentation/javascript_validation/scroll-to-top-script.png) |
| bag/templates/bag/includes/quantity_update_remove_script.html | 0 errors, <br/>0 warnings | [updateQuantity and removeItem and reload script](./documentation/javascript_validation/update-quantity-remove-item-reload-script.png) |
| home/templates/home/includes/show_hide_brands_list_script.html | 0 errors, <br/>0 warnings | [show and hide list of brands on click script](./documentation/javascript_validation/show-hide-brands-list-script.png) |
| home/templates/home/includes/pass_data_from_backend_to_js_script.html | 0 errors, <br/>0 warnings| [safely passing data from backend to JavaScript script](./documentation/javascript_validation/safely-passing-data-from-backend-to-javascript-script.png) |
| home/templates/home/includes/pass_data_from_backend_to_js_script.html | 0 errors, <br/>0 warnings | [JQuery for the sort selector box](./documentation/javascript_validation/jquery-for-sort-selector-box-script.png) |
| products/templates/products/includes/quantity_input_script.html | 0 errors, <br/>7 warnings | [Quantity Input Script](./documentation/javascript_validation/quantity-input-script.png) |
| profiles/static/profiles/js/countryfield.js | 0 errors, <br/>0 warnings | [countryfield script](./documentation/javascript_validation/countryfield-script.png) |
| products/templates/products/includes/new_image_widget_script.html | 0 errors, <br/>0 warnings | [new image widget script](./documentation/javascript_validation/new-image-widget-script.png) |

### Python Validation
At the project inception, I installed [PyCodeStyle](https://pycodestyle.pycqa.org/en/latest/intro.html#configuration) in my IDE and throughout the development, I was using it to test and fix the errors as they appear. I also used [Code Institute's Python Linter](https://pep8ci.herokuapp.com/) to lint my Python code.
| File | Result | Validation Details & Screenshots |
| :-- | :-: | -------------------------- |
| custom_storages.py | All clear, no errors found | [custom_storages.py](./documentation/python_validation/custom_storages.png)|
| **SHOP_KBEAUTY** |  |  |
| shop_kbeauty/settings.py | All clear, no errors found | [settings.py validation](./documentation/python_validation/shop-kbeauty-settings-dot-py.png) |
| shop_kbeauty/urls.py | All clear, no errors found | [urls.py validation](./documentation/python_validation/shop-kbeauty-urls-dot-py.png) |
| shop_kbeauty/wsgi.py | All clear, no errors found | [wsgi.py validation](./documentation/python_validation/shop-kbeauty-wsgi-dot-py.png) |
| **BAG APP** |  |  |
| bag/templatestags/bag_tools.py | All clear, no errors found | [bag_tools.py validation](./documentation/python_validation/bag-tools.png) |
| bag/apps.py | All clear, no errors found | [apps.py validation](./documentation/python_validation/bag-apps.png) |
| bag/contexts.py | All clear, no errors found | [contexts.py validation](./documentation/python_validation/bag-contexts.png) |
| bag/urls.py | All clear, no errors found | [urls.py validation](./documentation/python_validation/bag-urls.png) |
| bag/views.py | All clear, no errors found | [views.py validation](./documentation/python_validation/bag-views.png) |
| bag/tests/test_views.py | All clear, no errors found | [bag/tests/test_views.py validation](./documentation/python_validation/bag-tests-test-views.png.png) |
| **CHECKOUT APP** |  |  |
| checkout/admin.py | All clear, no errors found | [admin.py validation](./documentation/python_validation/checkout-admin.png) |
| checkout/apps.py | All clear, no errors found | [apps.py validation](./documentation/python_validation/checkout-apps.png) |
| checkout/forms.py | All clear, no errors found | [forms.py validation](./documentation/python_validation/checkout-forms.png) |
| checkout/models.py | All clear, no errors found | [models.py validation](./documentation/python_validation/checkout-models.png) |
| checkout/signals.py | All clear, no errors found | [signals.py validation](./documentation/python_validation/checkout-signals.png) |
| checkout/urls.py | All clear, no errors found | [urls.py validation](./documentation/python_validation/checkout-urls.png) |
| checkout/views.py | All clear, no errors found | [views.py validation](./documentation/python_validation/checkout-views.png) |
| checkout/webhook_handler.py | All clear, no errors found | [webhook_handler.py validation](./documentation/python_validation/checkout-webhook-handler.png) |
| checkout/webhooks.py | All clear, no errors found | [webhooks.py validation](./documentation/python_validation/checkout-webhooks.png) |
| checkout/tests/test_forms.py | All clear, no errors found | [test_forms.py validation](./documentation/python_validation/checkout-tests-test-forms.png) |
| checkout/tests/test_models.py | All clear, no errors found | [test_models.py validation](./documentation/python_validation/checkout-tests-test-models.png) |
| checkout/tests/test_views.py | All clear, no errors found | [test_views.py validation](./documentation/python_validation/checkout-tests-test-views.png) |
| **HOME APP** |  |  |
| home/apps.py | All clear, no errors found | [apps.py validation](./documentation/python_validation/home-apps.png) |
| home/urls.py | All clear, no errors found | [urls.py validation](./documentation/python_validation/home-urls.png) |
| home/views.py | All clear, no errors found | [views.py validation](./documentation/python_validation/home-views.png) |
| home/tests/test_views.py | All clear, no errors found | [test_views.py validation](./documentation/python_validation/home-tests-test-views.png) |
| **PRODUCTS APP** |  |  |
| products/admin.py | All clear, no errors found | [admin.py validation](./documentation/python_validation/products-admin.png) |
| products/apps.py | All clear, no errors found | [apps.py validation](./documentation/python_validation/products-apps.png) |
| products/forms.py | All clear, no errors found | [forms.py validation](./documentation/python_validation/products-forms.png) |
| products/models.py | All clear, no errors found | [models.py validation](./documentation/python_validation/products-models.png) |
| products/urls.py | All clear, no errors found | [urls.py validation](./documentation/python_validation/products-urls.png) |
| products/views.py | All clear, no errors found | [views.py validation](./documentation/python_validation/products-urls.png) |
| products/widgets.py | All clear, no errors found | [widgets.py validation](./documentation/python_validation/products-widgets.png) |
| products/tests/test_forms.py | All clear, no errors found | [test_forms.py validation](./documentation/python_validation/products-tests-test-forms.png) |
| products/tests/test_models.py | All clear, no errors found | [test_models.py validation](./documentation/python_validation/products-tests-test-models.png) |
| products/tests/test_views.py | All clear, no errors found | [test_views.py validation](./documentation/python_validation/products-tests-test-views.png) |
| **PROFILES APP** |  |  |
| profiles/apps.py | All clear, no errors found | [apps.py validation](./documentation/python_validation/profiles-apps.png) |
| profiles/forms.py | All clear, no errors found | [forms.py validation](./documentation/python_validation/profiles-forms.png) |
| profiles/models.py | All clear, no errors found | [models.py validation](./documentation/python_validation/profiles-models.png) |
| profiles/urls.py | All clear, no errors found | [urls.py validation](./documentation/python_validation/profiles-urls.png) |
| profiles/views.py | All clear, no errors found | [views.py validation](./documentation/python_validation/profiles-views.png) |
| profiles/tests/test_views.py | All clear, no errors found | [test_views.py validation](./documentation/python_validation/profiles-tests-test-views.png) |
| **REVIEWS APP** |  |  |
| reviews/admin.py | All clear, no errors found | [admin.py validation](./documentation/python_validation/reviews-admin.png) |
| reviews/apps.py | All clear, no errors found | [apps.py validation](./documentation/python_validation/reviews-apps.png) |
| reviews/forms.py | All clear, no errors found | [forms.py validation](./documentation/python_validation/reviews-forms.png) |
| reviews/models.py | All clear, no errors found | [models.py validation](./documentation/python_validation/reviews-models.png) |
| reviews/urls.py | All clear, no errors found | [urls.py validation](./documentation/python_validation/reviews-urls.png) |
| reviews/views.py | All clear, no errors found | [views.py validation](./documentation/python_validation/reviews-views.png) |
| reviews/tests/test_models.py | All clear, no errors found | [test_models.py validation](./documentation/python_validation/reviews-tests-test-models.png) |
| reviews/tests/test_views.py | All clear, no errors found | [test_views.py validation](./documentation/python_validation/reviews-tests-test-views.png) |
| **WISHLIST APP** |  |  |
| wishlist/admin.py | All clear, no errors found | [admin.py validation](./documentation/python_validation/wishlist-admin.png) |
| wishlist/apps.py | All clear, no errors found | [apps.py validation](./documentation/python_validation/wishlist-apps.png) |
| wishlist/models.py | All clear, no errors found | [models.py validation](./documentation/python_validation/wishlist-models.png) |
| wishlist/urls.py | All clear, no errors found | [urls.py validation](./documentation/python_validation/wishlist-urls.png) |
| wishlist/views.py | All clear, no errors found | [views.py validation](./documentation/python_validation/wishlist-views.png) |
| wishlist/tests/test_views.py | All clear, no errors found | [test_views.py validation](./documentation/python_validation/wishlist-tests-test-views.png) |

### Lighthouse Report
[Chrome DevTools' Lighthouse](https://developer.chrome.com/docs/lighthouse/overview/) was used to test the performance, accessibility, best practices and SEO of the site
#### Desktop
| Page | Performance (%) | Accessibility (%) | Best Practices (%) | SEO (%) | If score is below 90% |
| :-- | :-: | :-: | :-: | :-: | :-- |
| ['index.html'](./documentation/lighthouse_report/desktop-index-page-after-image-aspect-ratio-refactor.png) | 98 | 97 | 100 | 100 | Scores are above 90% on average |
| ['products.html'](./documentation/lighthouse_report/desktop-products-templates-products-page.png) - *Before multiple testing for possible solutions* | 57 | 97 | 100 | 100 | Extensive efforts were done to improve the Performance score for desktop by converting all images from png to next-gen webp and moving the Google font link from base.html to base.css. Shop K-Beauty currently has 100 products being rendered on this page. The [opportunities](./documentation/lighthouse_report/desktop-products-templates-products-page-opportunities.png) suggested by Lighthouse to potentially improve the score point to **reduce initial server response time** and **serve static assets with an efficient cache policy** all point to third-party libraries and services. <br/>As a student project, I am only using Heroku's free dynos with ElephantSQL's free Postgres database and Amazon's free tier S3 to host the media and static files. Reading up on [how to improve the performance of the application](https://help.heroku.com/VKCGHPPB/how-do-i-improve-the-performance-of-my-app), Heroku suggests using production-suitable Dynos and Postgres DB, but these are not free. Meanwhile, Amazon S3's cache control is not working, despite using the same source code from the Boutique Ado walkthrough. Further development time is required to investigate Amazon's [File Cache and/or Amazon CloudFront](https://aws.amazon.com/caching/aws-caching/). Meanwhile, when I validated the [same product page but filtered to show only all specials]((./documentation/lighthouse_report/desktop-products-templates-products-page-all-special-offers.png)), the results improved from Performance: 57% to **Performance: 80%**!. |
| ['products.html'](./documentation/lighthouse_report/desktop-products-page-new.png) - **After aspect ratio corrections and reducing DOM size testings** | 56 | 97 | 100 | 100 | In an effort to improve the Performance score, I cut in half the image width and size, ie, from original 250px by 300px (aspect ratio of 5:6), I reduced both width and height to 125px by 150px. This did not help increase the score. I also attempted to fix the excessive DOM size by minimizing child elements from: <br/>```<div class="row row-cols-1 row-cols-sm-2 row-cols-md-3 row-cols-lg-4 row-cols-xl-5 mx-3 mb-5"> ``` <br/> to: <br/> ```div class="col-sm-6 col-md-6 col-lg-4 col-xl-3 my-3">``` .<br/> This effort did not make a dent in achieving the objective of improving the Performance score for desktop version of the products page. I since reverted these changes to the styling, as a personal preference to show more columns of products in a row for larger screens. The [opportunities and diagnostics](./documentation/lighthouse_report/desktop-products-page-new-opportunities-diagnostics.png) again referred to third-party libraries as potential source for improvement. |
| ['product_detail.html'](./documentation/lighthouse_report/desktop-product-detail-page.png) | 95 | 98 | 100 | 100 | Scores are above 90% on average |
| ['bag.html'](./documentation/lighthouse_report/desktop-bag-page.png) | 95 | 98 | 100 | 100 | Scores are above 90% on average |
| ['checkout.html'](./documentation/lighthouse_report/desktop-checkout-page.png) | 88 | 94 | 100 | 100 | Aside from the [opportunities identified by Lighthouse to optimise the checkout page performance](./documentation/lighthouse_report/desktop-checkout-page-opportunities-diagnostics.png), the desktop score may be futher improved by adding an explicit width and height for the image elements. After numerous testing on how best to achieve this, I deemed it best left for now as numerous attempts to fix this resulted in distorted display of an image as it seems to conflict with Bootstrap4's ```w-100``` attribute, unless I add width and height sizing for every single possible media query. This should be looked into though in the next sprint. |
| ['checkout_success.html'](./documentation/lighthouse_report/desktop-checkout-success-page.png) | 94 | 97 | 100 | 100 | Scores are above 90% on average |
| ['brands.html'](./documentation/lighthouse_report/desktop-brands-page.png) | 92 | 98 | 100 | 100 | Scores are above 90% on average |
| ['brand_detail.html'](./documentation/lighthouse_report/desktop-brand-detail-page.png) | 94 | 97 | 100 | 100 | Scores are above 90% on average |
| ['wishlist.html'](./documentation/lighthouse_report/desktop-wishlist-page.png) | 96 | 100 | 92 | 90 | Scores are above 90% on average |

#### Mobile
| Page | Performance (%) | Accessibility (%) | Best Practices (%) | SEO (%) | If score is below 90% |
| :-- | :-: | :-: | :-: | :-: | :-- |
| ['index.html'](./documentation/lighthouse_report/mobile-home-templates-home-index-page.png) | 79  | 93 | 92 | 98 | Extensive efforts were done to improve the Performance score for mobile by converting all images that appear on the index page (incl the largest contentful paint - hero image) from png to webp and setting explicit height and width to them. The opportunities to increase the score suggested by Lighthouse such as [eliminating render-blocking resources](./documentation/lighthouse_report/mobile-home-eliminate-render-blocking-resources.png) and [reduce unused JS](./documentation/lighthouse_report/mobile-home-reduce-unused-js.png) point to third-party libraries: Bootstrap, JQuery and Stripe. |
| ['products.html'](./documentation/lighthouse_report/mobile-products-page.png) | 49 | 97 | 100 | 99 | Unfortunately, the the image resize and the multiple testing to reduce excessive DIM size (see desktop for products page) did not improve performance on mobile version. The [opportunities suggested by Lighthouse](./documentation/lighthouse_report/mobile-products-page-opportunities.png) include **reduce initial server response time**, **use HTTP/2**, **eliminate render blocking resources (stripe (biggest render blocking resource), bootstrap, base.css-amazonaws, fontawesome, jquery and popper**. These are third-party libraries and resources and are needed to make the site work. The diagnostics suggested to **serve static assets with an efficient cache policy** and to **avoid an excessive DOM size**. As mentioned earlier, Amazon S3's cache control is not working, despite using the same source code from the Boutique Ado walkthrough. Further development time is required to investigate Amazon's [File Cache and/or Amazon CloudFront](https://aws.amazon.com/caching/aws-caching/). Meanwhile, for the next sprint, reducing the excessive DOM size should be a priority. |
| ['product_detail.html'](./documentation/lighthouse_report/mobile-product-detail-page.png) | 76 | 98 | 100 | 97 | Per the [Opportunities and Diagnostics from Lighthouse](./documentation/lighthouse_report/mobile-product-detail-page-opportunities-diagnostics.png), the main cause of the low Performance score are again like the ones discussed above. |
| ['bag.html'](./documentation/lighthouse_report/mobile-bag-page.png) | 80 | 97 | 100 | 94 | Same as above, the Performance score is affected by third-party libraries and resources, as evidenced by [this screenshot](./documentation/lighthouse_report/mobile-bag-page-opportunities-diagnostics.png). |
| ['checkout.html'](./documentation/lighthouse_report/mobile-checkout-page.png) | 75 | 94 | 100 | 97 | Aside from the [opportunities identified by Lighthouse to optimise the checkout page performance](./documentation/lighthouse_report/mobile-checkout-page-opportunities-diagnostics.png), the mobile score may be futher improved by adding an explicit width and height for the image elements. After numerous testing on how best to achieve this, I deemed it best left for now as numerous attempts to fix this resulted in distorted display of an image as it seems to conflict with Bootstrap4's w-100 attribute, unless I add width and height sizing for every single possible media query. This should be looked into though in the next sprint. |
| ['checkout_success.html'](./documentation/lighthouse_report/mobile-checkout-success-page.png) | 73 | 97 | 100 | 93 | This is a page with no image being rendered, that had plagued me previously in other pages and that had been fixed, as much as possible. But again, the mobile Performance score – as evidenced by the [opportunities and diagnostics](./documentation/lighthouse_report/mobile-checkout-success-page-opportunities-diagnostics.png) –  is affected by third-party libraries and resources, which are required for the site's applications to work. |
| ['brands.html'](./documentation/lighthouse_report/mobile-brands-page.png) | 82 | 97 | 83 | 98 | Opportunity to fix two brand logo images with incorrect aspect ratios |
| ['brand_detail.html'](./documentation/lighthouse_report/mobile-brand-detail-page.png) | 75 | 97 | 92 | 98 | Similar to other pages, the site suffers in Performance score due to issues with [third-party resources and libraries](./documentation/lighthouse_report/mobile-brand-detail-page-opportunities-diagnostics.png). |
| ['wishlist.html'](./documentation/lighthouse_report/mobile-wishlist-page.png) | 78 | 100 | 92 | 86 | Similar to other pages, the site suffers in Performance score due to issues with third party resources and libraries |

### WAVE Web Accessibility Evaluation Tool
[WAVE](https://wave.webaim.org/) was used to ensure that Shop K-Beauty's content is also accessible to individuals with disabilities. WAVE can identify many accessibility and Web Content Accessibility Guideline (WCAG) errors, which are then corrected following the results of the initial evaluation.

In order to fully validate the page, I used the WAVE Chrome extension. This enabled me to test the pages that require user authentication.

| Page | WAVE This Page Result | Reasons for not fixing the contrast errors, if any |
| :-- | --- | --- |
| Bag Page | no errors |  |
| Checkout Page | no errors, 2 contrast errors | Both of the contrast errors point to the placeholder text for country but as it is a default Stripe styling, I decided to leave it alone as the placeholder text for other fields in the form uses the same font color from this class: <br/> ```.stripe-style-input::placeholder { color: #aab7c4 } ``` <br/> and they all passed the contrast validation. |
| Checkout Success Page | no errors |  |
| Products Page  | no errors |  |
| Product Detail Page  | no errors |  |
| Add a Product Page | no errors |  |
| Edit a Product Page | no errors |  |
| Brands Page | no errors |  |
| Brand Detail Page | no errors |  |
| Add a Brand Page | no errors |  |
| Edit a Brand Page | no errors |  |
| Profiles Page | no errors, 1 contrast error | This is the same contrast error as in the Checkout Page. |
| Reviews Page | no errors |  |
| Add a Review Page | no errors |  |
| Edit a Review Page | no errors |  |
| Review Detail Page | no errors |  |
| Wishlist Page | no errors |  |
| K-Beauty Tips Page | no errors |  |
| Privacy Policy Page | no errors |  |
| Terms &amp; Conditions Page | no errors |  |
| Return &amp; Refund Policy Page | no errors |  |
| Shipping Policy Page | no errors |  |
| 404 Error Page | no errors |  |

### Django Automated Testing
For the automated testing, the writing and running of these tests used [Django's built in test module](https://docs.djangoproject.com/en/4.1/topics/testing/overview/). For each installed application, I created a folder called tests, added the ```__init__.py``` file and the separate files for testing the views, models and forms.

I also used coverage to generate the report and find out the percentage of statements that I was able to cover and those that I missed for every installed application. I tried to achieve as close to the 100% mark as I possibly can, but I am still fairly new to using Automated Testing and am looking forward to learning more to reach this goal.

#### Coverage
| Installed App Coverage Report | Cover in Percentage | Screenshot of Coverage Report |
| -- | :-: | :-: |
| bag app | 77% | [bag app cover](./documentation/coverage_report/coverage-report-bag-app.png) |
| checkout app | 61% | [checkout app cover](./documentation/coverage_report/coverage-report-checkout-app.png) |
| home app | 100% | [home app cover](./documentation/coverage_report/coverage-report-home-app.png) |
| products app | 81% | [product app cover](./documentation/coverage_report/coverage-report-products-app.png) |
| profiles app | 97% | [profile app cover](./documentation/coverage_report/coverage-report-profiles-app.png) |
| reviews app | 83% | [reviews app cover](./documentation/coverage_report/coverage-report-reviews-app.png) |
| wishlist app | 74% | [wishlist app cover](./documentation/coverage_report/coverage-report-wishlist-app.png) |

---
## Manual Testing
### Testing User Stories

### Full Testing
Full testing was conducted using the following physical devices:
* Mobile:
    * iPhone 14
    * iPhone 11 Pro
    * iPhone 6
* Tablet
    * iPad Pro
    * iPad mini (4th gen)
    * iPad 4
*

### Known Bugs
| # | Known Bugs, Errors and Issues | Justification |
| :--- | :--- | :--- |
| 1 | ||
| 2 |  | This error came out of the blue since the account registration has been tested multiple times by friends and family and also by myself using temporary emails. After setting the project back and forth between DEBUG=True and DEBUG=False and even asking fellow students to test the account registration functionality, the server error did not appear again. Three other fellow students helped me try and uncover the source of this error by themselves registering a new account with Shop K-Beauty. None of them reported any error and the account registration worked as expected. I cannot recreate the error and neither does it appear again, but since I also did not knowingly solve this bug, I thought it best to list this as a known bug for now and one that I will try in the next sprint/ future development to investigate further. |