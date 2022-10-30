```
<div class="row">
               <div class="col-md-12">
                  <div id="proj" class="carousel slide says_ban" data-ride="carousel">

                     <?php
                        $testi = new WP_Query(array(
                           'post_type' => 'testimonials',
                           
                        ));
                        $counter = 1;
                        $dot_counter = 0;
                     ?>

                     <ol class="carousel-indicators">

                        <?php while($testi->have_posts()) : $testi->the_post(); ?>

                        <li data-target="#proj" data-slide-to="<?php echo $dot_counter; ?>" class="<?php if($dot_counter == 0){ echo 'active'; } ?>"></li>
                        <?php $dot_counter++; ?>
                        <?php endwhile; ?>
                        
                        

                        <!-- <li data-target="#proj" data-slide-to="1"></li>
                        <li data-target="#proj" data-slide-to="2"></li> -->
                        
                     </ol>

                     
                     
                     <div class="carousel-inner">

                        <?php while($testi->have_posts()) : $testi->the_post(); ?>   
                        
                        <div class="carousel-item <?php if($counter++ == 1){ echo 'active'; } ?>">
                           <div class="container">
                              <div class="carousel-caption relative3">
                                 <div class="row">
                                    <div class="col-md-12">
                                       <div class="readert">
                                          <div class="readert_img text_align_center">
                                             <figure>
                                                <?php the_post_thumbnail(); ?>
                                             </figure>
                                          </div>
                                          <div class="readert_text">
                                             <h3><?php the_title(); ?></h3>
                                             
                                             <p><?php the_content(); ?></p>
                                          </div>
                                       </div>
                                    </div>
                                 </div>
                              </div>
                           </div>
                        </div>
                        <?php endwhile; ?>


                        <a class="carousel-control-prev" href="#proj" role="button" data-slide="prev">
                        <i class="fa fa-arrow-left" aria-hidden="true"></i>
                        <span class="sr-only">Previous</span>
                        </a>
                        <a class="carousel-control-next" href="#proj" role="button" data-slide="next">
                        <i class="fa fa-arrow-right" aria-hidden="true"></i>
                        <span class="sr-only">Next</span>
                        </a>


                     </div>
                  </div>
               </div>
            </div>
```