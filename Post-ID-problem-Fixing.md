# WordPress Post ID Problem fixing

### ## Sometimes it's very important to get the post id dynamically to pass as an argument in different functions. Actually, it's not hard to get a post id. We can get it using many functions and different ways. The Major problem is if we are out of the loop and then want to use any function that requires the post id then the normal ways will not work. Like if we use a post object and from that object get $post_id it will not work. It will not even work the get_the_ID() function. 

**so the solution is we have to user $postID = get_queried_object_id(); which will return the post id and then we can use that variable anywhere to pass the argument**

so the code is like this

$postID = get_queried_object_id();

and when we will retrieve any ACF field it will be like below

the_field('testimonial_heading', $postID, true);



