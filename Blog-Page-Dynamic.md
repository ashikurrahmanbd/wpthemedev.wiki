= Blog Page Dynamic

=== WordPress mainly takes index.php as a blog page so if we found any blog.html file we must have to make it index.html first then we have to dynamic our blog post

So on the index.php file, we have to find out our one blog and have to remove all others which will be looping

for example

**`<?php if(have_posts()) : ?>`**<br/>
**`<?php while(have_posts()) : the_post() ?>`**<br/>
**`<div class="single-blog">`**<br/>
   **`<h2> <?php the_title(); ?> </h2>`**<br/>
   **`<?php the_post_thumbnail(); ?>`**<br/>
   **`<?php wp_trim_words(get_the_content(), 25); ?>`**<br/>
   **`<?php the_author(); ?>`**<br/>
   **`<?php the_time('f | d | Y') ?>`**<br/>
   **`<a href="<?php the_permalink(); ?>">Read More</a>`**<br/>
**`</div>`**<br/>
**`<?php endwhile; ?>`**<br/>
**`<?php endif; ?>`**


