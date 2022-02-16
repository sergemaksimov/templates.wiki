Create a new dynamic template.
Add variable, name it "Reviews"
Add the following in the Default Query text box:

```blade
App\Models\Testimonial::query()
->where('approved', 1)
->inRandomOrder()
->limit(4)
->get()
```

In the template add the following HTML:

```blade
<div class="testimonial__holder">
    @foreach ($reviews as $review)
    <div class="testimonial__item">

        <p>&quot;{!! strip_tags($review->content) !!}&quot;</p>

        <p class="name"><strong>{{ $review->name }}</strong></p>
    </div>
    @endforeach
</div>
```

In the Styles add the following css:
```scss
.testimonial {
    &__holder {
        @media (min-width: $screen-sm-min) {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
        }
    }
    
    &__item {
        padding: 20px 25px;
        
        @media (min-width: $screen-sm-min) {
            width: calc(50% - 10px);
            margin-bottom: 20px;
        }
        
        @media (min-width: $screen-lg-min) {
            width: calc(25% - 10px);
            height: max-content;
            margin-bottom: 0;
        }
        
        &:nth-child(2) {
            background: #f7f7f7;
        }
        
        &:nth-child(3) {
            background: transparent;
            
            @media (min-width: $screen-sm-min) {
                background: #f7f7f7;
            }
            
            @media (min-width: $screen-lg-min) {
                background: transparent;
            }
        }
        
        &:nth-child(4) {
            background: #f7f7f7;
            
            @media (min-width: $screen-sm-min) {
                background: transparent;
            }
            
            @media (min-width: $screen-lg-min) {
                background: #f7f7f7;
            }
        }
    }
}
```