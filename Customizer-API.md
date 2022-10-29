# #WordPress Customizer API for changing header and Footer content.

// Header Footer Dynamic options using Customizer API


function ring_header_footer_customize($wp_customize){

    // footer copyright section dynamic

    // first of all have to create the section
    $wp_customize->add_section(

        // section id
        'ring_customizer_footer_copyright_section_id',
        array(
            'title' => 'Footer',
            'description'   => 'Footer Section Customization',
            'priority'      => 120
        )

    );

    // add settings to the section
    
    $wp_customize->add_setting('ring_customizer_copyright_setting_id',
        array(
            'default'   => 'Copryright &copy; 2022',
            'capablity' => 'edit_theme_options',
            'type'      => 'option'
        )
    );

    // add controls to the settings
    $wp_customize->add_control('ring_footer_copryright_text',
        array(
            'level' => 'Copyright Text',
            'section'   => 'ring_customizer_footer_copyright_section_id',
            'settings'  => 'ring_customizer_copyright_setting_id'
        )
    );


}
add_action('customize_register', 'ring_header_footer_customize')

Displaying the Copyright text on the footer frontend. have to pass the setting id inside the get_option()

<?php echo get_option('ring_customizer_copyright_setting_id'); ?>



# Changing The Logo using Customizer API

**first of we have add the support first **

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


