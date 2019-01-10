# Scroll | Landing Page

### The landing page provides an introduction to users about Scroll, it provides a JQuery enabled scrolling function when the user clicks on the double arrows at the bottom of the page. 

## Components
The landing page is maintained in the 'Home Component', and integrated within the main 'App Component' through the <router-outlet> in the AppRoutingModule.
Routing for the Landing page 

## JQuery
Jquery has been integrated with angular in order to achieve this function. If you would like to learn more about integrating JQuery with [this article by Shwarna Kishore](https://medium.com/@swarnakishore/how-to-include-and-use-jquery-in-angular-cli-project-592e0fe63176) can point you in the right direction.

The user clicks on the arrow and the page scrolls down to the next view. 

```javascript
  $('.arrow1').click(function(){
      $("html, body").animate({ scrollTop: 910 }, "slower");
      $("#info_head_1").fadeIn(1500, function(){});
  });
```
Fade in functions are also used throughout the different views. These are implemented using simple JQuery functions. First the specific element is hidden using JQuery, and then 

```javascript
//--------->> About Section Functions
  $(".icons").hide();//make sure to hide element beforehand

  $('.arrow2').click(function(){
      var about = $(document.getElementById("about"));
      $("html, body").animate({ scrollTop: 1990 }, "slower");
      
      about.animate({fontSize: '50px'}, 1000);
      $(".icons").fadeIn(3000, function(){});
   });
```
***
### Views
The landing page was created using standard CSS, HTML, and Javascript.

![Scroll Landing Page](https://i.imgur.com/AR6XX4f.png)

### View after clicking the arrow. Initiates first scroll function -->

![Scroll Landing Page](https://i.imgur.com/RBELt4j.jpg)

### View after clicking the arrow. Initiates second scroll function -->

![Scroll Landing Page](https://i.imgur.com/vw0NmuW.png)

### View after clicking the arrow. Initiates third scroll function -->

![Scroll Landing Page](https://i.imgur.com/7wh1uKL.png)

