Description: When you want to transition backgrounds.  For example for key-visual or full page background.
Original Reference and file download: https://github.com/rewish/jquery-bgswitcher

## HTML:
    <section class="key-visual-section">
          <!-- any text in here on top of key visual -->
    </section>

## CSS:
	.key-visual-section {
							position: relative;
							width: 100%;
							display: table;						
							height: 422px; //the height of your key-visual
							background-image: url("/assets/kv_img1.jpg"); //the default image (image #1 in the slideshow)
							background-repeat: no-repeat;
							background-position: center;
							background-size: cover;

							@media(min-width: $screen-sm-min) {
									height: 600px; //smartphone key-visual height
									background-image: url("/assets/kv_img1_sp.jpg");
							}
    }

## Javascript:
      <script src="/assets/js/jquery.bgswitcher.js"></script>

      <script>
	    $(".key-visual-section").bgswitcher({
	       images: [
			"/assets/kv_img1.jpg",
			"/assets/kv_img2.jpg",
			"/assets/kv_img3.jpg"
		        ], // Background images
	        effect: "fade", // fade, blind, clip, slide, drop, hide
	        loop: true,
	        interval: 3000
	    });
      </script>