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


**************************************************


