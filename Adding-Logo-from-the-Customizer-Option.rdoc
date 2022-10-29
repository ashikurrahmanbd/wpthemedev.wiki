
# Changing The Logo using Customizer API

**First of we have added the support **

 add_theme_support('custom-logo', array(
        'height'    => 50,
        'width'     => 300,
        'flex-height'   => true,
        'flex-width'    => true,

        // incase of missing logo image
        'header-text'   => array('site-title', 'site-description')

    ));

**Now showing the logo on the front end **
<div class="logo">
  <?php
      if(function_exists('the_custom_logo')){
         the_custom_logo();
      }else{
         echo bloginfo('site-title');
      }                         
  ?>
</div>


