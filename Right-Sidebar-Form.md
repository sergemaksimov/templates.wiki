First create the form that you would like to include in the right side bar.

Duplicate /resources/views/layout/main.blade.php to the /custom directory (/custom/views/layout/main.blade.php).

Add the code below right after the @include('partials.header') in that main.blade.php file. Also updated Form::find(1) to the form id that you created in the first step.

```blade
   <div class="page-wrapper__sidebar">
        <h4>Contact Us</h4>
        @include('partials.form.form', ['form' => \App\Models\Form::find(1)])
    </div>

    <div class="page-wrapper__sidebar-slide">
        <div class="toggle-button">
            <a href="#">Contact Us <i class="fa fa-angle-double-up" aria-hidden="true"></i></a>
        </div>

        <div class="form-wrapper">
            <h4>Contact Us</h4>
            @include('partials.form.form', ['form' => \App\Models\Form::find(1)])
        </div>
    </div>
```

Add the following script in the Javascript section of the webadmin:
```blade
   <script>
        $(function() {
            $('.page-wrapper__sidebar-slide .toggle-button').click(function(e) {
                e.preventDefault();
                $('.page-wrapper__sidebar-slide').toggleClass('show');
            });
        });
        $(document).ready(function() {
            $(window).resize(function() {
                if ($(window).width() >= 1600) {
                    $('.page-wrapper__sidebar-slide').removeClass('show');
                }
            });
        });
    </script>
```

Add the following CSS to the site and update to the desired styles, if adding in backend, create a seperate file names _page_wrapper.scss, and dont forget to include it in the custom.scss file:
```scss
.page-wrapper {
    overflow-x: hidden;
    @media only screen and (min-width: 1600px) {
        position: relative;
        padding-right: 285px;
    }
    .page-wrapper__sidebar {
        display: none;
        @media only screen and (min-width: 1600px) {
            display: block;
            width: 285px;
            height: 100%;
            position: fixed;
            top: 0;
            right: 0;
            z-index: 5000;
            background-color: #d00000;
            padding: 32px 20px 20px;
            overflow-y: scroll;
            border-left: 1px solid #fff;
        }
        h4 {
            margin-top: 0;
            margin-bottom: 15px;
            font-size: 24px;
            color: #fff;
            text-transform: uppercase;
        }
        p {
            color: #fff;
        }
        form {
            label {
                display: none;
            }
            .form-submit-button {
                width: 100%;
                background: #2a2b2c;
            }
            .recaptcha-branding {
                a {
                    color: #fff;
                }
            }
        }
    }
    .page-wrapper__sidebar-slide {
        display: none;
        @media (min-width: $screen-sm-min) and (max-width: 1600px) {
            display: block;
            width: 285px;
            height: 100%;
            position: fixed;
            top: 0;
            right: 0;
            z-index: 5000;
            background-color: #d00000;
            transform: translateX(100%);
            transition: transform .5s ease-in-out;
        }
        @media (min-width: 1600px) {
            display: none;
        }
        .toggle-button {
            position: fixed;
            z-index: 5000;
            left: -113px;
            transform: rotate(270deg) translateX(11%);
            padding: 8px 20px;
            color: #fff;
            background-color: #d00000;
            text-align: center;
            top: 50%;
            border-top-left-radius: 8px;
            border-top-right-radius: 8px;
            a {
                color: #fff;
                font-size: 24px;
                text-decoration: none;
            }
        }
        .form-wrapper {
            overflow: scroll;
            height: 100%;
            padding: 20px;
        }
        h4 {
            margin-top: 0;
            margin-bottom: 15px;
            font-size: 24px;
            color: #fff;
            text-transform: uppercase;
        }
        p {
            color: #fff;
        }
        form {
            label {
                display: none;
            }
            .form-submit-button {
                width: 100%;
                background: #2a2b2c;
            }
            .recaptcha-branding {
                color: #fff;
                a {
                    color: #fff;
                }
            }
        }
    }
    .page-wrapper__sidebar-slide.show {
        transform: translateX(0%);
        @media (min-width: 1600px) {
            display: none;
        }
        .toggle-button {
            a {
                i {
                    transform: rotate(180deg);
                }
            }
        }
    }
}

.contact-page {
    .page-wrapper__sidebar,
    .page-wrapper__sidebar-slide {
        display: none;
    }
}

.contact-page.page-wrapper {
    padding-right: 0;
} 
```

Final step is to generate shortcode, name it "Default" and its ready to use.