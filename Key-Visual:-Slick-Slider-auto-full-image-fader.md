# Description:
When you want to automatically transition images (similar to a background slideshow fade).

## HTML:
    <section class="key-visual-section">
         <ul class="kv-slider">
            {{#each this.kv-image-urls}}
            <li class="kv-slider-item"><img src="{{this}}" /></li>
            {{/each}}
        </ul>

        <ul class="kv-slider-sp">
            {{#each this.kv-image-sp-urls}}
                <li class="kv-slider-item-sp"><img src="{{this}}" /></li>
            {{/each}}
         </ul>  
    </section>

## JSON:
    {
    "kv-image-urls": [
        "/assets/img/kv_1.jpg",
        "/assets/img/kv_2.jpg",
        "/assets/img/kv_3.jpg"
    ],
    "kv-image-sp-urls": [
        "/assets/img/kv_1_sp.jpg",
        "/assets/img/kv_2_sp.jpg",
        "/assets/img/kv_3_sp.jpg"
    ]
    }

## CSS:
         .kv-slider {
              display: none;

              @media(min-width: $screen-sm-min) {
                z-index: 1;
                position: absolute;
                display: table;
                top: 0px;
                left: 0px;
                width: 100%;

                img {
                    z-index: 0;
                    width: 100vw;
                    height: 600px;
                    object-fit: cover;
                }

              }
          }

          .kv-slider-sp {
                z-index: 1;
                position: absolute;
                display: table;
                top: 0px;
                left: 0px;
                width: 100%;

                img {
                    z-index: 0;
                    width: 100vw;
                    height: 422px;
                    object-fit: cover;
                }

              @media(min-width: $screen-sm-min) {
                display: none;
              }             
          }

          .kv-slider-item, .kv-slider-item-sp {
              z-index: 1;
              position: absolute;
              top: 0px;
              left: 0px;
          }
    

## Javascript
    <script src="/assets/lib/slick/slick.min.js"></script>

    <script>
    function slickSlider() {
	$('.kv-slider').not('.slick-initialized').slick({
	    arrows: false,
	    draggable: true,
	    infinite: true,
	    speed: 500,
	    fade: true,
	    cssEase: 'linear',
	    autoplaySpeed: 2500,
	    autoplay: true,
	    slidesToScroll: 1
	});	

	$('.kv-slider-sp').not('.slick-initialized').slick({
	    arrows: false,
	    draggable: true,
	    infinite: true,
	    speed: 500,
	    fade: true,
	    cssEase: 'linear',
	    autoplaySpeed: 2500,
	    autoplay: true,
	    slidesToScroll: 1
	});	
    }
    </script>

