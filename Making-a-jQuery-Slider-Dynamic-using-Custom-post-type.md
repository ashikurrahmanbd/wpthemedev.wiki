### Making a JQuery Slider dynmic using Custom post type is very easy. But there have some of the problem that you may face. I also faced many problems. So I know what kind of problem you can face.

### Actually When the slider items will be Looped. Most of the sliders use an active class on the first item. So when you will query your post and will try to loop your single slider or item then the main issue you will face for the active class

### If you remove the active class you will see that the slider is broken. Then if you keep the active class then you will see all the posts one by one but not in slider mode. 

### So what is the actual solution? 

**The actual Solution is you have to put the active to the first item. So how you will do that ?**

### You can simply keep and counter outside of the loop and then increase it by one inside the loop so the counter is increasing based on your post count. So you have to check when it passes the number one index. Just you have to check and set a condition that if the index or counter == 1 then we will print the active class. Thats all. below is the code 

```
     $testi = new WP_Query(array(
        'post_type' => 'testimonials',
     ));
     $counter = 1;
```
### Now on the fronted

```
<div class="carousel-inner">

    <?php while($testi->have_posts()) : $testi->the_post(); ?>   
                        
    <div class="carousel-item <?php if($counter++ == 1){ echo 'active'; } ?>"> 
     
     //inside content
     
    </div>
</div>
```



